If you're new to docker, here's a great way to get started.

### On mac (or any computer really):

- Insert rasp pi sd card into mac
- `brew install pv ssh-copy-id`
- `curl -O https://raw.githubusercontent.com/hypriot/flash/2.1.1/flash`
- `chmod +x flash`
- `sudo mv flash /usr/local/bin/flash`
- `flash https://github.com/hypriot/image-builder-rpi/releases/download/v1.8.0/hypriotos-rpi-v1.8.0.img.zip` (or latest release)
- When complete, install sd card into rpi and power on
- `ssh-copy-id -i .ssh/id_rsa.pub pirate@black-pearl.local` (default password is hypriot)
- Disable password logins: `PasswordAuthentication no` in /etc/ssh/sshd_config

Note: You may have to enable password logins on your mac os client temporarily to complete these steps.
- `systemctl restart ssh.service`

### On rpi:

- `cd /opt`
- `sudo git clone https://github.com/ryansch/docker-unifi-rpi unifi`
- `sudo systemctl enable /opt/unifi/unifi.service
- `docker pull ryansch/unifi-rpi:latest` (For download and extract progress)
- `sudo systemctl start unifi`

### On mac:

- Visit 'http://black-pearl.local:8080' with your browser

## Unifi Image Upgrade

- `docker pull ryansch/unifi-rpi:latest`
- `sudo systemctl restart unifi.service`

## Hypriot Upgrade

- `docker run -it --rm -v unifi_config:/config -v $(pwd):/backup --name=copy -w /config resin/rpi-raspbian:latest tar -zcf /backup/unifi_config.tar.gz .`
- Copy the tarball from the pi to another system
- Run the flash and setup instructions above stopping before starting unifi.
- Copy the tarball from another system back to the pi
- `docker volume create --name unifi_config`
- `docker run -it --rm -v unifi_config:/config -v $(pwd):/backup --name=copy -w /config resin/rpi-raspbian:latest tar -zxf /backup/unifi_config.tar.gz .`
- Volume is now populated from backup.  Continue with starting unifi.
