- [About](#about)
- [How To](#how-to)
  - [Install](#install)
  - [Use](#use)
    - [Manual control](#manual-control)
    - [On system boot](#on-system-boot)
- [Service](#service)
  - [`telemonitor-start.sh`](#telemonitor-startsh)
  - [`telemonitor-bot.service`](#telemonitor-botservice)

# About
Sample configuration of `linux` `systemd service`.


# How To
## Install
1. Create shell script named `telemonitor-start.sh` with [this content](#telemonitor-startsh) anywhere
   - Replace `<FULL_PATH_TO_TELEMONITOR_DIR>` with **full** path to the root of cloned Telemonitor directory
2. Make `telemonitor-start.sh` script executable with:
    ```sh
    chmod +x telemonitor-start.sh
    ```
3. Create file named `telemonitor-bot.service` in `/lib/systemd/system/` [with this content](#telemonitor-botservice)
   - Replace `<FULL_PATH_TO_SHELL_SCRIPT>` with **full** path to the `telemonitor-start.sh` script
4. Run this command to reload services list
    ```sh
    $ systemctl daemon-reload
    ```

## Use
> All commands require `root` user access!

### Manual control
```sh
# Start the bot
$ systemctl start telemonitor-bot.service

# Stop the bot
$ systemctl stop telemonitor-bot.service
```

### On system boot
```sh
# Start bot on linux boot
$ systemctl enable telemonitor-bot.service

# Disable bot startup on boot
$ systemctl disable telemonitor-bot.service
```


# Service

## `telemonitor-start.sh`
This is bot startup script that will be used by [service](#service). Script can be located *anywhere*.

```sh
#!/bin/sh
cd /<FULL_PATH_TO_TELEMONITOR_DIR>/Telemonitor
poetry run telem
```

## `telemonitor-bot.service`
`systemd service` configuration file. Full path should look like this: `/lib/systemd/system/telemonitor-bot.service`

```service
[Unit]
	Description=Telemonitor Telegram bot
	After=network.target

[Service]
	Type=idle
	ExecStart=/<FULL_PATH_TO_SHELL_SCRIPT>/telemonitor-start.sh
	Environment=PYTHONUNBUFFERED=1

	Restart=always
    RestartSec=20s

[Install]
WantedBy=multi-user.target
```
