# IoT Pi Setup — Command Cheat Sheet

## Basic Info

```bash
# Get Pi's local IP address
hostname -I

# Get Pi's hostname (for pi-hostname.local access)
hostname
```

---

## Mosquitto Broker — Locating Config Files

```bash
# Find all mosquitto-related folders
find ~/IOTstack -type d -name "mosquitto"

# List contents of config folder
ls ~/IOTstack/volumes/mosquitto/config

# View the main config file
cat ~/IOTstack/volumes/mosquitto/config/mosquitto.conf
```

---

## Mosquitto — Setting Up Password File

```bash
# Create password file with a user (inside the container)
# -c flag CREATES/OVERWRITES the file — only use -c for the first user
docker exec -it mosquitto mosquitto_passwd -c /mosquitto/pwfile/pwfile iotdevice

# View the resulting hashed password file
cat ~/IOTstack/volumes/mosquitto/pwfile/pwfile

# If permission denied when reading/editing config files:
sudo chmod 644 ~/IOTstack/volumes/mosquitto/config/passwords.txt
sudo chown $USER:$USER ~/IOTstack/volumes/mosquitto/config/passwords.txt

# Edit the conf file to require auth (edit manually with nano):
nano ~/IOTstack/volumes/mosquitto/config/mosquitto.conf
# Ensure these lines exist:
#   allow_anonymous false
#   password_file /mosquitto/pwfile/pwfile

# Restart to apply changes
docker restart mosquitto
```

---

## Mosquitto — Testing Pub/Sub

**Terminal 1 (subscribe):**
```bash
docker exec -it mosquitto mosquitto_sub -h localhost -t test -u iotdevice -P YOUR_PASSWORD
```

**Terminal 2 (publish):**
```bash
docker exec -it mosquitto mosquitto_pub -h localhost -t test -m hello -u iotdevice -P YOUR_PASSWORD
```
If "hello" appears in Terminal 1, auth is working.

---

## Mosquitto — Fixing the "Unhealthy" Status

```bash
# View healthcheck failure history
docker inspect mosquitto --format='{{json .State.Health}}'

# Find the exact healthcheck command being run
docker inspect mosquitto --format='{{json .Config.Healthcheck.Test}}'

# Check the HEALTHCHECK_SCRIPT env variable
docker exec -it mosquitto sh -c 'echo $HEALTHCHECK_SCRIPT'

# Locate and view the actual healthcheck script
docker exec -it mosquitto find / -name "iotstack_healthcheck.sh" 2>/dev/null
docker exec -it mosquitto cat /usr/local/bin/iotstack_healthcheck.sh

# Run the healthcheck manually to see real error output
docker exec -it mosquitto /usr/local/bin/iotstack_healthcheck.sh
echo "Exit code: $?"

# Fix: add HEALTHCHECK_USER / HEALTHCHECK_PASSWORD to the mosquitto
# service's existing `environment:` block in docker-compose.yml, then:
docker compose up -d --force-recreate mosquitto
```

---

## Docker General

```bash
# Recreate a container after editing docker-compose.yml
docker compose up -d <service_name>

# View recent logs for a container
docker logs <container_name> --tail 50

# List all containers with name + status
docker ps --format "table {{.Names}}\t{{.Status}}"

# Live-updating container status view (Ctrl+C to exit)
watch docker ps
watch -n 2 'docker ps --format "table {{.Names}}\t{{.Status}}"'

# Run docker commands without sudo (one-time setup, requires logout/reboot)
sudo usermod -aG docker $USER
sudo reboot
```

---

## Skipping `sudo` Prompts (use with care — see security notes)

```bash
# Take ownership of a folder so no sudo needed for file edits
sudo chown -R $USER:$USER ~/IOTstack/volumes

# Passwordless sudo (still type sudo, but no password prompt)
sudo visudo
# Add this line at the bottom (replace 'pi' with your username):
#   pi ALL=(ALL) NOPASSWD: ALL

# Temporary root shell for a session (exit when done)
sudo -i
```

---

## InfluxDB (1.x)

```bash
# Check InfluxDB version
docker exec -it influxdb influx version

# Open the interactive InfluxDB shell
docker exec -it influxdb influx
```

**Inside the InfluxDB shell:**
```sql
CREATE DATABASE sensor_data
SHOW DATABASES
USE sensor_data
SHOW MEASUREMENTS
SELECT * FROM sensor_data ORDER BY time DESC LIMIT 10
SELECT * FROM sensor_data WHERE node_id='node1' LIMIT 10
SHOW TAG VALUES FROM sensor_data WITH KEY = "node_id"

-- Wipe a measurement (irreversible — resets schema too)
DROP MEASUREMENT sensor_data

exit
```

---

## Node-RED — Securing the Editor

```bash
# Generate a bcrypt password hash for admin login
docker exec -it nodered node-red admin hash-pw

# Locate settings.js
find ~/IOTstack/volumes/nodered -name "settings.js"

# Edit settings.js to add adminAuth block
nano ~/IOTstack/volumes/nodered/data/settings.js

# Restart to apply
docker restart nodered
```

---

## Nginx Proxy Manager (friendly URLs, no IP:port)

```bash
cd ~/IOTstack
nano docker-compose.yml
# Add the nginxproxymanager service block, then:
docker compose up -d nginxproxymanager
```
Admin UI: `http://pi-iot.local:81` (default login `admin@example.com` / `changeme`, forced change on first login)

---

## Portainer — Reset (if locked out)

```bash
docker stop portainer
docker inspect portainer --format='{{json .Mounts}}'   # find data path
docker run --rm -v <portainer_data_path>:/data portainer/helper-reset-password
docker start portainer

# OR full reset (fresh install, loses Portainer's own settings only):
docker rm portainer
sudo rm -rf <portainer_data_path>/*
docker compose up -d portainer
```

---

## Quick Reference — Where Things Live (IOTstack default layout)

| Service | Config path | Data path |
|---|---|---|
| Mosquitto | `~/IOTstack/volumes/mosquitto/config/` | `~/IOTstack/volumes/mosquitto/data/` |
| Mosquitto passwords | `~/IOTstack/volumes/mosquitto/pwfile/pwfile` | — |
| Node-RED | `~/IOTstack/volumes/nodered/data/settings.js` | `~/IOTstack/volumes/nodered/data/` |
| InfluxDB | via `influx` shell | `~/IOTstack/volumes/influxdb/` |
| Compose file | `~/IOTstack/docker-compose.yml` | — |
