![SSL Console Control. Python client for SSL mixing consoles.](https://raw.githubusercontent.com/koltyj/SSL/main/docs/screenshots/console-control.jpg)

<a name="ssl-console-control"></a><a name="what-is-this"></a><a name="features"></a>

**SSL Console Control** lets you inspect channels, trace inserts and compare session templates from a terminal. It talks directly to the console over Ethernet.

[Interactive demo](https://koltyj.github.io/SSL/#session) · [Quick start](#quick-start) · [Console support](#supported-consoles) · [Commands](#cli-commands)

## A Matrix session

![Eight channel strips in the Textual dashboard. Channel 6 is VOX, with the VOX insert chain, HUI and Delta automation.](https://raw.githubusercontent.com/koltyj/SSL/main/docs/screenshots/matrix-session.png)

*The terminal dashboard with sample data. The first eight channels of a Matrix session are visible.*

Channel 6 shows the `VOX` insert chain. Run `ssl-console matrix` to see which devices it uses. In this session, they're devices 7 and 8.

```text
  Ch  6: 7, 8 (chain: VOX)
```

## Quick start

Requires Python 3.9 or later. **Matrix** has been tested on firmware `V3.0/5`. Check [model support](#supported-consoles) before connecting another desk.

In a fresh virtual environment, install the [PyPI package](https://pypi.org/project/ssl-console-client/) and check the available options. These steps work without a console.

```sh
python -m pip install ssl-console-client
ssl-console --help
```

<details>
<summary>Set up a virtual environment or install from source</summary>

On macOS or Linux, run `python3 -m venv .venv` and then `source .venv/bin/activate`. In Windows PowerShell, run `py -m venv .venv` and then `.\.venv\Scripts\Activate.ps1`.

For the source version, run these commands in the environment instead of installing from PyPI.

```sh
git clone https://github.com/koltyj/SSL.git
cd SSL
python -m pip install .
```

</details>

### Connect to a Matrix

Use a trusted studio LAN. Console commands can change hardware settings. The control protocol has no application-level authentication. Keep it off the public internet and read the [network guidance](SECURITY.md).

The client defaults to `192.168.1.2` on UDP port `50081`. Replace the address with your console's IP. Use `--port` if needed.

```sh
ssl-console --ip 192.168.1.2 channels
```

To keep the dashboard open, run `ssl-console --ip 192.168.1.2 tui`. For an interactive prompt, run `ssl-console`, then enter `connect` and `help`.

## Supported consoles

| Console | Channel profile | Implementation | Hardware testing |
| --- | ---: | --- | --- |
| Matrix | 32 | Insert matrix, XPatch, four DAW layers, Delta | Tested on V3.0/5 |
| Duality | 96 | Channel names, projects, Total Recall | Untested |
| AWS 900 | 48 | Channel names, projects, Total Recall | Untested |
| AWS 924 / 948 | 48 | Channel names, projects, Total Recall | Untested |
| Sigma | 16 | Channel controls and monitoring | Experimental, untested |

The channel counts describe the software profiles. Matrix, Duality and AWS use the same client, which selects a profile when the console identifies itself.

### Sigma support (experimental)

Sigma uses a separate protocol. Its commands and dashboard have **not been verified on hardware**. The default address is `192.168.1.201`. The default port `50081` is inferred.

```sh
ssl-console --console sigma sigma_channels
ssl-console --console sigma tui
```

The Sigma dashboard shows channel state, monitor and headphone sources, insert and level settings, and notes on experimental support. See [Support](SUPPORT.md) to report your model, firmware and observations. Remove private session and network details first.

## Terminal UI

| Key | Matrix family | Sigma |
| --- | --- | --- |
| `1` | Channels | Channels |
| `2` | Routing | Monitor |
| `3` | Templates | Console |
| `4` | Settings | Notes |
| `/` | Command palette | Command palette |
| `q` | Quit | Quit |

## Session templates

Save a Matrix setup with `template save` at the connected prompt. Use `template list` to get its generated filename. Templates live in `~/.ssl-matrix/templates/`.

To compare a saved file with the current desk **without applying changes**, substitute the filename in this example and keep the final `none`.

```sh
ssl-console template load mix-03.json none
```

In the example, channel 6 was saved as `LEAD` and is now `VOX`. The output shows the saved name first. For a restore, choose the categories deliberately. The confirmation prompt defaults to the proposed selection. XPatch data is stored for reference only.

## CLI commands

Use these at the connected prompt or after `ssl-console`. Enter `help` to list commands and `help rename` for a command's arguments. Availability depends on the console profile.

### Connection

| Command | Purpose |
| --- | --- |
| `connect`, `disconnect` | Start or end a session at the prompt |
| `status`, `health` | Inspect the console and connection |

### Channels & profiles

| Command | Purpose |
| --- | --- |
| `channels`, `rename <channel> <name>` | List names or set one, up to six characters |
| `profiles`, `layers` | Inspect DAW profiles and layer assignments |
| `setprofile <layer> <name>` | Assign a profile |
| `transportlock <0-4>` | Choose the transport layer, or 0 to release it |

### Routing & inserts

| Command | Purpose |
| --- | --- |
| `matrix`, `devices`, `chains`, `matrix_presets` | Inspect insert assignments and presets |
| `assign <channel> <device> <slot>` | Assign an insert device |
| `stereo <channel1> <channel2> [off]` | Link or unlink an insert pair |

### XPatch

Inspect `xpatch_setup`, `xpatch_routes` and `xpatch_presets`. The client exposes `xpatch_route <dest> <src>`. Verify any changes at the desk. XPatch writes can fail silently.

### Projects & Total Recall

Use `projects` and `tr_snapshots` to inspect saved material. `new_project <name>`, `select_title <project> <title>`, `tr_take` and `tr_select <index>` create or change console state.

### Softkeys

Inspect keymaps with `softkey_keymap`. See `help softkey_edit`, `help softkey_midi` and `help softkey_usb` before editing a map.

### Automation & control

Use `automode`, `motors` and `mdac` without arguments to read their settings. The setters accept `automode legacy` or `automode delta`, and `on` or `off` for motors and MDAC. Changing automation mode requires a restart. The `restart` command restarts console firmware.

`split <left_protocol> <right_protocol>` records an intended split in software. Assign fader groups on the desk.

## Architecture

The [command interface](ssl-matrix-client/cli.py) and [Textual dashboard](ssl-matrix-client/tui.py) share Python clients. The [Matrix client](ssl-matrix-client/client.py) handles Matrix, Duality and AWS. The [Sigma client](ssl-matrix-client/sigma_client.py) uses its own state and message formats. See [templates.py](ssl-matrix-client/templates.py) for the comparison and restore logic.

## Development

Use a virtual environment in a source checkout.

```sh
python -m pip install ".[dev]"
python -m pytest tests/ -v
python -m ruff check ssl-matrix-client tests
python -m build
```

See [Contributing](CONTRIBUTING.md) for the full development workflow.

## Community

[Support](SUPPORT.md) · [Private security reports](SECURITY.md) · [Changelog](CHANGELOG.md) · [Code of conduct](CODE_OF_CONDUCT.md)

## License

[MIT](LICENSE) · Kolton Jacobs

Independent, reverse-engineered software. Solid State Logic does not sponsor or endorse this project. [Matrix² photography by Solid State Logic](https://solidstatelogic.com/products/matrix).
