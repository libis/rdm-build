FROM almalinux:10

# s6-overlay version
ARG S6_OVERLAY_VERSION=3.2.3.2
ARG S6_OVERLAY_NOARCH_SHA256=5379750ed30a84bbd2e2dd74847ba6b5bd29cd0b2e3ea2ec58049b57eb2eda12
ARG S6_OVERLAY_X86_64_SHA256=e6befcc96a437a3831386ecfc51808c5d3e939dc5fe3c02ae9284599e8aa2408

# Set proper locale
ENV LC_ALL=C.UTF-8

COPY shibboleth.repo /etc/yum.repos.d/shibboleth.repo

# Install:
# - apache web server v 2.4
# - shibboleth
# - s6-overlay
# And:
# - remove default web server configuration files
RUN echo "Installing web server ..." \
 && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-AlmaLinux-10 \
 && dnf install --skip-broken --rpmverbosity=critical --nodocs -q -y httpd mod_ssl \
 && echo "Installing Shibboleth ..." \
 && dnf install --skip-broken --rpmverbosity=critical --nodocs -q -y shibboleth.x86_64 shibboleth-embedded-ds \
 && echo "Installing S6 Overlay ..." \
 && curl -fsSL -o /tmp/s6-overlay-noarch.tar.xz \
    https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-noarch.tar.xz \
 && curl -fsSL -o /tmp/s6-overlay-x86_64.tar.xz \
    https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-x86_64.tar.xz \
 && echo "${S6_OVERLAY_NOARCH_SHA256}  /tmp/s6-overlay-noarch.tar.xz" | sha256sum -c - \
 && echo "${S6_OVERLAY_X86_64_SHA256}  /tmp/s6-overlay-x86_64.tar.xz" | sha256sum -c - \
 && tar -C / -Jxpf /tmp/s6-overlay-noarch.tar.xz \
 && tar -C / -Jxpf /tmp/s6-overlay-x86_64.tar.xz \
 && rm -f /tmp/s6-overlay-*.tar.xz \
 && echo "Cleaning up ..." \
 && dnf clean all -q -y \
 && rm -rf /var/cache/dnf /var/cache/yum

# Custom attributes-map.xml for Dataverse
COPY attribute-map.xml /etc/shibboleth/

# s6-overlay supervisor
ENTRYPOINT [ "/init" ]

# s6-overlay service scripts
COPY services.d/ /etc/services.d/
COPY fix-attrs.d/ /etc/fix-attrs.d/

# Change IDs for user and group shibd
ARG USER_ID=1000
ARG GROUP_ID=1000
RUN find / -xdev -user shibd -exec chown ${USER_ID} {} \;  \
 && find / -xdev -group shibd -exec chgrp ${GROUP_ID} {} \;  \
 && groupmod --gid ${GROUP_ID} shibd  \
 && usermod --uid ${USER_ID} shibd
