FROM nixos/nix:latest

# ---------------------------------------------------------------------------
# Nix configuration
#
# /etc/nix/nix.conf is a symlink into /nix/store in the base image. Turn it
# into a real file first, so our settings are not hidden by the /nix volume
# that gets mounted over the image's store at runtime.
# ---------------------------------------------------------------------------

RUN mkdir -p /etc/nix \
    && cp --remove-destination "$(readlink -f /etc/nix/nix.conf)" /etc/nix/nix.conf \
    && chmod 644 /etc/nix/nix.conf \
    && printf '%s\n' \
      'experimental-features = nix-command flakes' \
      'connect-timeout = 3' \
      'fallback = true' \
      'builders = @/etc/nix/machines' \
      'max-jobs = auto' \
      'builders-use-substitutes = true' \
      >> /etc/nix/nix.conf

ENV NIX_CONFIG="experimental-features = nix-command flakes"

# ---------------------------------------------------------------------------
# Distributed build servers
#
# Format:
# URI SYSTEMS SSH_KEY MAX_JOBS SPEED_FACTOR SUPPORTED_FEATURES MANDATORY_FEATURES
# ---------------------------------------------------------------------------

RUN printf '%s\n' \
      'ssh-ng://aria x86_64-linux,aarch64-linux,i686-linux - 8 1 benchmark,big-parallel,kvm,nixos-test -' \
      'ssh-ng://raysha x86_64-linux,aarch64-linux,i686-linux - 8 2 benchmark,big-parallel,kvm,nixos-test -' \
      > /etc/nix/machines

# ---------------------------------------------------------------------------
# User database
#
# /etc/passwd and /etc/group are symlinks into /nix/store in the base image.
# The Kubernetes /nix volume hides their targets, so copy them into regular
# files in the image layer.
# ---------------------------------------------------------------------------

RUN cp --remove-destination "$(readlink -f /etc/passwd)" /etc/passwd \
    && cp --remove-destination "$(readlink -f /etc/group)" /etc/group

# ---------------------------------------------------------------------------
# SSH configuration
#
# SSH runs locally as root and authenticates remotely as nixbuilder.
# Credentials are mounted at runtime through Kubernetes Secrets.
# ---------------------------------------------------------------------------

RUN mkdir -p /root/.ssh \
    && chmod 700 /root/.ssh \
    && printf '%s\n' \
      'Host aria' \
      '    HostName 192.168.88.241' \
      '    HostKeyAlias aria.local' \
      '    User nixbuilder' \
      '    IdentityFile /run/secrets/nix-builder' \
      '    IdentitiesOnly yes' \
      '' \
      'Host raysha' \
      '    HostName 192.168.88.245' \
      '    HostKeyAlias raysha.local' \
      '    User nixbuilder' \
      '    IdentityFile /run/secrets/nix-builder' \
      '    IdentitiesOnly yes' \
      '' \
      'Host *' \
      '    BatchMode yes' \
      '    StrictHostKeyChecking yes' \
      '    UserKnownHostsFile /run/secrets/nix-builder-known-hosts' \
      '    ConnectTimeout 5' \
      > /root/.ssh/config \
    && chmod 600 /root/.ssh/config

# ---------------------------------------------------------------------------
# CI tools
#
# Image construction explicitly uses local builds.
# Remote builders are reserved for runtime CI pipelines.
# ---------------------------------------------------------------------------

RUN mkdir -p /opt/ci-tools-flake \
    && printf '%s\n' \
      '{' \
      '  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";' \
      '  outputs = { self, nixpkgs }: let' \
      '    systems = [ "x86_64-linux" "aarch64-linux" "i686-linux" ];' \
      '    forAllSystems = nixpkgs.lib.genAttrs systems;' \
      '  in {' \
      '    packages = forAllSystems (system: let' \
      '      pkgs = nixpkgs.legacyPackages.${system};' \
      '    in {' \
      '      default = pkgs.buildEnv {' \
      '        name = "ci-tools";' \
      '        paths = with pkgs; [' \
      '          nodejs git attic-client bash coreutils curl' \
      '          gnugrep gnused findutils gnutar gzip xz cacert' \
      '          openssh' \
      '        ];' \
      '      };' \
      '    });' \
      '  };' \
      '}' > /opt/ci-tools-flake/flake.nix \
    && nix build /opt/ci-tools-flake#default \
         --builders '' \
         --max-jobs auto \
         --out-link /opt/ci-tools

