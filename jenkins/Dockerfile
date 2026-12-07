FROM jenkins/jenkins:lts-jdk21

USER root
# Docker CLI (+ buildx) para construir imágenes usando el Docker del host
COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker
COPY --from=docker:cli /usr/local/libexec/docker/cli-plugins /usr/local/libexec/docker/cli-plugins
# kubectl para desplegar en GKE (token de una cuenta de servicio de Kubernetes, sin plugin de gcloud)
RUN curl -fsSL -o /usr/local/bin/kubectl \
      "https://dl.k8s.io/release/v1.36.0/bin/linux/$(dpkg --print-architecture)/kubectl" \
 && chmod +x /usr/local/bin/kubectl

USER jenkins
RUN jenkins-plugin-cli --plugins \
    git github workflow-aggregator docker-workflow credentials-binding pipeline-stage-view