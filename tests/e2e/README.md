# E2E Tests

This directory contains end-to-end tests for the project.

## Active Directory

The tests require an Active Directory to run. There is a VM on the Proxmox
cluster [`proxmox.knut.univention.de`](https://proxmox.knut.univention.de), node
`uni-pve-01`, VMID `204`, named `nubus-w2k19ad-directory-importer`. It is a
Windows Server 2019 domain controller for the `ad.test` domain. The
VM has a snapshot called `base` (including VM state), which is the one that
should be used for the tests: rolling back to it also turns the VM on.

The VM's network is DHCP-assigned, so its IP is only known after it boots. The
CI job discovers it via the QEMU guest agent (see `.gitlab-ci.yml`). The
required CI/CD variables are `PROXMOX_API_TOKEN_ID` and
`PROXMOX_API_TOKEN_SECRET`, an API token for the Proxmox cluster.

## Running the tests

To run the tests locally, revert the VM to its `base` snapshot via the Proxmox
UI or API, then find its current IP (e.g. via the Proxmox UI's "Summary" tab,
since it's DHCP-assigned) and export it as `AD_IP`:

```bash
export AD_IP="<the VM's current IP>"
```

The `test` service's `docker-compose.yml` maps this IP to the hostname
`WIN-N8V5GD1V1L.ad.test` via `extra_hosts` (that's the hostname baked into
`$E2E_DIRECTORY_IMPORTER_CONFIG`'s `ldap_uri` — it doesn't need to match the
VM's actual Windows computer name, just whatever the connector config expects;
override it with `AD_HOST` if that ever changes).

Then, you need to create the file `tests/e2e/importer-config.yaml` with the
content from the CI/CD variable `$E2E_DIRECTORY_IMPORTER_CONFIG`.

Then run from the `tests/` directory:

```bash
cd tests

# Build custom images (udm-rest-api with OX handlers, udm-data-loader with OX extended attributes)
docker compose build udm-rest-api udm-data-loader

# Start dependencies; udm-data-loader loads OX extended attributes into LDAP before completing
docker compose down -v && docker compose up --no-build --wait udm-data-loader

# Run the e2e tests
docker compose run test -- pytest tests/e2e --connector-config=tests/e2e/importer-config.yaml
```
