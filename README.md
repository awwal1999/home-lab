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
linkwarden, minio-operator, resume, media-server.

## Before the first deploy - TODOs
- [ ] Domain: all hosts use `*.lawalakanbi.de` - change if I pick another domain
- [ ] `apps/metallb/values.yaml` + `apps/traefik/values.yaml`: IP range of MY LAN
      (placeholder `192.168.178.x` = FritzBox default), outside the router's DHCP range
- [ ] `apps/cert-manager/templates/letsencrpt-staging.yaml`: my email
- [ ] `apps/zigbee2mqtt/values.yaml`: dongle path from `ls -l /dev/serial/by-id/`
- [ ] Zigbee2MQTT frontend is a NodePort without login - set `frontend.auth_token` or keep LAN-only

## Bootstrap (single node, Ubuntu)
```bash
curl -sfL https://get.k3s.io | sh -s - --disable traefik --disable servicelb
# install Argo CD once by hand, then let it manage itself + everything else
helm dependency build apps/argocd
helm install argocd apps/argocd -n argocd-system --create-namespace
kubectl apply -f gitops/apps-for-apps.yaml
```

## Rules
- No secrets in git. `.env` files are ignored; real secrets go through External Secrets.
