# syntax=docker/dockerfile:1
# Image of a client: the image of suitecrm-core, with the client's own
# versions of the extensions (composer.json). Everything else — SuiteCRM, its
# French configuration, the scripts, the extensions of the core — comes from
# the core image; Dependabot proposes its new versions (FROM line below).

FROM ghcr.io/david-grosskost/suitecrm-core:0.31.0 AS core

# The client's extensions (Composer type suitecrm-extension of composer.json),
# checked and built into Module Loader packages by the core's own tool, against
# the SuiteCRM version of the core image.
FROM composer:2 AS vendor
WORKDIR /app
COPY composer.json composer.lock ./
RUN --mount=type=cache,target=/tmp/composer-cache,sharing=locked \
    COMPOSER_CACHE_DIR=/tmp/composer-cache \
    composer install --no-interaction --no-progress --no-scripts
COPY --from=core /usr/local/share/suitecrm/build/ /build/
RUN php -d phar.readonly=0 /build/extensions-catalog.php "$(cat /build/suitecrm-version)" vendor catalog

# The core image, its catalogue of extensions merged with the client's: a
# version of the client replaces the core's, the others stay.
FROM core AS base

# Debian security updates published since the core image was built: a client
# release does not wait for a new core version to get them. The release build
# sets SECURITY_REFRESH to a new value each time (suitecrm-devkit release.yml),
# so this layer is never reused from the cache.
ARG SECURITY_REFRESH=
RUN echo "Mises à jour de sécurité : ${SECURITY_REFRESH:-cache local}" \
 && apt-get update \
 && apt-get upgrade -y \
 && rm -rf /var/lib/apt/lists/*

COPY --from=vendor /app/catalog/ /tmp/client-catalog/
RUN php /usr/local/share/suitecrm/build/catalog-merge.php /tmp/client-catalog
