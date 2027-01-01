# No-IP bot for OpenMediaVault

Keeps a free [No-IP](https://www.noip.com/) hostname alive without the monthly click.

> **Status:** new. The bot's own tests pass with these locked packages, but the container setup has not been confirmed on a NAS yet.

## Why

No-IP offers free dynamic DNS names, such as `example.ddns.net`, that point to a home connection whose IP address changes. Free names must be confirmed every 30 days. If you miss it, the name expires, and anything that relies on it stops working: VPN, remote access or renewal of a TLS certificate for that name.

No-IP's API has no operation for confirming a name, so it has to be done on the website or through the link in No-IP's email. [dwightmulcahy/noip-bot](https://github.com/dwightmulcahy/noip-bot) automates the website: it logs in with a real browser, reads the emailed login code if No-IP asks for one, and confirms the names that are due.

This repository does not contain the bot itself. It is a Docker Compose setup for running it on a NAS with [OpenMediaVault](https://www.openmediavault.org/), designed for people who do not want to hand their passwords to an image that can change at any time:

- **No custom image.** It uses the official `selenium/standalone-chromium` image unmodified, pinned by digest (amd64 and arm64). Nothing is built.
- **Fixed code.** The bot is a Git submodule at a reviewed commit, mounted read-only. It changes only when you update it.
- **Locked packages.** Python packages are fixed by version and checksum.
- **Limited container.** The bot runs as a normal user with a read-only file system and no extra privileges, and opens no ports.
- **Safe start.** Dry run is on by default: it logs in and reports, but confirms nothing.

## Before you use it

- The bot hides from No-IP that it is automated. No-IP could suspend the account.
- It needs your No-IP password and, for emailed login codes, a Gmail app password. A separate Gmail account that only receives No-IP's mail is safer than your main one.
- `data/` holds screenshots of No-IP pages. Keep it private.
- Website changes can break it. Keep No-IP's reminder emails on, and confirm by hand until the bot has done it once.
- Paying for a No-IP plan also removes the monthly confirmation.

## Contents

| Path | Content |
|---|---|
| `app/` | The bot, [dwightmulcahy/noip-bot](https://github.com/dwightmulcahy/noip-bot), as a Git submodule fixed at a reviewed commit |
| `gmail-sender/` | The mail package the bot needs, [paulc/gmail-sender](https://github.com/paulc/gmail-sender) (`gmail` 0.6.3), as a Git submodule because PyPI has no ready-made build |
| `requirements.lock` | All other Python packages, locked by version and checksum |
| `compose.yaml`, `env.example` | To paste into OMV; the template holds no credentials |
| `deps/`, `data/` | Created on the NAS and ignored by Git |

## Setup on the NAS, as root

    git clone --recurse-submodules <this repository> /path/to/noip-bot
    cd /path/to/noip-bot
    id <your NAS user>          # note uid and gid
    mkdir -p deps data && chown <uid>:<gid> deps data && chmod 700 data

Then in OMV, Services > Compose > Files: add `noip-bot`, paste `compose.yaml`, paste `env.example` into Environment, fill in the values there only (`BOT_DIR` is the folder you cloned into, `PUID` and `PGID` are the uid and gid from above), save and press Up.

It starts in dry run (`DRY_RUN=true`): it logs in but confirms nothing. `noip-bot-deps` installs the packages and then stops; that is normal.

## Updating the bot

New code will see the passwords, so review it first, on the PC:

    cd app
    git fetch
    git log --oneline HEAD..origin/main
    git diff HEAD origin/main
    git checkout origin/main
    cd ..
    git commit -am "Update noip-bot"
    git push

If `app/requirements.txt` changed, regenerate the lock before committing:

    uv pip compile app/requirements.txt --python-version 3.14 --universal --generate-hashes --no-header --no-emit-package gmail -o requirements.lock

Then on the NAS:

    cd /path/to/noip-bot
    git pull && git submodule update --init
    docker restart noip-bot

If `requirements.lock` or `compose.yaml` changed, paste the new compose file into OMV if needed and press Up instead of restarting.

## Licence

The files in this repository are under the [MIT License](LICENSE), except:

- `app/` (submodule): Apache License 2.0, by [Dwight Mulcahy](https://github.com/dwightmulcahy/noip-bot), derived from [loblab/noip-renew](https://github.com/loblab/noip-renew).
- `gmail-sender/` (submodule): BSD, by [Paul Chakravarti](https://github.com/paulc/gmail-sender).
