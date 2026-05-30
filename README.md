# Dummy Systemd Service

https://github.com/PavanKharsane/Dummy-Systemd-Service.git

This project demonstrates how to run a custom Bash application as a Linux systemd service.

## Files

* `dummy.sh` - A shell script that runs continuously and writes a message to a log file every 10 seconds.
* `dummy.service` - A systemd service unit file that manages the script.

## Features

* Runs in the background
* Starts automatically on system boot
* Automatically restarts if it fails
* Logs activity continuously

## Installation

Copy the script:

```bash
sudo cp dummy.sh /usr/local/bin/
sudo chmod +x /usr/local/bin/dummy.sh
```

Copy the service:

```bash
sudo cp dummy.service /etc/systemd/system/
sudo systemctl daemon-reload
```

Enable and start:

```bash
sudo systemctl enable dummy
sudo systemctl start dummy
```

## Service Management

Start:

```bash
sudo systemctl start dummy
```

Stop:

```bash
sudo systemctl stop dummy
```

Restart:

```bash
sudo systemctl restart dummy
```

Check status:

```bash
sudo systemctl status dummy
```

## Logs

View systemd logs:

```bash
sudo journalctl -u dummy -f
```

View application logs:

```bash
tail -f /var/log/dummy-service.log
```
