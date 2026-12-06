FROM mcr.microsoft.com/devcontainers/typescript-node
RUN apt-get update \
    && apt-get -y install --no-install-recommends git socat curl gnupg gnupg2 apt-transport-https ca-certificates openssh-server mosh micro libevent-dev libncurses-dev pkg-config bison build-essential xclip \
    && curl -LsSf https://astral.sh/uv/install.sh | env CARGO_HOME=/usr/local UV_INSTALL_DIR=/usr/local/bin sh \
    && curl -sLf --retry 3 --tlsv1.2 --proto "=https" 'https://packages.doppler.com/public/cli/gpg.DE2A7741A397C129.key' | gpg --dearmor -o /usr/share/keyrings/doppler-archive-keyring.gpg \
    && echo "deb [signed-by=/usr/share/keyrings/doppler-archive-keyring.gpg] https://packages.doppler.com/public/cli/deb/debian any-version main" | tee /etc/apt/sources.list.d/doppler-cli.list \
    && apt-get update && apt-get install -y doppler


# Build a current tmux from source (Debian bookworm's apt tmux is old).
# Bump TMUX_VERSION (and TMUX_SHA256) to keep tmux up to date.
ARG TMUX_VERSION=3.7b
ARG TMUX_SHA256=87f2e99e3b685973f2ca002ffd6ed7e51a5744f7009daae5a15670b6d532db96
RUN curl -fsSL -o /tmp/tmux.tar.gz "https://github.com/tmux/tmux/releases/download/${TMUX_VERSION}/tmux-${TMUX_VERSION}.tar.gz" \
    && echo "${TMUX_SHA256}  /tmp/tmux.tar.gz" | sha256sum -c - \
    && mkdir -p /tmp/tmux-src \
    && tar -xzf /tmp/tmux.tar.gz -C /tmp/tmux-src --strip-components=1 \
    && cd /tmp/tmux-src \
    && ./configure --prefix=/usr/local \
    && make -j"$(nproc)" \
    && make install \
    && rm -rf /tmp/tmux.tar.gz /tmp/tmux-src
USER node
ENV USER_HOME_DIR=/home/node
# The goose installer downloads the release tarball to the current working
# directory (curl --output <name>), which is '/' by default and not writable by
# the non-root 'node' user -> "Failed to download" (curl exit 23). Run node-user
# steps from a writable home directory.
WORKDIR /home/node

# oh-my-zsh refuses to load completions from directories writable by group or
# others ("Insecure completion-dependent directories detected"). These images
# run with umask 002, so a cache/completions directory created by oh-my-zsh at
# first shell start is 775 and the warning fires in every new container. The
# RUN below creates it with a strict mode, so oh-my-zsh reuses that instead.
RUN if [ -d "$HOME/.oh-my-zsh" ]; then rm -rf "$HOME/.oh-my-zsh"; fi \
    && sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended \
    && mkdir -p "$HOME/.oh-my-zsh/cache/completions" \
    && chmod 755 "$HOME/.oh-my-zsh/cache" "$HOME/.oh-my-zsh/cache/completions" \
    && git clone https://github.com/zsh-users/zsh-syntax-highlighting.git $HOME/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting \
    && git clone https://github.com/zsh-users/zsh-autosuggestions $HOME/.oh-my-zsh/custom/plugins/zsh-autosuggestions \
    && git clone --depth=1 https://github.com/romkatv/powerlevel10k.git $HOME/.oh-my-zsh/custom/themes/powerlevel10k \
    && curl https://cursor.com/install -fsS | bash \
    && uv tool install --python 3.11 git+https://github.com/github/spec-kit.git \
    && curl -fsSL https://antigravity.google/cli/install.sh | bash \
    && mkdir -p "$HOME/.local/bin" \
    && GOOSE_ARCH="$(uname -m | sed 's/arm64/aarch64/')" \
    && GOOSE_ASSET="goose-${GOOSE_ARCH}-unknown-linux-gnu.tar.bz2" \
    && GOOSE_TAG="$(curl -fsSL --retry 3 --retry-all-errors --retry-delay 3 https://api.github.com/repos/aaif-goose/goose/releases/latest | sed -n 's/.*"tag_name": "\([^"]*\)".*/\1/p' || true)" \
    && if [ -z "$GOOSE_TAG" ]; then echo "WARN: could not resolve latest goose tag; using 'stable'"; fi \
    && rm -f /tmp/goose.tar.bz2 \
    && for TAG in ${GOOSE_TAG:-} stable; do echo "Trying goose ${TAG} (${GOOSE_ARCH})..."; if curl -fsSL --retry 2 --retry-all-errors --retry-delay 2 -o /tmp/goose.tar.bz2 "https://github.com/aaif-goose/goose/releases/download/${TAG}/${GOOSE_ASSET}"; then GOOSE_TAG="$TAG"; break; fi; echo "WARN: ${TAG} has no ${GOOSE_ASSET}; trying the next tag"; done \
    && [ -s /tmp/goose.tar.bz2 ] || { echo "ERROR: no goose release provides ${GOOSE_ASSET}"; exit 1; } \
    && echo "Installing goose ${GOOSE_TAG} (${GOOSE_ARCH})..." \
    && mkdir -p /tmp/goose-extract \
    && tar -xjf /tmp/goose.tar.bz2 -C /tmp/goose-extract \
    && install -m 0755 /tmp/goose-extract/goose "$HOME/.local/bin/goose" \
    && "$HOME/.local/bin/goose" --version \
    && rm -rf /tmp/goose.tar.bz2 /tmp/goose-extract

# Add uv tools and goose to PATH for the non-root user
ENV PATH="$USER_HOME_DIR/.local/bin:$PATH"

RUN mkdir -p $HOME/.wrangler

USER root

# Ensure zsh is the default shell for the node user
RUN chsh -s /usr/bin/zsh node

COPY --chown=node:node .zshrc .p10k.zsh /home/node/

# Create the .ssh directory
RUN mkdir -p /home/node/.ssh

# Dynamically pull all your public keys from GitHub
RUN curl -fsSL https://github.com/nickbrett1.keys > /home/node/.ssh/authorized_keys

# Set permissions
RUN chown -R node:node /home/node/.ssh \
    && chmod 700 /home/node/.ssh \
    && chmod 600 /home/node/.ssh/authorized_keys

USER node
