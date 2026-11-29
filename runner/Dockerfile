FROM ghcr.io/actions/actions-runner:2.338.2@sha256:6d0b2d80d80f143f77dcb676e50920100bbb547e39e883454d57f45ab8c31300

ARG GH_VERSION=2.105.0

# apt resolves against snapshot.ubuntu.com as of this timestamp, so dirmngr and
# every dependency it pulls in are fixed. dirmngr must match the base image's
# gpgconf exactly (Depends: gpgconf (= <version>)); when a base image bump moves
# gpg, raise DIRMNGR_VERSION and the snapshot together.
ARG UBUNTU_SNAPSHOT=20261028T000000Z
ARG DIRMNGR_VERSION=2.4.4-2ubuntu17.6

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
# Only ubuntu.sources is read. The base image also lists the git-core PPA, and
# Launchpad's PPA snapshots don't reach back far enough (404 on update); nothing
# here comes from the PPA. --snapshot goes on install too: update also fetches
# the live archive lists, and without it install resolves against those.
RUN set -- --snapshot "${UBUNTU_SNAPSHOT}" \
        -o Dir::Etc::SourceList=/etc/apt/sources.list.d/ubuntu.sources \
        -o Dir::Etc::SourceParts=/dev/null \
    && apt-get update "$@" \
    && apt-get install -y --no-install-recommends "$@" "dirmngr=${DIRMNGR_VERSION}" \
    && rm -rf /var/lib/apt/lists/*
USER runner
