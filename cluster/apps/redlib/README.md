# Redlib

Redlib is available through the internal gateway at
`https://redlib.internal.gustend.net`. It is stateless and needs no persistent
storage.

The Compose template references an `.env` file, but its contents were not
provided. The deployment therefore uses Redlib's defaults. To customize it, add
the desired environment variables to the deployment, using a ConfigMap for
non-sensitive settings and the cluster's ExternalSecret integration for secrets.
See the [upstream configuration example](https://github.com/redlib-org/redlib/blob/main/.env.example)
for available settings.
