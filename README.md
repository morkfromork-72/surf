# SURF Research Cloud — Components & Ansible Playbooks

Repository met Ansible playbooks voor gebruik als **SURF Research Cloud (SRC) Components** op Ubuntu servers.

## Structuur
- `playbooks/ubuntu-base.yml` — Basisconfiguratie voor Ubuntu servers (updates, basispakketten zoals `curl`, `git`, `htop`, `tmux`, `net-tools`, `vim`, `zstd`).

## Gebruik in SURF Research Cloud
1. Ga in het SURF Research Cloud portaal naar **Catalog → Components → New Component**.
2. Vul bij **Script repository** deze repo-URL in: `https://github.com/morkfromork-72/surf.git` (branch `main`).
3. Kies bij **Playbook** het gewenste pad, bijv. `playbooks/ubuntu-base.yml`.
4. Koppel het component aan een eigen Catalog Item (bijv. op basis van Ubuntu 22.04 / 24.04).
