FROM ghcr.io/actions/actions-runner:2.338.2@sha256:6d0b2d80d80f143f77dcb676e50920100bbb547e39e883454d57f45ab8c31300

ARG GH_VERSION=2.105.0

USER root
# gh's .deb is checked against the checksums file from the same release.
RUN ARCH=$(dpkg --print-architecture) \
    && DEB="gh_${GH_VERSION}_linux_${ARCH}.deb" \
    && cd /tmp \
    && curl -fsSLO "https://github.com/cli/cli/releases/download/v${GH_VERSION}/${DEB}" \
    && curl -fsSL "https://github.com/cli/cli/releases/download/v${GH_VERSION}/gh_${GH_VERSION}_checksums.txt" \
         | grep " ${DEB}$" | sha256sum -c - \
    && dpkg -i "${DEB}" \
    && rm "${DEB}"

# dirmngr is required by sonarqube-scan-action v8+ which verifies the
# scanner binary signature via GPG keyserver lookups before running.
# Not version-pinned: dirmngr needs gpgconf at exactly its own version, and an
# unpinned install upgrades gpg/gpgconf/gpg-agent/gpgv with it when needed.
RUN apt-get update \
    && apt-get install -y --no-install-recommends dirmngr \
    && rm -rf /var/lib/apt/lists/*
USER runner
