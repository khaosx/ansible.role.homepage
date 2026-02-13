# ansible.role.homepage

Deploy and manage [Homepage](https://gethomepage.dev/) as a Docker Compose stack.

## What this role does

- Creates `/opt/stacks/homepage`
- Installs and allows the `Homepage` UFW app profile
- Renders Homepage configuration under `/opt/stacks/homepage/config`
- Renders `docker-compose.yml`
- Deploys/updates Homepage via `community.docker.docker_compose_v2`

## Requirements

- Ubuntu host with Docker Engine and Docker Compose plugin installed
- `community.docker` collection on the controller
- `ufw_profiles` role available on the controller (for profile-based firewall management)
- External Docker networks `core` and `proxy` already present

## Key variables

- `homepage_enabled`
- `homepage_port`
- `homepage_title`
- `homepage_services`
- `homepage_bookmarks`
- `homepage_widgets`

See `defaults/main.yml` for the full variable surface.

## Example play

```yaml
- name: Deploy Homepage
  hosts: concierge
  become: true
  roles:
    - role: homepage
```

## License

MIT
