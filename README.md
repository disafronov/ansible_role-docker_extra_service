# ansible_role-docker_extra_service

Start your Docker container as systemd service.

```yaml
docker_extra_service:
  example:
    run: >-
      --env-file .env
      --volume ./config/settings.yaml:/etc/example/settings.yaml:ro
      example/image:latest
    files:
      .env:
        content: |
          EXAMPLE=value
        mode: "0600"
      config/settings.yaml:
        content: |
          enabled: true
```

Each service requires a non-empty string `run` containing arguments to `docker run` after the role-managed `-d --name <service>`. Service names must match Docker's container-name syntax (`^[a-zA-Z0-9][a-zA-Z0-9_.-]*$`). The `run` string is parsed according to systemd command-line syntax, not shell syntax. No shell is invoked. Systemd specifier and environment expansion still apply: use `%%` and `$$` for literal percent and dollar characters, respectively. Optional `files` maps relative paths to objects with string `content` and optional `owner`, `group`, `mode` (defaults root, root, "0600"). Modes must be quoted three- or four-digit octal strings. Paths must be non-empty relative strings without empty, dot or dot-dot components. Parent directories are created automatically. Content is subject to Ansible templating; use `!unsafe` or an appropriate lookup for literal template syntax.

The working directory is `/opt/docker-extra_<service>`. Files are not automatically deleted when removed from inventory. The unit creates its named container on activation and stops and removes it on deactivation. An existing container with the same name causes startup to fail. Do not use `--rm` in `run`, because the unit explicitly removes the container after stopping it. Changes to the unit or managed files trigger a restart.

Breaking change: `parameters` is replaced by `run`; `env` is replaced by `files`. No implicit `--env-file .env` is supplied. Existing files are not migrated or removed automatically.
