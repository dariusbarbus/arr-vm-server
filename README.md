# From Old Laptop to Home Server: Jellyfin, the arr Stack and KVM on Debian

## Overview

This guide turns an old laptop running Debian into a home server. 

First, a home media server built on the *arr stack, and second, a virtual machine workstation. 

The media side runs in Docker Compose: you request a movie or show, and it is found, downloaded through a VPN, renamed, given subtitles and streamed to any device in your house. 

The VM side runs KVM/QEMU directly on the host, managed from a browser with Cockpit, so you can spin up Linux or Windows VMs without touching the media stack.

Every step below was done on a real server, including the mistakes, so the Troubleshooting section lists the problems you are most likely to hit.

### Hardware

My current server.

```text
        _,met$$$$$gg.          db@db
     ,g$$$$$$$$$$$$$$$P.       -----
   ,g$$P""       """Y$$.".     OS: Debian GNU/Linux 13 (trixie) x86_64
  ,$$P'              `$$$.     Host: Latitude 5401
',$$P       ,ggs.     `$$b:    Kernel: Linux 6.12.122+deb13-amd64
`d$$'     ,$P"'   .    $$$     Uptime: 5 hours, 9 mins
 $$P      d$'     ,    $$P     Packages: 860 (dpkg)
 $$:      $$.   -    ,d$$'     Shell: bash 5.2.37
 $$;      Y$b._   _,d$P'       Display (BOE07BB): 1920x1080 @ 60 Hz in 14" [Built-in]
 Y$$.    `.`"Y$$$$P"'          Cursor: Adwaita
 `$$b      "-.__               Terminal: /dev/pts/0
  `Y$$b                        CPU: Intel(R) Core(TM) i7-9850H (12) @ 4.60 GHz
   `Y$$.                       GPU: Intel UHD Graphics 630 @ 1.15 GHz [Integrated]
     `$$b.                     Memory: 2.56 GiB / 15.41 GiB (17%)
       `Y$$b.                  Swap: 2.25 MiB / 15.79 GiB (0%)
         `"Y$b._               Disk (/): 51.03 GiB / 451.91 GiB (11%) - ext4
             `""""             Local IP (wlo1): 192.168.0.161/24
                               Battery (DELL 1VY7F8B): 100% [AC Connected]
                               Locale: en_CA.UTF-8
```
As you can see, it isn't exactly powerful, but it's more than enough for this home server, with room to spare.

### What each app does on every stack

**Media stack (Docker)**

| App | Job | Network | Port |
| --- | --- | --- | --- |
| Gluetun | VPN container (Mullvad WireGuard) with a built-in kill switch | arr\_network | 8080 (for qBittorrent) |
| qBittorrent | Torrent client; all its traffic goes through Gluetun | Gluetun’s network | 8080 |
| Prowlarr | Manages indexers (where releases are searched) and pushes them to Radarr and Sonarr | arr\_network | 9696 |
| FlareSolverr | Gets Prowlarr past Cloudflare challenges on some indexers | arr\_network | 8191 (internal only) |
| Radarr | Movies: searches, sends to qBittorrent, imports, renames | arr\_network | 7878 |
| Sonarr | TV shows: same as Radarr | arr\_network | 8989 |
| Bazarr | Downloads subtitles for everything in the library | arr\_network | 6767 |
| Jellyfin | Media server; streams to TVs, browsers and apps | arr\_network | 8096, 7359/udp |
| Seerr | Request and discovery interface (successor to Overseerr and Jellyseerr) | arr\_network | 5055 |
| Homepage | Dashboard with links and live stats for every app | arr\_network | 3000 |

### How a request flows

1. You request a movie in **Seerr**.
2. **Seerr** hands it to **Radarr** (or **Sonarr** for TV).
3. **Radarr** searches the indexers that **Prowlarr** gave it. **Prowlarr** uses **FlareSolverr** for indexers behind Cloudflare.
4. **Radarr** sends the chosen release to **qBittorrent**, which downloads it through **Gluetun** and Mullvad. Your home IP never touches the torrent.
5. When the download finishes, **Radarr** hardlinks it into the media folder with a clean name. The torrent keeps seeding from the downloads folder without using extra disk space.
6. **Bazarr** fetches subtitles, and **Jellyfin** adds the movie to its library.
7. You watch it on your TV in the Jellyfin app. **Homepage** shows the status of everything in one place.

Only qBittorrent goes through the VPN. The other apps run on a normal Docker bridge network, which keeps them simple and fast.

Prowlarr’s searches to indexer sites therefore come from your home IP.

**VM workstation (on the Debian host)**

| Component | Job | Network | Port |
| --- | --- | --- | --- |
| KVM/QEMU | Runs the virtual machines using the CPU's hardware virtualization | — | — |
| libvirt | Manages VMs, virtual disks, ISO storage and the VMs' NAT network | VMs on 192.168.122.0/24 | — |
| Cockpit | Web interface for creating VMs and using their screens from a browser | Host | 9090 (HTTPS) |

### How the two halves share the machine

The media stack and the VMs run side by side on the same CPU, RAM and disk. The containers use only a few GB of RAM, so a 16 GB server can give one test VM up to 8 GB while Jellyfin keeps streaming. 

VMs sit on libvirt's own private network, separate from both your LAN and the Docker network, so an experiment inside a VM can't disturb the media stack. 

Step 8 explains how to size VMs so they leave enough for the stack.

## Installing Debian

Download the official ISO from www.debian.org and write it to a USB stick with https://etcher.io or https://unetbootin.github.io. I won't go into the details here.

Go through the Debian installer as usual, with these choices:

- **Root password:** leave it empty. Debian then gives your own user `sudo`, which every command in this guide uses. If you do set a root password, your user gets no `sudo`; fix that with `su -`, then `usermod -aG sudo youruser`, then log out and back in.
- **Software selection:** **do not install** a graphical desktop. Select only **SSH server** and **standard system utilities**.

After installing Debian, update the system:

```bash
sudo apt update && sudo apt upgrade -y
```

### Get your IP and reserve it

To get your IP:

```bash
ip -4 -brief addr show
```

Look for your network interface. Wired ones are usually named `enp...` or `eth0`, Wi-Fi ones `wlo1` or `wlp...` (the example server uses `wlo1`). Save the address that looks like `192.168.x.xxx`, without the `/24`. This is your **LAN IP**, written `SERVER_IP` in the rest of this guide.

A wired Ethernet connection is more reliable than Wi-Fi for a server, so use one if you can.

Now reserve this IP on your router with a [DHCP](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol) reservation (sometimes called a static lease), so it never changes.

Your router's admin page is usually `192.168.1.1` or `192.168.0.1`. The login and the menus depend on your router, so search for your model's instructions.

Once your server has a reserved IP, you can move on.

### Keep the laptop awake

A laptop suspends when you close its lid, which takes the whole server offline. Tell systemd to ignore the lid, and turn off sleep entirely:

```bash
sudo mkdir -p /etc/systemd/logind.conf.d
printf '[Login]\nHandleLidSwitch=ignore\nHandleLidSwitchExternalPower=ignore\nHandleLidSwitchDocked=ignore\n' | sudo tee /etc/systemd/logind.conf.d/lid.conf
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
sudo systemctl restart systemd-logind
```

`systemctl status sleep.target` should now say `masked`. Close the lid and check that the server still answers (for example with `ping SERVER_IP` from another computer).

### Enable SSH (optional, but recommended)

It isn't easy to copy error messages from the server's screen to another computer to look them up, so set up SSH. You can then work on the server from any other computer, which makes the rest of this guide much easier.

You installed it with Debian. To check, run `systemctl status ssh`.

It should say `active (running)`. If it isn't installed, run `sudo apt install -y openssh-server`.

You will connect from your own computer, so you can unplug the server's screen and keyboard. 

#### Connect from macOS

1. Open **Terminal** (press ⌘ Space, type "Terminal", press Return). SSH is already installed.
2. Connect:
   ```bash
   ssh yourusername@SERVER_IP
   ```
3. The first time, you're asked whether to trust the server. Type `yes`, then enter your password.

#### Connect from Windows 10 and 11

1. Open **PowerShell** or **Windows Terminal**. The OpenSSH client is built in.
   If `ssh` isn't recognised, open **Settings → System → Optional features → Add a feature**, search for **OpenSSH Client**, and install it.
2. Connect:
   ```powershell
   ssh yourusername@SERVER_IP
   ```
3. The first time, you're asked whether to trust the server. Type `yes`, then enter your password.

#### Log in with an SSH key

A key is safer than a password and saves typing it. Do these steps on **your own computer**, not the server.

**macOS**

1. Create a key. Press Return to accept the defaults, and set a passphrase if you want one:
   ```bash
   ssh-keygen -t ed25519
   ```
2. Copy it to the server:
   ```bash
   ssh-copy-id yourusername@SERVER_IP
   ```

**Windows (PowerShell)**

1. Create a key. Press Enter to accept the defaults, and set a passphrase if you want one:
   ```powershell
   ssh-keygen -t ed25519
   ```
2. Copy it to the server. Windows has no `ssh-copy-id`, so use this instead:
   ```powershell
   type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh yourusername@SERVER_IP "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
   ```

**Then, on either system**, log in again. It should no longer ask for the server password (only the key's passphrase, if you set one):

```bash
ssh yourusername@SERVER_IP
```

**Never forward the SSH port (22) on your router to the internet**. Use SSH only on your home network.


## Prerequisites and preparation

You need a Linux server with Docker and the Docker Compose plugin, a Mullvad or any other VPN, and SSH access from your main computer. My server is an old laptop. An Intel CPU with integrated graphics is ideal, because Jellyfin can use Quick Sync for hardware transcoding.

### Docker install
This is the official process of installing Docker on Linux.

#### Install prerequisites and the Docker GPG key
```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

#### Add the Docker repository
```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

#### Install Docker Engine and the Compose plugin
```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

#### Verify the install
```bash
sudo docker run hello-world
docker compose version
```

If everything works, you should see:

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

#### Run Docker without sudo

Every `docker` command after this point runs without `sudo`. Add your user to the `docker` group:

```bash
sudo usermod -aG docker $USER
```

Log out and back in (or close and reopen your SSH session), then check that `docker ps` works without `sudo`. Membership in the `docker` group is equivalent to root access, so only add users you trust.

### Folder layout

Everything lives in two places: app configs under `/opt/docker`, and all media and downloads under one folder, `/srv`. VM ISOs and disks live under `/var/lib/libvirt` instead (Step 8).

Keeping downloads and media on the same filesystem is what makes hardlinks work: Radarr and Sonarr can “move” a finished file instantly, and the torrent keeps seeding without a second copy taking up space.

```
/opt/docker/
├── compose/arr-stack/      compose.yaml and .env
├── config/<app>/           one config folder per app
└── cache/jellyfin/         Jellyfin transcode and image cache

/srv/                       mounted as /data inside the containers
├── downloads/
│   ├── torrents/           qBittorrent saves here
│   └── manual/             files you copy in yourself, for manual import
└── media/
    ├── movies/
    ├── tv/
    └── music/
```

First check your user's UID and GID:

```bash
id
```

On a fresh Debian install the first user is `uid=1000` and `gid=1000`, which is what this guide uses. If yours differ, use your numbers in the `chown` below and in every `PUID`/`PGID` in `compose.yaml`.

Create the folders and give your user ownership:

```bash
sudo mkdir -p /opt/docker/compose/arr-stack /opt/docker/config /opt/docker/cache/jellyfin
sudo mkdir -p /srv/downloads/torrents /srv/downloads/manual
sudo mkdir -p /srv/media/movies /srv/media/tv /srv/media/music
sudo chown -R 1000:1000 /srv /opt/docker/compose /opt/docker/cache
sudo chmod -R u+rwX,g+rwX /srv
```

qBittorrent, Radarr, Sonarr and Bazarr all mount `/srv` as `/data`, so a file has the same path in each of them (`/srv/downloads/torrents` on the server is `/data/downloads/torrents` in every container). 

Do not give each app its own separate downloads and media mounts because Docker sees them as different filesystems and then hardlinks fail and every import becomes a full copy.

### Docker network

All apps share one user-defined network so they can reach each other by container name (`radarr`, `sonarr`, `jellyfin` and so on). Create it once:

```bash
docker network create arr_network
docker network inspect arr_network --format '{{(index .IPAM.Config 0).Subnet}}'
```

Note the subnet it prints (for example `172.18.0.0/16`). It goes into `.env` as `DOCKER_SUBNET`, because Gluetun needs it. Check that it doesn't overlap your home network.

### The .env file

Secrets and machine-specific values go in `/opt/docker/compose/arr-stack/.env`, next to `compose.yaml`. Compose reads it automatically.

```bash
# /opt/docker/compose/arr-stack/.env
SERVER_IP=192.168.0.100            # your server's LAN IP
VPN_SERVICE_PROVIDER=mullvad
VPN_TYPE=wireguard
WIREGUARD_PRIVATE_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx=
WIREGUARD_ADDRESSES=10.xx.xx.xx/32
SERVER_COUNTRIES=Canada
SERVER_CITIES=Toronto
DOCKER_SUBNET=172.18.0.0/16        # from "docker network inspect" above
LAN_SUBNET=192.168.0.0/24          # your home network
```

Protect the file, since it holds your VPN key:

```bash
chmod 600 /opt/docker/compose/arr-stack/.env
```

On this part I use Mullvad VPN, but the steps should work on any VPN.

Get the WireGuard values from Mullvad:

- Log in to your account on the Mullvad website.
- Open the WireGuard configuration generator.
- Generate a key, and download one config file.
- Copy `PrivateKey` into `WIREGUARD_PRIVATE_KEY` and the IPv4 `Address` into `WIREGUARD_ADDRESSES`.
- Pick the country and city closest to you.

`LAN_SUBNET` is your home network: if your server's IP is `192.168.0.x`, it is `192.168.0.0/24`; if it is `192.168.1.x`, it is `192.168.1.0/24`.


Never post this file or commit it anywhere public. Your WireGuard private key is **private**.

### Make the stack survive reboots

Every app in this guide publishes its ports on the server’s LAN IP (`${SERVER_IP}:port`). 

At boot, Docker can start before the network has assigned that IP. Those containers then fail with *cannot assign requested address*, Docker does not retry them, and after a reboot only FlareSolverr (the one container with no published port) is running.

Allow Linux to bind to an IP that isn’t assigned yet, before you start the stack.

```bash
echo "net.ipv4.ip_nonlocal_bind = 1" | sudo tee /etc/sysctl.d/99-nonlocal-bind.conf
sudo sysctl --system
```

The last line of the output should read `net.ipv4.ip_nonlocal_bind = 1`. 

Also confirm Docker itself starts at boot with `systemctl is-enabled docker`. It should say `enabled`; if not, run `sudo systemctl enable --now docker`.

You'll test this once the stack is running (see “Test a reboot” under Managing the stack).

## Step 1: Gluetun and qBittorrent behind Mullvad

qBittorrent runs inside Gluetun’s network, so it has no internet access except through the Mullvad WireGuard tunnel. If the tunnel drops, Gluetun’s firewall blocks everything and nothing leaks.

### Gluetun

Create `compose.yaml` in `/opt/docker/compose/arr-stack`, next to `.env`. Every service in this guide goes under one `services:` key, and the file ends with the shared network, so start it like this:

```yaml
services:
  # each service from the steps below goes here, indented by two spaces

networks:
  arr_network:
    external: true
```

Paste each service from the steps below under `services:`, above `networks:`. The full file is in the Complete compose.yaml section. Docker creates each app's config folder under `/opt/docker/config` the first time it starts.

Add Gluetun:

```yaml
  gluetun:
    image: qmcgaw/gluetun:latest
    container_name: gluetun
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    environment:
      VPN_SERVICE_PROVIDER: ${VPN_SERVICE_PROVIDER}
      VPN_TYPE: ${VPN_TYPE}
      WIREGUARD_PRIVATE_KEY: ${WIREGUARD_PRIVATE_KEY}
      WIREGUARD_ADDRESSES: ${WIREGUARD_ADDRESSES}
      SERVER_COUNTRIES: ${SERVER_COUNTRIES}
      SERVER_CITIES: ${SERVER_CITIES}
      TZ: America/Toronto
      FIREWALL_INPUT_PORTS: "8080"
      FIREWALL_OUTBOUND_SUBNETS: ${DOCKER_SUBNET},${LAN_SUBNET}
    volumes:
      - /opt/docker/config/gluetun:/gluetun
    networks:
      - arr_network
    ports:
      - "${SERVER_IP}:8080:8080"
    restart: unless-stopped
```
**Explanation:**
- `cap_add: NET_ADMIN` and `/dev/net/tun` let Gluetun create the VPN interface.
- `FIREWALL_INPUT_PORTS: "8080"` opens Gluetun’s firewall for qBittorrent’s web UI, so Radarr, Sonarr and your browser can reach it.
- `FIREWALL_OUTBOUND_SUBNETS` lists networks allowed outside the tunnel: your Docker network and your home LAN, both from `.env`. Everything else must go through Mullvad.
- Ports for qBittorrent are published on **Gluetun**, never on qBittorrent itself, because qBittorrent has no network of its own.
- Set `TZ` to your own time zone.

**Do not** run Gluetun with `network_mode: host`. Its kill-switch firewall would then apply to the whole server: your SSH session and every other device on your LAN would lose access to it, and everything on the server would be forced through the VPN.

### qBittorrent

```yaml
  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    network_mode: "service:gluetun"
    environment:
      PUID: 1000
      PGID: 1000
      TZ: America/Toronto
      WEBUI_PORT: 8080
    volumes:
      - /opt/docker/config/qbittorrent:/config
      - /srv:/data
    restart: unless-stopped
    depends_on:
      gluetun:
        condition: service_healthy
```

`network_mode: "service:gluetun"` is the key line here, qBittorrent shares Gluetun’s network stack, so its only route out is the tunnel. `depends_on` with `service_healthy` waits for the VPN before starting qBittorrent.

Start both:

```bash
cd /opt/docker/compose/arr-stack
docker compose up -d
docker logs gluetun --tail 30
```

The Gluetun log should end with a `Public IP address is ...` line showing a Mullvad location and not your own.

### First qBittorrent login and settings

1. Get the temporary password: `docker logs qbittorrent 2>&1 | grep -i password`.
2. Open `http://SERVER_IP:8080` and log in with username `admin` and the temp password.
3. **Options → WebUI → Authentication:** set your own username and password, then **Save**. Until you do, a new temporary password is generated on every restart.
4. **Options → Downloads:** set **Default Torrent Management Mode** to **Automatic**, and **Default Save Path** to `/data/downloads/torrents`. Automatic mode is what puts each category (`radarr`, `tv-sonarr`) in its own subfolder.
5. **Options → Advanced → Network interface:** `tun0`. This binds qBittorrent to the VPN interface as an extra kill switch on top of Gluetun’s firewall.
6. **Options → BitTorrent:** make sure seeding limits don’t remove torrents immediately, so they keep seeding after import.

qBittorrent bans an IP after 5 failed logins. If that happens, `docker restart qbittorrent` clears the ban.

### Verify the VPN

Run these whenever you want to confirm the setup is safe:

```bash
# 1. Gluetun should report (healthy)
docker ps --filter name=gluetun

# 2. qBittorrent's public IP should be a Mullvad exit
docker exec qbittorrent wget -qO- https://am.i.mullvad.net/json
```

The second command must show `"mullvad_exit_ip":true`. The exit IP changes each time Gluetun reconnects; that is normal.

**Torrent leak test:** open the Torrent Address detection test on [ipleak.net](https://ipleak.net), add its magnet link to qBittorrent, and wait a minute. 

The IP the page shows is what trackers and peers see, it must be a Mullvad IP, never your home IP. Delete the test torrent afterwards.

**Kill switch test:**

```bash
docker exec gluetun sh -c "ip link set tun0 down"
docker exec qbittorrent wget -qO- --timeout=5 https://am.i.mullvad.net/json
```

With the tunnel down, the second command must fail or time out. Then restore it with `docker restart gluetun && docker restart qbittorrent`.

### About port forwarding

Mullvad removed port forwarding in 2023, so peers cannot connect to you; you can only connect out to peers who are themselves reachable.

Rarely seeded torrents can be slower. If that matters to you, Gluetun supports providers with port forwarding, such as ProtonVPN, and can configure the port automatically.

## Step 2: Prowlarr and FlareSolverr

Prowlarr is the one place you add and manage indexers, it then syncs them to Radarr and Sonarr automatically. 

FlareSolverr is a helper that solves Cloudflare challenges for indexers that need it.

### Deploy both

```yaml
  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    environment:
      PUID: 1000
      PGID: 1000
      TZ: America/Toronto
    volumes:
      - /opt/docker/config/prowlarr:/config
    networks:
      - arr_network
    ports:
      - "${SERVER_IP}:9696:9696"
    restart: unless-stopped

  flaresolverr:
    image: ghcr.io/flaresolverr/flaresolverr:latest
    container_name: flaresolverr
    environment:
      LOG_LEVEL: info
      TZ: America/Toronto
    networks:
      - arr_network
    restart: unless-stopped
```

FlareSolverr has no published port because only Prowlarr talks to it, over the Docker network. 

Prowlarr is not behind the VPN, so indexer searches come from your home IP. To hide them, put Prowlarr in Gluetun's network like qBittorrent. That takes four changes:

- In Prowlarr's service, replace `networks:` and `ports:` with `network_mode: "service:gluetun"`.
- In Gluetun's service, add `- "${SERVER_IP}:9696:9696"` under `ports:`.
- Change Gluetun's `FIREWALL_INPUT_PORTS` to `"8080,9696"`.
- Everywhere this guide says `http://prowlarr:9696`, use `http://gluetun:9696` instead.

```bash
docker compose up -d
docker logs flaresolverr --tail 20     # should end with "Serving on http://0.0.0.0:8191"
```

Open `http://SERVER_IP:9696` and set up authentication with **Forms (login page)**.

### Connect FlareSolverr

1. **Settings → Indexers → + → FlareSolverr.**
2. **Host:** `http://flaresolverr:8191`. Not `localhost` inside the Prowlarr container, localhost is Prowlarr itself.
3. **Tags:** type `flaresolverr` and press **Enter** so it becomes a tag chip.
4. **Request Timeout:** `120`. Cloudflare challenges commonly take about 30 seconds to solve, and the default can cut them off.
5. **Test**, then **Save**.

If the FlareSolverr card shows **Disabled**, it has no tag. A proxy with no tag applies to nothing.

### Add indexers

1. **Indexers → Add Indexer**, search for it, and fill in what it asks for (API key, login or cookie).
2. If the indexer sits behind Cloudflare, add the **same** `flaresolverr` tag to it. Prowlarr only routes an indexer through FlareSolverr when the tags match on both sides.
3. **Test.** A Cloudflare-protected indexer takes 30–60 seconds, don’t click again while it runs. Then **Save**.

Watch it work with `docker logs -f flaresolverr`, you should see `Challenge detected` and then `Challenge solved!`. 

Tag only the indexers that need it, because FlareSolverr makes every request slower.

Prowlarr only syncs an indexer to an app if it carries that app’s categories (Movies for Radarr, TV for Sonarr).

## Step 3: Radarr and Sonarr

Radarr handles movies and Sonarr handles TV. They search the indexers from Prowlarr, send releases to qBittorrent, then import finished downloads into the media folders with clean names.

### Deploy

```yaml
  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    environment:
      PUID: 1000
      PGID: 1000
      TZ: America/Toronto
    volumes:
      - /opt/docker/config/radarr:/config
      - /srv:/data
    networks:
      - arr_network
    ports:
      - "${SERVER_IP}:7878:7878"
    restart: unless-stopped

  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    environment:
      PUID: 1000
      PGID: 1000
      TZ: America/Toronto
    volumes:
      - /opt/docker/config/sonarr:/config
      - /srv:/data
    networks:
      - arr_network
    ports:
      - "${SERVER_IP}:8989:8989"
    restart: unless-stopped
```

Both mount `/srv` as `/data`, exactly like qBittorrent. That shared mount is what makes hardlinks possible.

Start them with `docker compose up -d`. Radarr is at `http://SERVER_IP:7878`, Sonarr at `http://SERVER_IP:8989`. In each, set up **Forms** authentication when asked.

### Root folders

**Settings → Media Management → Add Root Folder:** `/data/media/movies` in Radarr, `/data/media/tv` in Sonarr.

If you get *Folder is not writable by user ‘abc’*: `abc` is the user inside the container, mapped to UID 1000. Fix ownership on the server, then confirm from inside the container:

```bash
sudo chown -R 1000:1000 /srv/media /srv/downloads
sudo chmod -R u+rwX,g+rwX /srv/media /srv/downloads
docker exec radarr touch /data/media/movies/test && echo OK
docker exec radarr rm /data/media/movies/test
```

### Download client

**Settings → Download Clients → + → qBittorrent:**

- **Host:** `gluetun`. Not `qbittorrent`, qBittorrent lives in Gluetun’s network, so Gluetun’s name is its address.
- **Port:** `8080`
- **Username / Password:** your qBittorrent login
- **Category:** `radarr` in Radarr, `tv-sonarr` in Sonarr. Each app’s downloads go to their own subfolder.

**Test**, then **Save**.

### Media management, naming and hardlinks

In **Settings → Media Management**, click **Show Advanced** at the top, then:

- **Rename Movies** (Radarr) / **Rename Episodes** (Sonarr): on.
- **Use Hardlinks instead of Copy:** on (the default; confirm it).
- **Naming formats:** the defaults work. For names tuned to Jellyfin or Plex, use the naming schemes from the [TRaSH Guides](https://trash-guides.info).

Check that downloads and media really are on one filesystem: `df /srv/downloads /srv/media` must show the same device on both lines.

### Quality profiles

A quality profile tells Radarr and Sonarr which releases they're allowed to download and which they prefer. Each movie or series has one profile attached.

**Settings → Profiles:** edit a built-in profile such as **HD-1080p**. Tick only the qualities you want and set **Upgrade Until**.

There is no separate “default profile” setting. The default is whatever you pick in the Add dialog, and the app remembers it. To change many titles at once: **Movies → Select Movies** (or **Series → Select Series**), select all, and choose the profile at the bottom. If you add titles through Seerr, its own server settings decide the profile (Step 6).

### Connect Radarr and Sonarr to Prowlarr

1. Copy each app’s API key from its **Settings → General**.
2. In Prowlarr: **Settings → Apps → +**, pick Radarr.
   - **Prowlarr Server:** `http://prowlarr:9696`
   - **Radarr Server:** `http://radarr:7878`
   - **API Key:** Radarr’s key
   - **Sync Level:** Full Sync
3. **Test**, **Save**. Repeat for Sonarr with `http://sonarr:8989`.
4. Click **Sync App Indexers**.



### Movie statuses explained

| Status | Colour | Meaning |
| --- | --- | --- |
| Downloaded | Green | The file is in the media folder |
| Missing | Red | Released and monitored, but no file yet. Radarr searches automatically |
| Not Available | Blue | Not yet at its Minimum Availability (for example, not released digitally). Radarr waits until it is |


## Step 4: Bazarr

Bazarr reads your movies and shows from Radarr and Sonarr and downloads matching subtitles next to each file.

### Deploy

```yaml
  bazarr:
    image: lscr.io/linuxserver/bazarr:latest
    container_name: bazarr
    environment:
      PUID: 1000
      PGID: 1000
      TZ: America/Toronto
    volumes:
      - /opt/docker/config/bazarr:/config
      - /srv:/data
    networks:
      - arr_network
    ports:
      - "${SERVER_IP}:6767:6767"
    restart: unless-stopped
```

The same `/srv:/data` mount means Bazarr sees exactly the paths Radarr and Sonarr report, so you need no path mappings.

Start it and open `http://SERVER_IP:6767`. First go to **Settings → General → Security**, set **Authentication** to **Form**, create a login, and click **Save** (top left; Bazarr does not save automatically).

### Connect Sonarr and Radarr

**Settings → Sonarr:** Enabled on, Address `sonarr`, Port `8989`, Sonarr’s API key. **Test**, **Save**.

**Settings → Radarr:** Enabled on, Address `radarr`, Port `7878`, Radarr’s API key. **Test**, **Save**.

Leave path mappings empty.

### Languages

In **Settings → Languages**:

1. **Languages Filter:** add your languages.
2. **Language Profiles → Add New Profile:** name it `English`, add English, save.
3. **Default Settings:** turn on the defaults for **Series** and **Movies** and pick the `English` profile, so new titles get it automatically.
4. **Save.**

### Providers

**Settings → Providers → +.** Two or three providers are enough; each extra one slows searches.

| Provider | Account needed | Good for |
| --- | --- | --- |
| OpenSubtitles.com | Yes (free) | Largest general library |
| Podnapisi | No | Movies and TV, no setup |
| Addic7ed | Yes (free) | TV shows |

### Automatic searches and existing media

Bazarr automatically searches for anything that has a language profile and is missing subtitles, the timing is under **Settings → Scheduler**, and the defaults are fine.

Titles added before you set the default profile have none. Go to **Series** and then **Movies**, click **Mass Edit**, select all, set the profile to `English` or your profile, and save. The **Wanted** page then fills with missing subtitles, and Bazarr starts fetching them.

**Verify:** open a movie in Bazarr and click the search icon. Results should come back, and a file such as `Movie (Year).en.srt` should appear next to the video in `/srv/media/movies/`.

## Step 5: Jellyfin with Intel Quick Sync

Jellyfin scans the folders Radarr and Sonarr fill and streams them to your TV, browser and phone. 

It never moves or changes files, so it gets read-only access to the media.

### Check your hardware first

```bash
lscpu | grep "Model name"
ls -l /dev/dri
```

If `/dev/dri` contains `renderD128`, your server has a GPU that Jellyfin can use for transcoding. The example server’s i7-9850H has Intel UHD Graphics 630 (Quick Sync) which means it decodes and encodes H.264 and HEVC including 10-bit, decodes VP9, but cannot decode AV1.

### Deploy

```bash
sudo mkdir -p /opt/docker/cache/jellyfin
sudo chown -R 1000:1000 /opt/docker/cache/jellyfin
```

```yaml
  jellyfin:
    image: lscr.io/linuxserver/jellyfin:latest
    container_name: jellyfin
    devices:
      - /dev/dri:/dev/dri                              # Intel GPU; remove if you have none
    environment:
      PUID: 1000
      PGID: 1000
      TZ: America/Toronto
    volumes:
      - /opt/docker/config/jellyfin:/config            # config and metadata
      - /opt/docker/cache/jellyfin:/config/cache       # cache, safe to wipe
      - /srv/media:/data/media:ro                      # media, read-only
    networks:
      - arr_network
    ports:
      - "${SERVER_IP}:8096:8096"
      - "${SERVER_IP}:7359:7359/udp"                    # auto-discovery for TV apps
    restart: unless-stopped
```

- **Config and metadata** live in `/opt/docker/config/jellyfin` (metadata under `data/metadata`).
- **Cache** is separate, so you can clear it without touching settings.
- **Media** is mounted with `:ro`. Jellyfin can read the library but never change or delete it. Only `media` is mounted, not `downloads`.
- The linuxserver image adds its user to the `video` and `render` groups automatically, so `/dev/dri` needs no permission changes.
- Port `7359/udp` is for auto-discovery. Discovery relies on broadcasts, which often don't reach a container on a bridge network, so if a TV app doesn't find the server, type `http://SERVER_IP:8096` in by hand.

Start it, then confirm the GPU is visible:

```bash
docker compose up -d
docker exec jellyfin /usr/lib/jellyfin-ffmpeg/vainfo
```

You should see `Intel iHD driver` and a list of `VAProfile...` lines. `VLD` entries are decode, `EncSlice` entries are encode.

### Setup wizard and libraries

Open `http://SERVER_IP:8096`, pick a language and create the admin user. Add libraries:

| Library | Content type | Folder |
| --- | --- | --- |
| Movies | Movies | `/data/media/movies` |
| TV Shows | Shows | `/data/media/tv` |
| Music (optional) | Music | `/data/media/music` |

### Library settings

**Dashboard → Libraries → ⋯ on a library → Manage library:**

- **Language and country:** Your language and country.
- **Metadata downloaders and image fetchers:** keep the defaults (TheMovieDb, plus TheTVDB for shows if offered).
- **Save artwork into media folders:** off. The media folder is read-only, so artwork is stored in Jellyfin’s metadata folder instead.
- **Metadata savers (Nfo):** off, for the same reason.
- **Enable real-time monitoring:** on, so new files are detected as they arrive.

A full scan also runs every 12 hours (**Dashboard → Scheduled Tasks → Scan Media Library**).

### Connect Radarr and Sonarr to Jellyfin

To make new imports appear immediately, let Radarr and Sonarr tell Jellyfin when something arrives:

1. In Jellyfin, create a key in **Dashboard → API Keys → +** (name it `arr`).
2. In **Radarr**, go to **Settings → Connect → + → Emby / Jellyfin**: Host `jellyfin`, Port `8096`, that API key, **Update Library** on. **Test**, **Save**.
3. Do the same in **Sonarr**.

To refresh by hand: **Dashboard → Libraries → Scan All Libraries** picks up new files; **⋯ → Refresh metadata** on a title fixes its info; **⋯ → Identify** fixes a wrong match.

### Hardware transcoding

**Dashboard → Playback → Transcoding** (settings for the example Intel UHD 630):

| Setting | Value |
| --- | --- |
| Hardware acceleration | Intel QuickSync (QSV) |
| QSV Device | `/dev/dri/renderD128` |
| Hardware decoding | H264, HEVC, MPEG2, VC1, VP8, VP9, HEVC 10bit, VP9 10bit (AV1 off) |
| Prefer OS native DXVA or VA-API decoders | On |
| Enable hardware encoding | On |
| Intel Low-Power H.264 / HEVC encoder | Off (needs extra firmware setup on this generation) |
| Allow encoding in HEVC format | On |
| Enable tone mapping | On (turn off if HDR transcodes fail) |

Tick only the codecs your own `vainfo` output lists as `VLD`. Newer Intel CPUs also decode AV1.

## Step 6: Seerr

Seerr is the request and discovery front end.

You can browse trending titles, search movies and TV in one box, and request with one click. 

It is the merged successor of Overseerr and Jellyseerr, published as `ghcr.io/seerr-team/seerr` ([docs](https://docs.seerr.dev/getting-started/docker/)). 

It is optional for a single user, since you can add titles directly in Radarr and Sonarr, but it is the nicer way to browse.

### Deploy

Seerr does not use PUID/PGID. It always runs as UID 1000, which must own its config folder:

```bash
sudo mkdir -p /opt/docker/config/seerr
sudo chown -R 1000:1000 /opt/docker/config/seerr
```

```yaml
  seerr:
    image: ghcr.io/seerr-team/seerr:latest
    container_name: seerr
    init: true
    environment:
      TZ: America/Toronto
      LOG_LEVEL: info
    volumes:
      - /opt/docker/config/seerr:/app/config
    networks:
      - arr_network
    ports:
      - "${SERVER_IP}:5055:5055"
    restart: unless-stopped
```

Start it and open `http://SERVER_IP:5055`.

### Connect Jellyfin

1. Choose **Jellyfin** as the media server.
2. **Jellyfin URL:** `http://jellyfin:8096`.
3. Enter an email address and your Jellyfin admin username and password. Your Jellyfin admin becomes the Seerr admin.
4. **Sync Libraries**, tick Movies and TV Shows, then **Start Scan**. Seerr can now mark titles you already have as Available.

For other people: **Users → Import Jellyfin Users**, and keep **Settings → Users → Enable Jellyfin Sign-In** on. They log in with their Jellyfin accounts.

### Connect Radarr and Sonarr

**Settings → Services → Add Radarr Server:**

- **Default Server:** on
- **Hostname:** `radarr`, **Port:** `7878`, **Use SSL:** off
- **API Key:** from Radarr → Settings → General
- **Test.** The dropdowns below fill in only after a successful test.
- **Quality Profile:** the one you want for requests, for example HD-1080p. This, not Radarr, decides the profile of everything requested through Seerr.
- **Root Folder:** `/data/media/movies`
- **Minimum Availability:** Released, so it doesn’t grab low-quality cinema copies
- **External URL** (optional): `http://SERVER_IP:7878`, so links in Seerr open Radarr in your browser

**Add Sonarr Server:** the same with `sonarr`, `8989`, Sonarr’s key, root folder `/data/media/tv`, and **Season Folders** on.

### Requests and permissions

With only one user, skip this: an admin’s requests are auto-approved and unlimited.

With several users, set it in **Settings → Users → Default Permissions**:

- **Request**, or only **Request Movies** / **Request Series**
- **Auto-Approve** (all, movies or series) to skip manual approval, or leave it off and approve under **Requests**
- **Global Movie / Series Request Limits**, for example 5 movies and 2 series every 7 days

Per-person overrides: **Users →** the person **→ Edit → Permissions**.

## Step 7: Homepage dashboard

[Homepage](https://gethomepage.dev) puts every app on one page, with live stats that make it easy to see download speeds, queue sizes, what is streaming, and whether each container is running.

### Deploy

```bash
sudo mkdir -p /opt/docker/config/homepage
```

```yaml
  homepage:
    image: ghcr.io/gethomepage/homepage:latest
    container_name: homepage
    environment:
      TZ: America/Toronto
      HOMEPAGE_ALLOWED_HOSTS: ${SERVER_IP}:3000
    volumes:
      - /opt/docker/config/homepage:/app/config
      - /var/run/docker.sock:/var/run/docker.sock:ro   # optional: container status
    networks:
      - arr_network
    ports:
      - "${SERVER_IP}:3000:3000"
    restart: unless-stopped
```

- `HOMEPAGE_ALLOWED_HOSTS` is required, including the port. Without it, Homepage refuses to load from that address.
- The Docker socket gives Homepage the running/stopped dot on each tile. It also gives the container wide control over Docker, even read-only. Homepage’s own docs say mounting the socket directly needs Homepage to run as root (or in the `docker` group) and isn’t their recommended method. If you’d rather not, remove that line and the `server:`/`container:` lines below.

Start it and open `http://SERVER_IP:3000`. On first start, Homepage creates its config files in `/opt/docker/config/homepage`, it reloads them automatically whenever you save, so just refresh the page.

### Config files

These files are in `/opt/docker/config/homepage`. Edit `docker.yaml` (only if you kept the socket) and `services.yaml`; `settings.yaml` is optional.

#### docker.yaml

Only if you kept the socket. This names the Docker server `local`:

```yaml
local:
  socket: /var/run/docker.sock
```

#### API keys

| App | Where to find the key |
| --- | --- |
| Radarr, Sonarr, Prowlarr, Bazarr | Settings → General → API Key |
| Seerr | Settings → General → API Key |
| Jellyfin | Dashboard → API Keys → + (name it `homepage`) |
| qBittorrent | No key; your WebUI username and password |

#### services.yaml

Replace the placeholders with your keys. YAML is indentation-sensitive so use spaces, never tabs.

```yaml
- Media:
    - Jellyfin:
        icon: jellyfin.png
        href: http://SERVER_IP:8096
        server: local
        container: jellyfin
        widget:
          type: jellyfin
          url: http://jellyfin:8096
          key: JELLYFIN_API_KEY
          version: 2
          enableBlocks: true
          enableNowPlaying: true
    - Seerr:
        icon: jellyseerr.png
        href: http://SERVER_IP:5055
        server: local
        container: seerr
        widget:
          type: jellyseerr
          url: http://seerr:5055
          key: SEERR_API_KEY

- Management:
    - Radarr:
        icon: radarr.png
        href: http://SERVER_IP:7878
        server: local
        container: radarr
        widget:
          type: radarr
          url: http://radarr:7878
          key: RADARR_API_KEY
    - Sonarr:
        icon: sonarr.png
        href: http://SERVER_IP:8989
        server: local
        container: sonarr
        widget:
          type: sonarr
          url: http://sonarr:8989
          key: SONARR_API_KEY
    - Prowlarr:
        icon: prowlarr.png
        href: http://SERVER_IP:9696
        server: local
        container: prowlarr
        widget:
          type: prowlarr
          url: http://prowlarr:9696
          key: PROWLARR_API_KEY
    - Bazarr:
        icon: bazarr.png
        href: http://SERVER_IP:6767
        server: local
        container: bazarr
        widget:
          type: bazarr
          url: http://bazarr:6767
          key: BAZARR_API_KEY

- Downloads:
    - qBittorrent:
        icon: qbittorrent.png
        href: http://SERVER_IP:8080
        server: local
        container: qbittorrent
        widget:
          type: qbittorrent
          url: http://gluetun:8080
          username: QBIT_USERNAME
          password: QBIT_PASSWORD
    - Gluetun:
        icon: gluetun.png
        server: local
        container: gluetun
```

Notes on the widgets:

- **`href`** is the link your browser opens, so it uses the server’s LAN IP. **`url`** is what Homepage calls from inside Docker, so it uses container names.
- **Jellyfin `version: 2`** is needed for Jellyfin 10.12 and later. Without it the widget shows an API error even with a correct key.
- **Seerr** uses the `jellyseerr` widget type; the API is shared.
- **qBittorrent** goes through `gluetun:8080`, like Radarr and Sonarr. A wrong password makes Homepage retry constantly, which gets it banned by qBittorrent.
- The Gluetun tile shows only whether the container runs. Gluetun also has a widget for the VPN IP, which needs an API key in Gluetun’s control-server auth config.

#### settings.yaml (optional)

```yaml
title: Media Server
theme: dark
color: slate
layout:
  Media:
    style: row
    columns: 2
  Management:
    style: row
    columns: 4
  Downloads:
    style: row
    columns: 2
```

If a tile shows **API Error**, click it to see the message. It is almost always a wrong key or URL.

## Step 8: Virtual machines with KVM and Cockpit

The same server can run virtual machines for trying out other operating systems. KVM/QEMU runs the VMs, libvirt manages them, and Cockpit gives you a web interface with a built-in screen console, so your own computer needs nothing but a browser. VMs run directly on the host, not in Docker.

### Check the hardware

```bash
grep -Ec '(vmx|svm)' /proc/cpuinfo
free -h
nproc
```

- The first command must print a number **greater than 0** (it counts CPU threads with Intel VT-x or AMD-V). `0` means virtualization is off then enable Intel Virtualization Technology (VT-x) or AMD SVM in the BIOS.
- `free -h` and `nproc` show the RAM and CPU threads you will share between the stack and your VMs. My server has 16 GB of RAM and 12 threads.

### Plan the resources

The media stack uses about 2 GB of RAM at idle, plus 1–2 GB more while Jellyfin transcodes. Keep 5–6 GB for the host and the stack; on a 16 GB server that leaves about 8–10 GB for VMs in total.

| VM | RAM | vCPUs | Disk |
| --- | --- | --- | --- |
| Light Linux (Debian, Fedora Server, Alpine) | 2 GB | 2 | 20 GB |
| Linux desktop (Ubuntu, Fedora, Mint) | 4 GB | 4 | 30 GB |
| Windows 11 | 6–8 GB | 4 | 80 GB (64 GB is the Windows minimum) |

vCPUs can be over-allocated safely because the stack mostly idles. RAM cannot: the RAM of all running VMs plus the stack must fit in physical memory.

### Install KVM, libvirt and Cockpit

On Debian:

```bash
sudo apt update
sudo apt install qemu-system-x86 qemu-utils libvirt-daemon-system libvirt-clients virtinst ovmf swtpm swtpm-tools cockpit cockpit-machines
```

| Package | Purpose |
| --- | --- |
| `qemu-system-x86`, `qemu-utils` | The hypervisor and disk tools |
| `libvirt-daemon-system`, `libvirt-clients` | Manages VMs, networks and storage (`virsh`) |
| `virtinst` | `virt-install`, for creating VMs from the command line |
| `ovmf`, `swtpm`, `swtpm-tools` | UEFI firmware and a virtual TPM, needed for Windows 11 |
| `cockpit`, `cockpit-machines` | The web interface and its VM page |


Give your user access and start the services:

```bash
sudo usermod -aG libvirt,kvm $USER
sudo systemctl enable --now libvirtd cockpit.socket
sudo virsh net-autostart default
sudo virsh net-start default
```

`net-start` may report that the network is already active, that is fine. Log out and back in so the new groups apply, then check:

```bash
virsh -c qemu:///system list --all     # empty table, no errors
ls -l /dev/kvm                          # must exist
df -h /var/lib/libvirt/images           # free space for VM disks
```

**Let Cockpit talk to libvirt.** Cockpit's VM page reaches libvirt through a helper called `libvirt-dbus`, which runs as its own `libvirtdbus` user. When everything is installed in one `apt` run, that user can end up outside the `libvirt` group, and Cockpit then says *Virtualization service (libvirt) is not active* even though libvirt is running. Fix it before opening Cockpit:

```bash
sudo usermod -aG libvirt libvirtdbus
sudo systemctl reload dbus
sudo busctl --system tree org.libvirt 2>&1 | head -5
```

The last command should print a tree starting with `/org/libvirt`. If it says *Launch helper exited with unknown return code 1*, the helper still can't start, check `id libvirtdbus` lists the `libvirt` group.

VM disks are stored in `/var/lib/libvirt/images` by default. Make sure that drive has room for 20–80 GB per VM.

### Open Cockpit

1. On your computer, go to `https://SERVER_IP:9090`.
2. Accept the certificate warning. Cockpit uses a self-signed certificate.
3. Log in with your server’s Linux username and password.
4. If the page says limited access, click **Turn on administrative access**.
5. Open **Virtual Machines** in the left menu.

### Get installation ISOs onto the server

Keep ISOs in their own folder that your user owns, so you can copy them straight from your computer. 

*Don't stage them in `/tmp/`*.

On recent Debian, `/tmp` is a RAM-backed tmpfs capped at about half your memory (7.8 GB on a 16 GB server), which a Windows ISO of about 7 GB can fill. You also can't write to `/var/lib/libvirt/images/` directly, because it belongs to root.

**1. Create the ISO folder:**

```bash
sudo mkdir -p /var/lib/libvirt/isos
sudo chown $USER:$USER /var/lib/libvirt/isos
sudo chmod 755 /var/lib/libvirt/isos
ls -ld /var/lib/libvirt/isos
```

The last line should show `drwxr-xr-x` with your user as owner. 755 lets you write and lets libvirt read.

**2. Copy the ISOs** from your own computer over SSH. On macOS or Linux, use `rsync` (install it on the server with `sudo apt install -y rsync` if it's missing). Run this on your computer, not the server:

```bash
rsync -avhP ~/Downloads/Windows11*.iso user@SERVER_IP:/var/lib/libvirt/isos/
```

Change the file names to match your ISOs; you can list several before the destination. No `sudo` is needed. If the transfer stops, run the same command again and it resumes.

On Windows, `rsync` isn't built in, so use `scp` in PowerShell instead (it can't resume, so rerun it from the start if it fails):

```powershell
scp $env:USERPROFILE\Downloads\Win11.iso user@SERVER_IP:/var/lib/libvirt/isos/
```

**3. Confirm they arrived** (on the server):

```bash
ls -lh /var/lib/libvirt/isos/
```

Compare the sizes with the originals (`ls -lh ~/Downloads/*.iso` on your computer). They must match exactly; a smaller file is a broken partial copy.

**4. Register the folder with libvirt**, so Cockpit lists the ISOs when you create a VM:

```bash
sudo virsh pool-define-as isos dir --target /var/lib/libvirt/isos
sudo virsh pool-autostart isos
sudo virsh pool-start isos
sudo virsh vol-list isos
```

`vol-list` should show every ISO in the folder.

ISOs live in `/var/lib/libvirt/isos/`. VM disks stay in `/var/lib/libvirt/images/`, managed by libvirt.


For common Linux distributions you can skip this, Cockpit can download the installer itself (installation type **Download an OS**).

### Create a Linux VM

These steps work for any Linux distribution (Ubuntu, Fedora, Debian, Arch, Mint and so on).

#### Create it

In Cockpit, **Virtual Machines → Create VM**:

| Field | Value |
| --- | --- |
| Name | A short name, for example `fedora-test` |
| Installation type | Local install media, or Download an OS for common distributions |
| Installation source | The ISO from `/var/lib/libvirt/isos/` |
| Operating system | The matching distribution; it sets suitable drivers and defaults |
| Storage | Create new volume, sized from the table under “Plan the resources” |
| Memory | From the same table |

If you run only one VM at a time, you can be more generous. My server gives me a single test VM **8 GB of RAM and a 40 GB disk**, which still leaves about 7 GB for the host and the media stack. 

Two VMs that size running together would squeeze the stack, so shut one down before starting another, but that's my case, if you have the RAM to spare go ahead.

Choose **Create and edit** instead of Create and run if you want to set the CPUs before the first boot.

#### Set the CPUs

Open the VM, then **Overview → vCPUs → edit**. A good setting for a 12-thread host is 4 vCPUs:

| Field | Value |
| --- | --- |
| vCPU maximum | `4` (raise this first; the count can't exceed it) |
| vCPU count | `4` |
| Sockets | `1` |
| Cores per socket | `4` |
| Threads per core | `1` |
| Mode | `host-passthrough` (passes the real CPU's features through; the fastest option) |

Sockets × cores × threads must equal the vCPU count. If the VM is running, the change applies only after a full shutdown and start from Cockpit, a reboot inside the VM is not enough.

#### Install the OS

Start the VM and open its **Console** tab. Pick the installer from the ISO's boot menu and follow the distribution's installer in the browser. 

The VM gets internet access automatically through libvirt's NAT network. 

When asked, install to the VM's virtual disk (usually `/dev/vda`) and let the installer partition it automatically.

#### Boot the installed system

After the installer finishes, reboot. 

If the VM boots the installer again, shut it down, open the VM's **Disks** section, eject or remove the CD-ROM holding the ISO, and start it again.


### Create a Windows 11 VM

Windows 11 needs UEFI firmware, a TPM 2.0 chip and a disk and network card its installer recognizes. 

Those are easy to get wrong in Cockpit's form, so create the VM with one `virt-install` command on the server, then use it from Cockpit like any other VM. The `ovmf`, `swtpm` and `swtpm-tools` packages from the install step provide the UEFI firmware and the virtual TPM.

#### Create the VM

```bash
sudo virt-install \
  --name win11 \
  --osinfo win11 \
  --memory 8192 \
  --vcpus 4,sockets=1,cores=4,threads=1 \
  --cpu host-passthrough \
  --boot uefi \
  --tpm emulator \
  --disk size=80,bus=sata \
  --cdrom /var/lib/libvirt/isos/YOUR_WINDOWS_ISO.iso \
  --network network=default,model=e1000e \
  --graphics vnc \
  --noautoconsole
```

| Option | Why |
| --- | --- |
| `--osinfo win11` | Applies libvirt's Windows 11 defaults |
| `--memory 8192`, `--vcpus 4,...` | 8 GB and 4 vCPUs (1 socket × 4 cores), for one VM at a time; use 4–6 GB if VMs will run together |
| `--cpu host-passthrough` | Passes the real CPU's features through; the fastest option |
| `--boot uefi`, `--tpm emulator` | Meet Windows 11's UEFI and TPM 2.0 requirements |
| `--disk size=80,bus=sata` | 80 GB leaves room for updates and apps (64 GB is Windows' minimum and fills fast). SATA works without extra drivers |
| `--network ...,model=e1000e` | A network card Windows supports out of the box |
| `--graphics vnc`, `--noautoconsole` | Shows the screen in Cockpit's console instead of opening a window on the server |

The command ends with *Domain creation completed*. SATA and e1000e are slower than libvirt's virtio devices, but they need no extra drivers and are fine for testing.

#### Catch the boot prompt

Go straight to Cockpit → **Virtual Machines → win11 → Console**. *Press any key to boot from CD or DVD...* shows for only about 5 seconds, click inside the console and press a key. 

If you miss it, you land in a UEFI shell or boot manager. Use **Force shut down**, then **Run**, and try again.

#### Run Windows Setup

1. Choose language and keyboard, then **Install Windows 11**.
2. **Product key:** choose **I don't have a product key**. Unactivated Windows works for testing, with a watermark and limited personalization.
3. Pick an edition (Home or Pro) and accept the license.
4. Select the unallocated 80 GB drive and click **Next**. Windows creates its own partitions.
5. Setup copies files and reboots several times. Don't press a key at the boot-from-CD prompt after the first time, or the installer starts over.
6. Finish the out-of-box setup (region, keyboard, account). It will likely ask you to sign in with a Microsoft account.


#### Growing the Windows disk later

If the disk turns out too small, you can enlarge it.

1. Shut Windows down (Start → Power → Shut down, or `sudo virsh shutdown win11`) and wait until Cockpit shows **Shut off**. Never resize a running VM's disk.
2. Delete the VM's snapshots first (VM → **Snapshots**), because `qemu-img resize` refuses a disk that has internal snapshots. Then, on the server, find the disk and grow it:

    ```bash
    sudo virsh domblklist win11
    sudo qemu-img resize /var/lib/libvirt/images/win11.qcow2 100G
    sudo qemu-img info /var/lib/libvirt/images/win11.qcow2 | grep "virtual size"
    ```

3. Start the VM. In Windows, right-click **Start → Disk Management**. The new space shows as Unallocated at the end of Disk 0. Right-click **C: → Extend Volume**.
4. If Extend Volume is greyed out, a Recovery partition sits between C: and the free space. On a test VM you can delete it: open **Terminal (Admin)**, run `diskpart`, then `list disk`, `select disk 0`, `list partition`, `select partition N` (the Recovery one, usually the last, about 600 MB–1 GB), `delete partition override` and `exit`. Then extend C: again.

### Networking

VMs use libvirt’s default NAT network. Each VM gets a `192.168.122.x` address and internet access, and the server can reach it, but other devices on your LAN cannot connect to it directly. 

For testing operating systems through the console, that isolation is a benefit. Reaching a VM from your computer (for SSH, say) needs a network bridge instead.

### Good habits

- **Leave RAM for the stack.** Never give running VMs so much memory that Jellyfin and the \*arr apps are squeezed.
- **Shut down VMs you aren’t using.** A running VM holds its RAM the whole time.
- **Snapshot before experiments:** VM → **Snapshots → Create snapshot**, so you can roll back anything you break. Depending on your libvirt version, snapshots may not work for UEFI VMs such as the Windows 11 one, so try it before you rely on it. Delete old snapshots before you resize a disk.
- **Watch disk space** with `df -h /var/lib/libvirt/images`, so VM disks don’t fill the system drive.

## End of Guide

The setup is done. The rest of this guide is reference material: the complete config file, managing the stack, day-to-day use, backups and troubleshooting.

### Complete compose.yaml

This is the whole stack in one file at `/opt/docker/compose/arr-stack/compose.yaml`, with the `.env` from Prerequisites beside it. Change `TZ` and the UID/GID if yours differ, and remove the Jellyfin `devices` lines if you have no Intel GPU. The server IP, subnets and VPN values come from `.env`.

```yaml
services:
  gluetun:
    image: qmcgaw/gluetun:latest
    container_name: gluetun
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    environment:
      VPN_SERVICE_PROVIDER: ${VPN_SERVICE_PROVIDER}
      VPN_TYPE: ${VPN_TYPE}
      WIREGUARD_PRIVATE_KEY: ${WIREGUARD_PRIVATE_KEY}
      WIREGUARD_ADDRESSES: ${WIREGUARD_ADDRESSES}
      SERVER_COUNTRIES: ${SERVER_COUNTRIES}
      SERVER_CITIES: ${SERVER_CITIES}
      TZ: America/Toronto
      FIREWALL_INPUT_PORTS: "8080"
      FIREWALL_OUTBOUND_SUBNETS: ${DOCKER_SUBNET},${LAN_SUBNET}
    volumes:
      - /opt/docker/config/gluetun:/gluetun
    networks:
      - arr_network
    ports:
      - "${SERVER_IP}:8080:8080"
    restart: unless-stopped

  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    network_mode: "service:gluetun"
    environment:
      PUID: 1000
      PGID: 1000
      TZ: America/Toronto
      WEBUI_PORT: 8080
    volumes:
      - /opt/docker/config/qbittorrent:/config
      - /srv:/data
    restart: unless-stopped
    depends_on:
      gluetun:
        condition: service_healthy

  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    environment:
      PUID: 1000
      PGID: 1000
      TZ: America/Toronto
    volumes:
      - /opt/docker/config/prowlarr:/config
    networks:
      - arr_network
    ports:
      - "${SERVER_IP}:9696:9696"
    restart: unless-stopped

  flaresolverr:
    image: ghcr.io/flaresolverr/flaresolverr:latest
    container_name: flaresolverr
    environment:
      LOG_LEVEL: info
      TZ: America/Toronto
    networks:
      - arr_network
    restart: unless-stopped

  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    environment:
      PUID: 1000
      PGID: 1000
      TZ: America/Toronto
    volumes:
      - /opt/docker/config/radarr:/config
      - /srv:/data
    networks:
      - arr_network
    ports:
      - "${SERVER_IP}:7878:7878"
    restart: unless-stopped

  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    environment:
      PUID: 1000
      PGID: 1000
      TZ: America/Toronto
    volumes:
      - /opt/docker/config/sonarr:/config
      - /srv:/data
    networks:
      - arr_network
    ports:
      - "${SERVER_IP}:8989:8989"
    restart: unless-stopped

  bazarr:
    image: lscr.io/linuxserver/bazarr:latest
    container_name: bazarr
    environment:
      PUID: 1000
      PGID: 1000
      TZ: America/Toronto
    volumes:
      - /opt/docker/config/bazarr:/config
      - /srv:/data
    networks:
      - arr_network
    ports:
      - "${SERVER_IP}:6767:6767"
    restart: unless-stopped

  jellyfin:
    image: lscr.io/linuxserver/jellyfin:latest
    container_name: jellyfin
    devices:
      - /dev/dri:/dev/dri
    environment:
      PUID: 1000
      PGID: 1000
      TZ: America/Toronto
    volumes:
      - /opt/docker/config/jellyfin:/config
      - /opt/docker/cache/jellyfin:/config/cache
      - /srv/media:/data/media:ro
    networks:
      - arr_network
    ports:
      - "${SERVER_IP}:8096:8096"
      - "${SERVER_IP}:7359:7359/udp"
    restart: unless-stopped

  seerr:
    image: ghcr.io/seerr-team/seerr:latest
    container_name: seerr
    init: true
    environment:
      TZ: America/Toronto
      LOG_LEVEL: info
    volumes:
      - /opt/docker/config/seerr:/app/config
    networks:
      - arr_network
    ports:
      - "${SERVER_IP}:5055:5055"
    restart: unless-stopped

  homepage:
    image: ghcr.io/gethomepage/homepage:latest
    container_name: homepage
    environment:
      TZ: America/Toronto
      HOMEPAGE_ALLOWED_HOSTS: ${SERVER_IP}:3000
    volumes:
      - /opt/docker/config/homepage:/app/config
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - arr_network
    ports:
      - "${SERVER_IP}:3000:3000"
    restart: unless-stopped

networks:
  arr_network:
    external: true
```

### Managing the stack

Run these from `/opt/docker/compose/arr-stack`:

| Task | Command |
| --- | --- |
| Apply changes to compose.yaml | `docker compose up -d --remove-orphans` |
| Restart everything | `docker compose restart` |
| Full stop and start | `docker compose down && docker compose up -d` |
| See what is running | `docker compose ps` |
| Update all images | `docker compose pull && docker compose up -d` |
| Follow one app’s log | `docker logs -f <container>` |

Whenever Gluetun is recreated (after changing its settings or updating it), run `docker restart qbittorrent` so qBittorrent reattaches to the new network.

### Test a reboot

Once everything runs, check that the stack comes back on its own: `sudo reboot`, wait about two minutes, then run `docker ps`. Every container should be up, with Gluetun `(healthy)`. If only FlareSolverr is running, see the reboot entry in Troubleshooting.

### Backups

Everything you configured lives in `/opt/docker/config` and `/opt/docker/compose/arr-stack`. Losing them means setting up every app again, so copy them somewhere else now and then. Stop the stack first so the app databases are consistent:

```bash
cd /opt/docker/compose/arr-stack
docker compose down
sudo tar -czf ~/arr-backup-$(date +%F).tar.gz /opt/docker/config /opt/docker/compose/arr-stack
docker compose up -d
```

Then copy the file to another computer, for example with `rsync -avhP user@SERVER_IP:~/arr-backup-*.tar.gz .` run on that computer. The archive contains your `.env` and API keys, so keep it private.

### Day-to-day use

Once the stack runs, most days you only touch Seerr and Jellyfin; the rest works in the background.

#### Where things are

| What | On the server | Inside containers |
| --- | --- | --- |
| Movies | `/srv/media/movies/Title (Year)/` | `/data/media/movies` |
| TV shows | `/srv/media/tv/Show/Season 01/` | `/data/media/tv` |
| Downloads and seeding torrents | `/srv/downloads/torrents/radarr/` and `tv-sonarr/` | `/data/downloads/torrents` |
| Subtitles | Next to each video, e.g. `Title (Year).en.srt` | Same |
| App settings | `/opt/docker/config/<app>/` | `/config` |

Files in `downloads` and `media` are hardlinks to the same data, so seeding costs no extra space.

#### Watching downloads

- **Seerr:** open the requested title to see a progress bar and ETA.
- **Radarr / Sonarr → Activity → Queue:** progress, plus import status and errors.
- **qBittorrent** (`http://SERVER_IP:8080`): full detail on speed, seeds and peers.

#### Adding files you already own

Copy them from your computer to the server with `rsync`, run on your computer (macOS and Linux):

```bash
rsync -avhP "/Users/you/Movies/Some Movie (2010)" user@SERVER_IP:/srv/downloads/manual/
```

- `-a` keeps folders and timestamps, `-v` lists files, `-h` gives readable sizes, `-P` shows progress and resumes interrupted transfers.
- Quote paths with spaces or parentheses.
- A trailing slash on the source copies the folder’s contents, not the folder itself.
- Add `-n` for a dry run first. Add `--remove-source-files` to move instead of copy (empty folders stay behind).
- Several folders: list them all before the destination.

Then let Radarr organize them: **Wanted → Manual Import**, browse to `/data/downloads/manual`, check each match and its quality, set the mode to **Move**, and click **Import**. Radarr renames the files into the library, and Jellyfin picks them up. Use Sonarr’s Manual Import for TV.

Copying into `downloads/manual` rather than straight into `media` lets Radarr and Sonarr rename and track the files. 

Files dropped straight into `media` are invisible to them until you rescan or use **Library Import**.

#### Quick health checks

```bash
docker compose ps                                          # all running?
docker ps --filter name=gluetun                            # (healthy)?
docker exec qbittorrent wget -qO- https://am.i.mullvad.net/json   # "mullvad_exit_ip":true?
```

## Troubleshooting

Every problem below came up during this build, in roughly the order you are likely to meet them.

| Symptom | Cause | Fix |
| --- | --- | --- |
| Server goes offline when you close the laptop lid | The laptop suspends on lid close | Apply “Keep the laptop awake” under Installing Debian |
| `docker` commands say *permission denied* on `/var/run/docker.sock` | Your user isn't in the `docker` group, or you haven't logged in again since adding it | `sudo usermod -aG docker $USER`, then log out and back in |
| qBittorrent downloads land in `torrents/` instead of `torrents/radarr/` | Torrent Management Mode is Manual | qBittorrent **Options → Downloads → Default Torrent Management Mode: Automatic** |
| SSH to the server suddenly says *Connection refused*, though sshd is listening | A VPN app on your own computer blocking LAN traffic, Gluetun in host network mode, a Docker subnet overlapping your LAN, or the server’s IP changed | Turn on local network sharing in the Mullvad app (or disconnect it); never use `network_mode: host` for Gluetun; check `ip route` for a Docker bridge covering your LAN; check `ip -4 addr` |
| If you tried Deluge instead of qBittorrent: torrents sit at 0 seeds and 0 peers, with brief bursts of downloading | Deluge 2.x / libtorrent 2.0 peer connection problems | Use qBittorrent in the same Gluetun setup, as this guide does |
| qBittorrent: *Your IP address has been banned* | Too many failed logins | `docker restart qbittorrent` clears the ban |
| qBittorrent password forgotten | — | `docker stop qbittorrent`, delete the `WebUI\Password_PBKDF2` line from `/opt/docker/config/qbittorrent/qBittorrent/qBittorrent.conf`, start it, read the new temporary password from `docker logs qbittorrent`, then set your own |
| qBittorrent unreachable after changing Gluetun | qBittorrent still attached to the old Gluetun container | `docker restart qbittorrent` |
| Prowlarr FlareSolverr test: *Connection refused (localhost:8191)* | Host set to `localhost`, which is Prowlarr itself | Host `http://flaresolverr:8191` |
| FlareSolverr card shows **Disabled** | The proxy has no tag | Add the `flaresolverr` tag, press Enter, Save |
| Indexer fails instantly with *blocked by CloudFlare Protection* | The indexer lacks the FlareSolverr tag, so Prowlarr never uses it (no request appears in `docker logs flaresolverr`) | Add the same `flaresolverr` tag to the indexer |
| Prowlarr: *All indexers are unavailable due to failures* | The indexer failed its tests (often a solve timing out) and is in back-off | Set FlareSolverr Request Timeout to 120, fix the indexer’s tag, test again and wait 30–60 s |
| Radarr/Sonarr: *No indexers available with RSS sync enabled* | Prowlarr has not synced any working indexer to the app | Add the app in Prowlarr Settings → Apps, fix failing indexers, click Sync App Indexers |
| Radarr: *Folder ‘/data/media/movies/’ is not writable by user ‘abc’* | Media folders not owned by UID 1000 | `sudo chown -R 1000:1000 /srv/media /srv/downloads` |
| Movie shows **Not Available** (blue) | It hasn’t reached Minimum Availability (not released yet) | Wait; it turns Missing and is searched automatically on release |
| Movie shows **Missing** (red) | Monitored and released, but no file yet | Normal; check Activity → Queue and History, or run Interactive Search to see rejected results |
| Imported movie doesn’t appear in Jellyfin | Jellyfin hasn’t scanned yet | Dashboard → Libraries → Scan All Libraries; add the Jellyfin connection in Radarr and Sonarr so it is automatic |
| Homepage Jellyfin widget: API error with a correct key | Jellyfin 10.12+ needs the newer widget API | Add `version: 2` to the widget |
| Homepage won’t load at all | `HOMEPAGE_ALLOWED_HOSTS` missing or without the port | Set it to `SERVER_IP:3000` |
| rsync to the server: *No space left on device* when copying an ISO to `/tmp/` | `/tmp` is a RAM-backed tmpfs, capped at about half the server's memory | Copy ISOs straight to `/var/lib/libvirt/isos/` (Step 8). Delete partial uploads with `rm -f /tmp/*.iso` |
| `ls /var/lib/libvirt/images/`: *Permission denied* | The folder is readable only by root | Use `sudo ls -lh /var/lib/libvirt/images/` |
| Cockpit: *Virtualization service (libvirt) is not active*, while `systemctl status libvirtd` says running | The `libvirt-dbus` helper can't start: its `libvirtdbus` user isn't in the `libvirt` group (`busctl --system tree org.libvirt` fails with *Launch helper exited with unknown return code 1*) | `sudo usermod -aG libvirt libvirtdbus && sudo systemctl reload dbus`, then log out of Cockpit and back in |
| Transcoding uses the CPU (`libx264` in the FFmpeg log) | Hardware acceleration not enabled, or `/dev/dri` not passed through | Check `vainfo` inside the container, then Dashboard → Playback → Transcoding |

**After a reboot only FlareSolverr is running.** The other containers failed to bind their ports because Docker started before the server had its LAN IP; `docker inspect radarr --format '{{.State.Error}}'` shows *cannot assign requested address*. Run `docker compose up -d` to start them now, then apply the `ip_nonlocal_bind` fix from “Make the stack survive reboots” so it doesn’t happen again.

### Useful diagnostic commands

```bash
docker logs gluetun --since 1h 2>&1 | grep -iE "health|restart|unhealthy|wireguard"
docker exec qbittorrent wget -qO- https://am.i.mullvad.net/json
docker logs -f flaresolverr
docker exec radarr touch /data/media/movies/test && echo OK
docker exec jellyfin ls -R /data/media/movies | head
docker network inspect arr_network --format '{{range .Containers}}{{.Name}} {{end}}'
```

## Sources

- [Docker Engine installation on Debian](https://docs.docker.com/engine/install/debian/)
- [Docker Compose plugin installation on Linux](https://docs.docker.com/compose/install/linux/)
- [Seerr Docker installation](https://docs.seerr.dev/getting-started/docker/)
- [Homepage Docker installation](https://gethomepage.dev/installation/docker/)
- [Homepage Jellyfin widget](https://gethomepage.dev/widgets/services/jellyfin/)
- [TRaSH Guides](https://trash-guides.info) for naming and quality profiles
- [ipleak.net](https://ipleak.net) for the torrent IP leak test
