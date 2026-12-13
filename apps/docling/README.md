# Docling

Convert PDFs, Office files, HTML, images and other documents into Markdown and structured document data. This deployment runs the upstream Docling Serve CPU image with a browser UI and its REST API.

## Supported setup

- CPU-only stable image channel (`quay.io/docling-project/docling-serve-cpu:latest`), with automatic updates whenever the tag is pulled.
- Browser and API access bound to Docker host loopback by default.
- No dedicated database or cache in this deployment.
- No application-managed persistent volume in the base deployment.
- Docker health check calls Docling Serve's `/health` endpoint using Python in the image.
- CPU variants support Linux on AMD64 and ARM64, subject to upstream image availability.

The `latest` tag is the upstream maintained base-image channel. Release-specific tags, CUDA and AMD/ROCm acceleration are outside this repository's supported setup. See the [container image guide](https://github.com/docling-project/docling-serve#container-images) for alternatives.

## Before you start

- Install Docker Engine and the Docker Compose plugin (`docker compose`).
- Allow enough memory and free disk space for the image, model downloads and documents you convert. The upstream CPU image is several gigabytes and model loading can use substantial memory.
- Give conversion containers access to local timeouts and network resources if they need to download remote source URLs.
- ARM64, Portainer and Dockge have not been tested by this repository.

## Quick start

`.env` is optional. The defaults publish Docling on `127.0.0.1:5001` with the UI enabled.

From the repository root:

```bash
cd apps/docling
docker compose up -d
docker compose ps
```

Open <http://localhost:5001/ui> on the Docker host. The API documentation is at <http://localhost:5001/docs>. No login account is created because this deployment does not include a built-in user database.

Initial startup can take several minutes while models are downloaded or loaded. Then convert a small disposable HTTP source:

```bash
curl -X POST 'http://localhost:5001/v1/convert/source' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{"sources":[{"kind":"http","url":"https://arxiv.org/pdf/2501.17887"}]}'
```

For a remote Docker host, open the service through an SSH tunnel:

```bash
ssh -N -L 5001:127.0.0.1:5001 user@server
```

Then open <http://localhost:5001/ui> on your computer. The default bind is loopback, so it is not reachable through the server's LAN address.

## Configuration

Copy the example only when changing the defaults:

```bash
cp .env.example .env
# Edit .env, then apply the changes.
docker compose up -d
```

| Variable | Default | Purpose |
|---|---|---|
| `DOCLING_PORT` | `5001` | Browser and API port on the Docker host |
| `DOCLING_BIND_ADDRESS` | `127.0.0.1` | Host interface that accepts connections |

The deployment does not set an API key by default. If you need Docling's native API key, uncomment `DOCLING_API_KEY` in `.env`, set a strong unique value, and add this mapping to an untracked `compose.override.yaml`:

```yaml
services:
  docling:
    environment:
      DOCLING_SERVE_API_KEY: ${DOCLING_API_KEY:?Set DOCLING_API_KEY in .env}
```

Compose automatically merges this override. Recreate the service with `docker compose up -d`, and send `X-Api-Key: your-key` with API requests. Do not expose the unprotected service to a network: use the API key or a trusted reverse proxy with authentication. `0.0.0.0` publishes every IPv4 interface and may include untrusted networks. Use HTTPS and appropriate upload limits for remote access.

Do not pass an empty `DOCLING_SERVE_API_KEY`. Docling rejects an empty value during startup; leave the mapping out for the default loopback-only setup.

Native Docling settings such as UI access and worker behavior are maintained directly in `compose.yaml`. The upstream [configuration reference](https://github.com/docling-project/docling-serve/blob/main/docs/configuration.md) explains advanced options.

## Extensions

| Extension | Purpose | Prerequisite |
|---|---|---|
| `compose.shared-network.yaml` | Attach Docling to the shared `stacklab` network | Create the external network once with `docker network create stacklab` |

Enable it with:

```bash
docker compose -f compose.yaml -f extensions/compose.shared-network.yaml up -d
```

The extension is not required for direct browser or API use. See [extensions](extensions/README.md) and [shared Compose networking](../../docs/extensions.md).

## Your data

This base deployment does not declare a named volume or bind mount. Uploaded content is handled from request data, and Docling scratch or model-cache data is container-managed unless upstream configuration changes it. `docker compose down` removes the container but not source code or other host data. Recreate the container before assuming the conversion cache will survive.

Do not mount arbitrary host directories unless you have verified the upstream-supported paths and permissions. A named volume would be required before any future setting is documented as persistent.

## Back up and restore

This deployment has no supported application data to back up. Back up source documents and conversion outputs wherever those files are stored outside the container. The container itself can be recreated with `docker compose up -d`.

After recreating, open `/docs` or `/ui` and submit a small known-good conversion. The result check proves the new container can load the service and process a document.

## Update

Review the upstream [release notes](https://github.com/docling-project/docling-serve/releases) first. The CPU image's `latest` tag may introduce a new release when it is pulled.

```bash
docker compose pull
docker compose up -d
docker compose ps
```

Open `/ui` and repeat the disposable conversion. Record the resolved image ID if you need a reproducible rollback or support report.

## Troubleshooting

| Symptom | Check or action |
|---|---|
| Container restarts with an `api_key` validation error | An empty `DOCLING_SERVE_API_KEY` is being passed, often from a Compose override. Remove that mapping for the default setup, or set a non-empty key as described above. Check `docker compose config` to inspect the resolved environment, then recreate the service. |
| Container exits or startup takes a long time | The CPU image is large and model loading needs memory and disk. Check `docker compose logs --tail=100 docling` and Docker disk usage. |
| Cannot reach the UI from another computer | The default bind is loopback. Use the SSH tunnel or configure a LAN bind and API protection. |
| Port is already occupied | Change `DOCLING_PORT` in `.env`, then recreate the container. |
| Conversion fails to download a source URL | Confirm the container can reach the URL and DNS. `DOCLING_SERVE_ENABLE_REMOTE_SERVICES` must be configured only if a pipeline component needs remote services. |
| API key is rejected | Send `X-Api-Key` with the configured key and confirm the optional mapping in `compose.override.yaml` matches `DOCLING_API_KEY` in `.env`. |

For generic Docker commands, see [shared troubleshooting](../../docs/troubleshooting.md).

## About this setup

This setup follows the upstream Docling Serve container guidance, uses the CPU-only stable image channel and enables the browser UI. It publishes port 5001 on loopback, keeps the base deployment free of unrelated services and exposes an optional API key and shared-network extension.

The container has been started on Linux AMD64 and its `/health` endpoint has responded successfully. A document conversion and cross-project network test have not been completed.

- [Official website](https://docling.ai/)
- [Application documentation](https://docling-project.github.io/docling/)
- [Docling Serve documentation](https://github.com/docling-project/docling-serve/tree/main/docs)
- [Source repository](https://github.com/docling-project/docling-serve)
- [Container image](https://quay.io/repository/docling-project/docling-serve-cpu)
- [Release notes](https://github.com/docling-project/docling-serve/releases)
- [License](https://github.com/docling-project/docling-serve/blob/main/LICENSE)
- [Upstream support](https://github.com/docling-project/docling/discussions)
- [Security policy](https://github.com/docling-project/docling-serve/blob/main/.github/SECURITY.md)
