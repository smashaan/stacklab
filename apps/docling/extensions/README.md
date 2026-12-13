# Extensions

The shared-network extension lets another Stacklab Compose project reach Docling through the container network.

## Shared network

**File:** `compose.shared-network.yaml`

Create the external network once if it does not already exist:

```bash
docker network create stacklab
```

Start Docling with the extension:

```bash
docker compose -f compose.yaml -f extensions/compose.shared-network.yaml up -d
```

Use the same ordered file list for `pull`, `ps`, `logs` and `down`. To remove the extension, stop it with the extension included, update the command, then recreate the deployment:

```bash
docker compose -f compose.yaml -f extensions/compose.shared-network.yaml down
docker compose -f compose.yaml up -d
```

The network is optional and does not change the published host port. Other containers can reach Docling as `docling:5001` after attaching to `stacklab`. This repository has not runtime-tested cross-project conversion.

See [shared Compose extensions](../../../docs/extensions.md) for the complete workflow.
