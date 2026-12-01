FROM ghcr.io/seerr-team/seerr:preview-new-oidc

# Custom build for testing the preview-new-oidc tag's built-in OIDC support.
# OIDC providers are configured in the Seerr settings.json (via the UI at
# Settings → General → OIDC Provider) — no env vars needed except that
# the image must be able to reach the IdP's discovery URL.
#
# Build + push:
#   docker build -t git.rostor.cloud/jacobdanielrose/seerr:preview-new-oidc .
#   docker push git.rostor.cloud/jacobdanielrose/seerr:preview-new-oidc
