This approach is suitable for controller deployments using layer 3 adoption.  It does not attempt to place the controller in the same broadcast domain as the host.

On your instance/vps/server:
```sh
# Become root
cd /opt
mkdir unifi
wget https://raw.githubusercontent.com/ryansch/docker-unifi-rpi/master/traefik.toml
wget https://raw.githubusercontent.com/ryansch/docker-unifi-rpi/master/traefik.yml

# Edit both traefik.toml and traefik.yml and replace all instances of `CHANGEME`

mv traefik.yml docker-compose.yml

# Optional systemd support
wget https://raw.githubusercontent.com/ryansch/docker-unifi-rpi/master/contrib/unifi.service

# Generate Password
docker run -it --rm httpd:alpine htpasswd -Bn unifi
# Replace password line in traefik.toml with output from previous command

# Create blank acme config
touch acme.json
chmod 600 acme.json

# Pick one of the two following startup sequences:

# docker-compose start
docker-compose up -d

# systemd start
systemctl enable /opt/unifi/unifi.service
systemctl start unifi
```