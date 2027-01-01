# No-IP bot for OpenMediaVault

Runs [dwightmulcahy/noip-bot](https://github.com/dwightmulcahy/noip-bot) in the unmodified official image `selenium/standalone-chromium`, pinned by digest (amd64 and arm64). Nothing is built: code and packages are mounted read-only.

| Path | Content |
|---|---|
| `app/` | The bot, [dwightmulcahy/noip-bot](https://github.com/dwightmulcahy/noip-bot), as a Git submodule fixed at a reviewed commit |
| `gmail-sender/` | The mail package the bot needs, [paulc/gmail-sender](https://github.com/paulc/gmail-sender) (`gmail` 0.6.3), as a Git submodule because PyPI has no ready-made build |
| `requirements.lock` | All other Python packages, locked by version and checksum |
| `compose.yaml`, `env.example` | To paste into OMV; the template holds no credentials |
| `deps/`, `data/` | Created on the NAS and ignored by Git |

The bot hides from No-IP that it is automated; No-IP could suspend the account. `data/` holds screenshots of No-IP pages; keep it private.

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
