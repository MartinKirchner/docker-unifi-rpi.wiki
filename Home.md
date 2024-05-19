Welcome to the docker-unifi-rpi wiki!

Find yourself a computer! It can be a raspberry pi, a server, etc.

If you're running on a raspberry pi, I personally prefer ubuntu server: https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#1-overview

Now let's install docker.

## System Setup

```sh
sudo apt-get update
sudo apt-get install \
    ca-certificates \
    curl

sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## Container Setup

```sh
sudo mkdir /opt/unifi
```

There are 3 different ways to set up unifi with this image.

- [Local Network](#local-network) (docker host networking)
- [Container Networking](#container-networking) (docker bridge network; can also be used locally)
- [Container Networking w/ Caddy](#container-networking-w-caddy) (Great for using TLS for a cloud deploy.)

### Local Network

Create the following file in `/opt/unifi`.

- compose.yml:
```yaml
services:
  unifi:
    image: ryansch/unifi-rpi:latest
    container_name: unifi
    restart: unless-stopped
    environment:
      JAVA_OPTS: -Xmx1024M
    network_mode: host
    volumes:
      # Unifi v5.0.7 creates all of these directories (some remain empty)
      - config:/var/lib/unifi
      - log:/usr/lib/unifi/logs
      - log2:/var/log/unifi
      - run:/usr/lib/unifi/run
      - run2:/run/unifi
      - work:/usr/lib/unifi/work

volumes:
  config:
  log:
  log2:
  run:
  run2:
  work:
```
See: [Common Setup](#common-setup)

### Container Networking

Create the following file in `/opt/unifi`.

- compose.yml:
```yaml
services:
  unifi:
    image: ryansch/unifi-rpi:latest
    container_name: unifi
    restart: unless-stopped
    environment:
      JAVA_OPTS: -Xmx1024M
    ports:
      - "3478:3478/udp"
      - "8080:8080"
      - "8443:8443"
      - "8880:8880"
      - "8843"
      - "6789:6789"
      - "10001:10001"
    volumes:
      # Unifi v5.0.7 creates all of these directories (some remain empty)
      - config:/var/lib/unifi
      - log:/usr/lib/unifi/logs
      - log2:/var/log/unifi
      - run:/usr/lib/unifi/run
      - run2:/run/unifi
      - work:/usr/lib/unifi/work

volumes:
  config:
  log:
  log2:
  run:
  run2:
  work:
```
See: [Common Setup](#common-setup)

#### Remapping of port 8080

Unifi devices expect that they can reach the controller on port **8080**, so you cannot simply remap this port. If you remap this port nonetheless, you will see your devices in _Adopting_ state like this in the device overview:

[[https://raw.githubusercontent.com/MartinKirchner/docker-unifi-rpi/main/wiki-assets/images/Device-in-adopting-state.png]]

However, you can fix this if you connect to the devices using SSH:

1. Connect to the Unifi device with SSH. After a factory reset username and password are `ui/ui` or `ubnt/ubnt`. If they device is not in factory reset state you might find the credentials in the network controller `Settings | System | Advanced | Device Authentication`.
2. In the shell of your device execute the command `set-inform http://192.168.49.99:8081/inform` (replace the IP and port of your controller).
[[https://raw.githubusercontent.com/MartinKirchner/docker-unifi-rpi/a25801e2b8d6f81994ad05c656b4eb99e0546f5b/wiki-assets/images/ConfiguringController.png]]

Helpful resource that documents the debug shell's commands: https://lazyadmin.nl/home-network/unifi-ssh-commands/


### Container Networking w/ Caddy

Create the following files in `/opt/unifi`.

- compose.yml:
```yaml
services:
  unifi:
    image: ryansch/unifi-rpi:latest
    container_name: unifi
    restart: unless-stopped
    environment:
      JAVA_OPTS: -Xmx1024M
    ports:
      - "3478:3478/udp"
      - "8080:8080"
      - "8443"
      - "8880:8880"
      - "8843"
      - "6789:6789"
    volumes:
      # Unifi v5.0.7 creates all of these directories (some remain empty)
      - config:/var/lib/unifi
      - log:/usr/lib/unifi/logs
      - log2:/var/log/unifi
      - run:/usr/lib/unifi/run
      - run2:/run/unifi
      - work:/usr/lib/unifi/work

  caddy:
    image: caddy:2-alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "8443:8443"
      - "4443:4443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config

volumes:
  config:
  log:
  log2:
  run:
  run2:
  work:
  caddy_data:
  caddy_config:
```

- Caddyfile:
```
{
	log default {
		output stdout
		format json
	}
}

CHANGEME_HOSTNAME:8443 {
	redir https://CHANGEME_HOSTNAME{uri} permanent
}

CHANGEME_HOSTNAME {
	reverse_proxy https://unifi:8443 {
		transport http {
			tls_insecure_skip_verify
		}
	}
}

```
Change `CHANGEME_HOSTNAME` to your public hostname.

### Common Setup

Create:

- unifi.service:
```desktop
[Unit]
Description=Unifi Controller
After=docker.service
BindsTo=docker.service

[Service]
TimeoutStartSec=0
TimeoutStopSec=30
Restart=always
RestartSec=10

WorkingDirectory=/opt/unifi

ExecStartPre=-/usr/bin/docker compose kill
ExecStartPre=-/usr/bin/docker compose rm -f

ExecStart=/usr/bin/docker compose up --force-recreate

ExecStop=/usr/bin/docker compose stop

[Install]
WantedBy=multi-user.target
```



## Run it!

```sh
cd /opt/unifi
sudo systemctl enable --now /opt/unifi/unifi.service
docker compose logs -f
```

Press ctrl+c to exit the logging output.