# ---------------------------------------------------------------------------
# CA bundle
#
# Keep a real copy outside /nix/store. If the /nix volume is stale or empty,
# Nix can still verify TLS and substitute what is missing from the cache.
# ---------------------------------------------------------------------------

RUN mkdir -p /etc/ssl/certs \
    && cp -L /opt/ci-tools/etc/ssl/certs/ca-bundle.crt /etc/ssl/certs/ca-bundle.crt \
    && chmod 644 /etc/ssl/certs/ca-bundle.crt

# ---------------------------------------------------------------------------
# Static busybox for runner bootstrap commands
# ---------------------------------------------------------------------------

RUN mkdir -p /opt/bootstrap/bin /bin \
    && BUSYBOX_PATH="$(nix build \
         github:NixOS/nixpkgs/nixos-unstable#pkgsStatic.busybox \
         --builders '' \
         --max-jobs auto \
         --no-link \
         --print-out-paths)" \
    && cp -L "$BUSYBOX_PATH/bin/busybox" /opt/bootstrap/bin/busybox \
    && for c in tail sh env cat sleep; do \
         ln -sf /opt/bootstrap/bin/busybox "/opt/bootstrap/bin/$c"; \
         ln -sf /opt/bootstrap/bin/busybox "/bin/$c"; \
       done

# ---------------------------------------------------------------------------
# Expose Nix and CI tools on PATH
# ---------------------------------------------------------------------------

RUN mkdir -p /usr/local/bin \
    && for b in /nix/var/nix/profiles/default/bin/* /opt/ci-tools/bin/*; do \
         [ -e "$b" ] && ln -sf "$b" "/usr/local/bin/$(basename "$b")"; \
       done

ENV PATH="/usr/local/bin:/opt/ci-tools/bin:/opt/bootstrap/bin:${PATH}"

# Real file in the image layer, not a path through /nix/store
ENV SSL_CERT_FILE=/etc/ssl/certs/ca-bundle.crt \
    NIX_SSL_CERT_FILE=/etc/ssl/certs/ca-bundle.crt \
    GIT_SSL_CAINFO=/etc/ssl/certs/ca-bundle.crt

# ---------------------------------------------------------------------------
# Image validation
# ---------------------------------------------------------------------------

RUN node --version \
    && nix --version \
    && git --version \
    && attic --version \
    && ssh -V \
    && bash --version | head -n1 \
    && curl --version | head -n1 \
    && test -s "$GIT_SSL_CAINFO" \
    && test -s "$NIX_SSL_CERT_FILE" \
    && test -s "$SSL_CERT_FILE" \
    && test ! -L /etc/ssl/certs/ca-bundle.crt \
    && test -x "$(readlink -f /opt/ci-tools)/bin/git" \
    && test -s /etc/nix/machines \
    && test -s /root/.ssh/config \
    && test ! -L /etc/nix/nix.conf \
    && test ! -L /etc/passwd \
    && test ! -L /etc/group \
    && grep -q '^root:' /etc/passwd \
    && grep -q '^nixbld:' /etc/group \
    && grep -q 'builders = @/etc/nix/machines' /etc/nix/nix.conf \
    && grep -q 'User nixbuilder' /root/.ssh/config \
    && ! grep -q 'User root' /root/.ssh/config

RUN ln -sfn "$(readlink -f /nix/var/nix/profiles/default)" \
    /nix/var/nix/gcroots/nix-profile-root

WORKDIR /workspace

ENTRYPOINT []
CMD ["/bin/sh"]