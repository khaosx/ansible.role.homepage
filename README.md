# Role: homepage

## Description

Deploy and manage [Homepage](https://gethomepage.dev/) as a Docker Compose stack,
including generated configuration, compose deployment, and optional UFW profile
application.

## Requirements

- Ansible >= 2.15
- Target OS: Ubuntu
- `community.docker` collection installed on the controller
- `ufw_profiles` role available when `homepage_ufw_allow_applications` is non-empty
- Docker Engine and Docker Compose plugin installed on the target host
- External Docker networks defined by `homepage_network_core_name` and `homepage_network_proxy_name`

## Privilege Escalation

requires_become: true

## Role Variables

| Variable | Default | Required | Description |
|---|---|---|---|
| `homepage_enabled` | `true` | No | Enable or disable the role. |
| `homepage_project_name` | `"homepage"` | No | Docker Compose project name. |
| `homepage_stacks_dir` | `"/opt/stacks"` | No | Parent directory for stack deployments. |
| `homepage_stack_dir` | `"{{ homepage_stacks_dir }}/{{ homepage_project_name }}"` | No | Full stack directory path. |
| `homepage_compose_filename` | `"docker-compose.yml"` | No | Rendered compose filename. |
| `homepage_compose_pull` | `"always"` | No | Compose pull policy passed to `docker_compose_v2`. |
| `homepage_restart_policy` | `"unless-stopped"` | No | Container restart policy. |
| `homepage_image` | `"ghcr.io/gethomepage/homepage:latest"` | No | Homepage image reference. |
| `homepage_container_name` | `"homepage"` | No | Container name. |
| `homepage_port` | `3000` | No | Host port mapped to container port `3000`. |
| `homepage_timezone` | `"{{ site_timezone | default('UTC') }}"` | No | Container timezone. |
| `homepage_allowed_hosts` | `"{{ inventory_hostname }}.{{ site_domain | default('localdomain') }}:3000,homepage.khaosx.io,localhost,127.0.0.1"` | No | `HOMEPAGE_ALLOWED_HOSTS` value. |
| `homepage_use_docker_integration` | `true` | No | Mount Docker socket for integration widgets. |
| `homepage_network_core_name` | `"core"` | No | External core network name. |
| `homepage_network_proxy_name` | `"proxy"` | No | External proxy network name. |
| `homepage_network_core_external` | `true` | No | Mark core network as external. |
| `homepage_network_proxy_external` | `true` | No | Mark proxy network as external. |
| `homepage_title` | `"Concierge"` | No | Homepage UI title. |
| `homepage_description` | `"Unified interface for infrastructure services"` | No | Homepage UI description. |
| `homepage_services` | `[...]` | No | Service groups and items rendered to `services.yaml`. |
| `homepage_bookmarks` | `[...]` | No | Bookmark groups and items rendered to `bookmarks.yaml`. |
| `homepage_widgets` | `[...]` | No | Widget configuration rendered to `widgets.yaml`. |
| `homepage_dirs` | `["{{ homepage_stack_dir }}", "{{ homepage_stack_dir }}/config"]` | No | Directories ensured on target host. |
| `homepage_ufw_profiles_catalog` | `[...]` | No | UFW profile catalog passed to `ufw_profiles`. |
| `homepage_ufw_allow_applications` | `["Homepage"]` | No | UFW application profiles to allow. |

## Dependencies

- `ufw_profiles` role (runtime dependency when `homepage_ufw_allow_applications` is non-empty)
- `community.docker` collection

## Capabilities

- Validates Docker Engine and Docker Compose availability.
- Creates stack and config directories.
- Optionally applies UFW app profiles via `ufw_profiles`.
- Renders Homepage config and compose files from templates.
- Deploys and updates the stack with `community.docker.docker_compose_v2`.

## Outbound Artifacts

- Directories under `homepage_stack_dir`.
- Config files under `{{ homepage_stack_dir }}/config/`:
  - `settings.yaml`
  - `services.yaml`
  - `bookmarks.yaml`
  - `widgets.yaml`
  - `docker.yaml`
- Compose file at `{{ homepage_stack_dir }}/{{ homepage_compose_filename }}`.
- Running `homepage` compose project resources.

## Idempotency

true

## Atomic

false

## Rollback

No automated rollback is implemented. Rollback is performed by restoring template
backups and redeploying a previous compose/image state.

## Supported Platforms

- Ubuntu

## Example Playbook

```yaml
- name: Deploy homepage
  hosts: concierge
  become: true
  roles:
    - role: khaosx.homelab.homepage
```

## License

MIT
