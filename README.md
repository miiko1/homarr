# homarr

[Homarr](https://homarr.dev) dashboard — homelab. Dockhand git stack.

- Port: 7575
- Data: bind `./homarr/appdata` → `/appdata` (stays in the stack dir on the host)
- Env (Dockhand encrypted store): `SECRET_ENCRYPTION_KEY`