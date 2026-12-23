# home-lab

GitOps home lab on Kubernetes, managed by Argo CD. Based on a friend's setup
([uncle-tee/home-lab](https://github.com/uncle-tee/home-lab)), adapted for my flat.

## Phase 1 (deployed now)
Cluster basics + smart heating:

| App | Purpose |
|---|---|
| argocd | GitOps: deploys everything under `apps/` from this repo |
| traefik | Ingress / reverse proxy |
| metallb | Gives LoadBalancer services an IP on the home LAN |
| cert-manager | HTTPS certificates (Let's Encrypt) |
| longhorn | Persistent storage |
| metrics-server | `kubectl top` |
| mosquitto | MQTT broker |
| zigbee2mqtt | Talks to Zigbee devices via the SONOFF ZBDongle-E |
| home-assistant | Automations: radiator valves, door/window and humidity sensors |

Later phases (commented out in `gitops/applicationset.yaml`): cloud-native-operator,
external-secret (needs a 1Password service account), grafana-prometheus, immich,
linkwarden, minio-operator, resume.

## Before the first deploy - TODOs
- [ ] `apps/zigbee2mqtt/values.yaml`: dongle path from `ls -l /dev/serial/by-id/`
- [ ] Media server: see `docs/media-server.md` (storage folder, PIA secret)
- [ ] Zigbee2MQTT frontend is a NodePort without login - set `frontend.auth_token` or keep LAN-only

## Bootstrap (single node, Ubuntu laptop awwal-xps-13-9360)
```bash
# 1. Laptop as a server: ignore lid close (drop-in, applies after next reboot;
#    do NOT restart systemd-logind - that kills the desktop session -> black screen),
#    no Wi-Fi power saving, SSH for when the desktop is off
sudo mkdir -p /etc/systemd/logind.conf.d
printf '[Login]\nHandleLidSwitch=ignore\nHandleLidSwitchExternalPower=ignore\nHandleLidSwitchDocked=ignore\n' | sudo tee /etc/systemd/logind.conf.d/lid.conf
sudo sed -i 's/wifi.powersave = 3/wifi.powersave = 2/' /etc/NetworkManager/conf.d/default-wifi-powersave-on.conf
sudo apt install -y openssh-server

# 2. Packages Longhorn needs + git + helm
sudo apt update && sudo apt install -y open-iscsi nfs-common git curl
sudo systemctl enable --now iscsid
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# 3. k3s (without its own Traefik/ServiceLB: this repo brings Traefik + MetalLB)
curl -sfL https://get.k3s.io | sh -s - --disable traefik --disable servicelb --write-kubeconfig-mode 644
mkdir -p ~/.kube && cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
kubectl get nodes   # should show awwal-xps-13-9360 Ready

# 4. Folder for the media server (Longhorn disk gets tagged after Longhorn is up - see step 9b)
sudo mkdir -p /mnt/local-volume/media-server

# 5. Clone this repo
git clone https://github.com/awwal1999/home-lab.git && cd home-lab

# 6. Argo CD (installed once by hand; afterwards it manages itself)
helm dependency build apps/argocd
helm install argocd apps/argocd -n argocd-system --create-namespace

# 7. Private repo: let Argo CD read it (GitHub fine-grained token, read-only "Contents" on home-lab)
kubectl -n argocd-system create secret generic repo-home-lab \
  --from-literal=type=git --from-literal=url=https://github.com/awwal1999/home-lab \
  --from-literal=username=awwal1999 --from-literal=password='<GITHUB_TOKEN>'
kubectl -n argocd-system label secret repo-home-lab argocd.argoproj.io/secret-type=repository

# 8. Media server VPN secret (PIA username p1234567, not email)
kubectl create namespace media-server-apps
kubectl -n media-server-apps create secret generic media-server \
  --from-literal=OPENVPN_USER='<PIA_USER>' --from-literal=OPENVPN_PASSWORD='<PIA_PASSWORD>'

# 9. Hand everything to Argo CD
kubectl apply -f gitops/apps-for-apps.yaml
watch kubectl get applications -n argocd-system   # Ctrl+C to leave

# 9b. Once longhorn is Healthy: tag its disk so volumes can be created
DISK=$(kubectl -n longhorn-system get nodes.longhorn.io awwal-xps-13-9360 -o jsonpath='{.spec.disks}' | grep -o 'default-disk-[a-z0-9]*' | head -1)
kubectl -n longhorn-system patch nodes.longhorn.io awwal-xps-13-9360 --type merge -p "{\"spec\":{\"disks\":{\"$DISK\":{\"tags\":[\"san-disk-1tb\"]}}}}"

# 10. Argo CD UI (LAN): admin password, then port-forward
kubectl -n argocd-system get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
kubectl -n argocd-system port-forward --address 0.0.0.0 svc/argocd-server 8080:80   # open http://192.168.2.145:8080

# 11. When all apps are Healthy: boot without desktop to free ~1 GB RAM
sudo systemctl set-default multi-user.target && sudo reboot
```
Zigbee2MQTT stays in CrashLoop until the dongle is plugged in and its path is set in
`apps/zigbee2mqtt/values.yaml` - that's expected.

## Rules
- No secrets in git. `.env` files are ignored; real secrets go through External Secrets.
