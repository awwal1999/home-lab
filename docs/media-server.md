# Media server setup

Jellyfin, Jellyseerr, Radarr, Prowlarr, Bazarr and NZBGet. NZBGet runs in the same pod
as Gluetun, so all NZBGet traffic leaves through the PIA VPN. If the VPN drops,
Gluetun's firewall blocks NZBGet instead of falling back to the normal connection.

Radarr, Prowlarr and Bazarr are NOT behind the VPN. They only talk to indexers and
subtitle sites.

## 1. Storage (once, on the Ubuntu PC)
```bash
sudo mkdir -p /mnt/local-volume/media-server
hostname   # put this in apps/media-server/templates/media-server-pv.yaml
```
The volume is 120Gi (laptop SSD has ~190 GB free). Raise `capacity.storage` in the PV if the disk allows.

## 2. PIA credentials (never commit these)
Gluetun needs your PIA login (the `p1234567` username, not your email):
```bash
kubectl create namespace media-server-apps
kubectl -n media-server-apps create secret generic media-server \
  --from-literal=OPENVPN_USER='p1234567' \
  --from-literal=OPENVPN_PASSWORD='your-pia-password'
```
Later this can move to External Secrets + 1Password like the other apps.

## 3. Check the VPN works
```bash
kubectl -n media-server-apps logs deploy/vpn-tunnel -c gluetun | grep -i "public ip"
```
The IP shown must be a PIA (Berlin) address, not your home IP.

## 4. Access
- Jellyfin: https://movies.lawalakanbi.com (LAN NodePort 30000)
- Jellyseerr: https://movie-request.lawalakanbi.com
- Radarr on the LAN: NodePort 30001

## Troubleshooting the VPN
- Gluetun connects to PIA Frankfurt over **TCP 443** (other ports/regions time out from this line).
- If logs show `connect ... timed out` / `Host is unreachable` to old IPs, the built-in PIA
  server list is stale. Refresh it once outside the VPN, then restart the vpn-tunnel deployment:
```bash
kubectl -n media-server-apps run gluetun-update-servers --rm -i --restart=Never \
  --image=qmcgaw/gluetun:v3.41.3 --overrides='{"spec":{"nodeName":"awwal-xps-13-9360","volumes":[{"name":"g","hostPath":{"path":"/mnt/local-volume/media-server/config/gluetun","type":"DirectoryOrCreate"}}],"containers":[{"name":"gluetun-update-servers","image":"qmcgaw/gluetun:v3.41.3","command":["/gluetun-entrypoint","update","-enduser","-providers","private internet access"],"volumeMounts":[{"name":"g","mountPath":"/gluetun"}]}]}}'
kubectl -n media-server-apps rollout restart deployment media-server-vpn-tunnel
```
