## tfr42/deegree:3.4
#
# This file is available under the following license:
# under LGPL 2.1 (LICENSE.TXT) Copyright 2020 Torsten Friebe <tfr@users.sourceforge.net>
FROM tomcat:8.5-jdk8

# set deegree version
ARG DEEGREE_VERSION=3.4.35
ENV CATALINA_OPTS="-Djavax.xml.transform.TransformerFactory=net.sf.saxon.TransformerFactoryImpl"

LABEL maintainer="Torsten Friebe <tfr@sourceforge.net>" \
  org.opencontainers.image.title="deegree webservices" \
  org.opencontainers.image.description="deegree webservices container image for testing" \
  org.opencontainers.image.created="${BUILD_DATE}" \
  org.opencontainers.image.source="${VCS_URL}" \
  org.opencontainers.image.revision="${VCS_REF}" \
  org.opencontainers.image.version="${DEEGREE_VERSION}" \
  org.opencontainers.image.licenses="LGPL-2.1-only"

# download deegree war file
RUN curl https://repo.deegree.org/content/repositories/public/org/deegree/deegree-webservices/${DEEGREE_VERSION}/deegree-webservices-${DEEGREE_VERSION}.war -o /usr/local/tomcat/webapps/deegree-webservices.war

HEALTHCHECK --interval=30s --timeout=10s --start-period=120s --retries=3 \
    CMD ["curl", "--fail", "--silent", "--show-error", "--max-time", "5", \
        "--output", "/dev/null", "http://127.0.0.1:8080/deegree-webservices/"]

EXPOSE 8080
# run tomcat
CMD ["catalina.sh", "run"]