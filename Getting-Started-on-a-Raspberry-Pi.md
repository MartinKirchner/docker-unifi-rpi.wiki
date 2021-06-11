If you're new to docker, here's a great way to get started.

### On mac (or any computer really):

- Download Ubuntu Server from https://ubuntu.com/download/raspberry-pi
- Insert rasp pi sd card into mac
- `brew install ssh-copy-id`
- `brew install --cask balenaetcher`
- Launch Balena Etcher and flash ubuntu server to your sd card
- Unplug and replug your sd card

#### Edit /Volumes/system-boot/network-config
```yaml
version: 2
ethernets:
  eth0:
    addresses:
      - 192.168.1.2/24
    gateway4: 192.168.1.1
    nameservers:
      addresses:
        - 192.168.1.1
```

#### Add the following to /Volumes/system-boot/user-data
```yaml
hostname: <your desired hostname>
packages:
- avahi-daemon
```

- Save changes and eject sd card; insert into pi and boot.
- `unifi=<hostname>.local`
- `ssh ubuntu@${unifi}`
- Follow prompts to set your password
- `ssh-copy-id -i ~/.ssh/<your ssh public key> ubuntu@${unifi}`
- `scp contrib/provision.sh ubuntu@${unifi}:`

### On rpi:

- `sudo ./provision.sh`
- `sudo reboot`
- Wait for pi to come back up.
- `cd /opt`
- `sudo git clone https://github.com/ryansch/docker-unifi-rpi unifi`
- `sudo systemctl enable /opt/unifi/contrib/unifi.service`
- `docker pull ryansch/unifi-rpi:latest` (For download and extract progress)
- `sudo systemctl start unifi`

### On mac:

- Visit `http://<hostname>.local:8080` with your browser

## Unifi Image Upgrade

- `docker pull ryansch/unifi-rpi:latest`
- `sudo systemctl restart unifi`

## OS Upgrade

- `docker run -it --rm -v unifi_config:/config -v $(pwd):/backup --name=copy -w /config alpine:latest tar -zcf /backup/unifi_config.tar.gz .`
- Copy the tarball from the pi to another system
- Run the flash and setup instructions above stopping before starting unifi.
- Copy the tarball from another system back to the pi
- `docker volume create --name unifi_config`
- `docker run -it --rm -v unifi_config:/config -v $(pwd):/backup --name=copy -w /config alpine:latest tar -zxf /backup/unifi_config.tar.gz .`
- Volume is now populated from backup.  Continue with starting unifi.
