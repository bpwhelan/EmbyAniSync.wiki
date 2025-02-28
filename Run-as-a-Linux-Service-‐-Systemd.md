# Run as a service Systemd

Enter the following command into your terminal to create a new service file. 
replacing nano with your preferred text editor

```bash
sudo nano /etc/systemd/system/embyanisync.service
```

Paste the contents of the following into the new file
replacing the `/opt/EmbyAniSync/` and `#USER#` with the correct ones for your install

### Without Venv

```bash
[Unit]
Description=EmbyAniSync
After=multi-user.target
[Service]
Type=idle
Restart=on-failure
User=#USER#
ExecStart=/bin/bash -c 'cd /opt/EmbyAniSync/ && python3 EmbyAniSync.py'
[Install]
WantedBy=multi-user.target
```

### With Venv

```bash
[Unit]
Description=EmbyAniSync
After=multi-user.target
[Service]
Type=idle
Restart=on-failure
User=#USER#
WorkingDirectory=/opt/EmbyAniSync
ExecStart=/bin/bash -c 'source /opt/EmbyAniSync/venv/bin/activate && python3 EmbyAniSync.py'
Environment="PATH=/opt/EmbyAniSync/venv/bin:/usr/bin:/bin"
[Install]
WantedBy=multi-user.target
```

Then run the following commands to start the service and enable it at boot

#### Reload the daemon for the latest files
```bash
sudo systemctl daemon-reload
```

#### Start the Service
```bash
sudo systemctl start embyanisync
```

#### Check the service is running
```bash
sudo systemctl status embyanisync
```

#### Enable at boot
```bash
sudo systemctl enable embyanisync
```