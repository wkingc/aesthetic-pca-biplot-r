FROM rocker/r-ver:4.6.2

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates curl git wget fonts-dejavu-core \
    libcurl4-openssl-dev libssl-dev libxml2-dev libicu-dev libuv1-dev \
    libfontconfig1-dev libfreetype6-dev libharfbuzz-dev libfribidi-dev \
    libjpeg-dev libpng-dev libtiff-dev \
    && /rocker_scripts/install_quarto.sh 1.7.34 \
    && useradd --create-home --shell /bin/bash vscode

USER vscode
# Keep Linux packages and cache links out of the host's renv library.
ENV RENV_PATHS_LIBRARY=/home/vscode/renv-library
