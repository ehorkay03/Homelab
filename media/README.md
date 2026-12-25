All instances of my local IP and ports have been replaced with the following: `E.E.E.E:PORT`. All remaining IP's are either localhost, or internal container ports that you can either change or leave as is. I recommend leaving them as is unless you already have something on that port. (If you are intending to copy my exact configuration, simply replace with your IP and port of choice.)

appearances of my tailnet appear as `https://tail.net:PORT` and should be replaced with your own tailnet addresses.

The <user> is obviously replacing my user. Input your user, find it with `whoami`.

Images:
Gluetun |qBittorrent | Jellyfin | Sonarr | Radarr | Prowlarr | FlareSolverr

Gluetun runs in a separate container and is imported with 
`include:   -/home/<myuser>/stack/gluetun/docker-compose.yml` 

Jellyfin:
ports:
    -  `127.0.0.1:port:8096/tcp` (Then served over tailnet for remote access. Currently commented out due to the next two lines. Will become the usual again in the near future when I am able to remove the latter 2 lines)
    - `E.E.E.E:port/port/tcp` (Host IP for LAN access [required for access on Roku TV due to my router and Roku's settings not allowing changes to DNS settings])
    - `E.E.E.E:port:8096/tcp` (Part of same as above^)

qBittorrent:
network_mode: "service:gluetun"
depends_on:
  gluetun:
    condition: service_healthy
WEBUI_PORT=port
TORRENTING_PORT=6881 (This is Gluetun's docker port!)
