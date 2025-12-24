```
sudo apt -y install podman uidmap slirp4netns passt fuse-overlayfs   apparmor apparmor-utils
loginctl enable-linger $USER
grep -E "^$USER:" /etc/subuid /etc/subgid
podman info --debug
podman run --rm docker.io/library/alpine:latest echo "ok"
useradd -m -d /home/<USER>/ -s /bin/bash -U -G sudo <USER>
mkdir -p /home/<USER>/app
mv app.tar.gz ./app
tar -xzvf ./app/app.tar.gz
podman build -t app:latest .
vi .config/containers/systemd/appsvc.container
```

```
// ~/.config/containers/systemd/appsvc.container
[Unit]
Description=App Prod
After=network.target

[Container]
Image=localhost/app:latest
ContainerName=appsvc
# PodmanArgs=--memory 128m --cpus 0.25

# sadece localhost
PublishPort=127.0.0.1:3000:3000

Environment=NODE_ENV=production
Environment=PORT=3000
Environment=DATABASE_URL="<SOME_SECRET_KEYS>"

# === SECURITY HARDENING ===
ReadOnly=true
NoNewPrivileges=true
DropCapability=all
UserNS=keep-id

# tmpfs
Tmpfs=/tmp:rw,nosuid,nodev,noexec,size=64m

# === RESOURCE LIMITS ===
PidsLimit=200
# MemoryMax=256M
# CPUShares=1024

[Service]
Restart=always
RestartSec=5
MemoryMax=256M
CPUWeight=1024

[Install]
WantedBy=default.target

```

```
systemctl --user daemon-reload
systemctl --user start --now appsvc
```

# debug
```
journalctl --user -xe
podman container list
netstat -tunlp
ss -tunlp
```
