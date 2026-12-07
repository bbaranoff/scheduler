# ordonnancement

Starting, stopping and sequencing the modules of the bench.

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

## State

**First step of the split: the files, as they are.** Copied unchanged from osmo-operator at commit `ac030f6`
(2026-12-04), at the same paths. Nothing is rewired yet: the scripts still expect the osmo-operator tree
(`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`), there is no `debian/` and no package. osmo-operator itself
is untouched and remains the reference until the module is packaged and in `osmo-operator-full`.

To do: paths and dependencies on the other modules, `debian/` (arch all, `/opt/GSM/ordonnancement`), `make deb`, the PPA.

## Files (62)

| file | from osmo-operator |
|---|---|
| `data/desktop/osmo-launch.desktop` | same path |
| `data/osmo-launch.svg` | same path |
| `doc/README-usage.md` | same path |
| `environment/README.md` | same path |
| `environment/load.env` | same path |
| `environment/modes.env` | same path |
| `environment/paths.env` | same path |
| `launch.sh` | same path |
| `launch/osmo-launch.sh` | same path |
| `launch/start-oqc.sh` | same path |
| `operateur/environnement/README.md` | same path |
| `operateur/environnement/bench.env` | same path |
| `operateur/run.sh` | same path |
| `operateur/run_modules/00-prereqs.sh` | same path |
| `operateur/run_modules/02-outils.sh` | same path |
| `operateur/run_modules/03-rundir.sh` | same path |
| `operateur/run_modules/04-restes.sh` | same path |
| `operateur/run_modules/05-config.sh` | same path |
| `operateur/run_modules/08-gabarits.sh` | same path |
| `operateur/run_modules/09-logs.sh` | same path |
| `operateur/run_modules/09-teardown.sh` | same path |
| `operateur/run_modules/35-tmux.sh` | same path |
| `operateur/run_modules/80-panes.sh` | same path |
| `operateur/run_modules/95-summary.sh` | same path |
| `operateur/run_modules/99-attach.sh` | same path |
| `operateur/run_modules/_lib/core.sh` | same path |
| `operateur/run_modules/_lib/i18n.sh` | same path |
| `operateur/run_modules/_lib/mod.sh` | same path |
| `operateur/run_modules/_lib/modem.sh` | same path |
| `operateur/run_modules/_lib/radio.sh` | same path |
| `operateur/run_modules/_lib/temps_reel.sh` | same path |
| `operateur/tmux_modules/README.md` | same path |
| `operateur/tmux_modules/_commun.sh` | same path |
| `operateur/tmux_modules/bench.sh` | same path |
| `operateur/tools/rapport-run.sh` | same path |
| `scripts/osmo-banc-aliases.sh` | same path |
| `scripts/osmo-start.sh` | same path |
| `scripts/run.sh` | same path |
| `scripts/start-phase.sh` | same path |
| `services/80-osmo-operator.preset` | same path |
| `services/README.md` | same path |
| `services/osmo-banc-bouton.service` | same path |
| `services/osmo-banc.service` | same path |
| `start-native.sh` | same path |
| `start.sh` | same path |
| `start_core.sh` | same path |
| `startup_scripts/01-defauts-options.sh` | same path |
| `startup_scripts/03-affichage.sh` | same path |
| `startup_scripts/04-environnement.sh` | same path |
| `startup_scripts/05-run-sh.sh` | same path |
| `startup_scripts/06-banc-dsp-menu.sh` | same path |
| `startup_scripts/14-demarrage.sh` | same path |
| `startup_scripts/15-fin.sh` | same path |
| `tools/osmo-banc-bouton.py` | same path |
| `tools/osmo-banc-cmd.sh` | same path |
| `tools/vty-connect.exp` | same path |
| `tools/vty-menu.sh` | same path |
| `wiki/Lancer-a-la-main.md` | same path |
| `wiki/Start-native.md` | same path |
| `wiki/demarrer-par-phases.ipynb` | same path |
| `wiki/lancer-les-modes.ipynb` | same path |
| `wiki/lancer-pas-a-pas.ipynb` | same path |

## Licence

GNU GPL version 3 or later, as osmo-operator (`LICENSE`).
