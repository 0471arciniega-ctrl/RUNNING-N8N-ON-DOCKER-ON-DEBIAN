# Running n8n on Docker on Debian

How I self-host [n8n](https://n8n.io) (workflow automation) on my own Debian server with Docker,
and publish it on my own domain through a **Cloudflare Tunnel**, so no router ports are opened.

```
Internet ──> Cloudflare (DNS + HTTPS) ──> cloudflared (tunnel) ──> n8n container :5678
```

## What you need
- A Debian 12 machine (an old PC works) connected to the internet.
- A domain whose DNS is on Cloudflare (free plan is enough).
- Docker Engine + the Compose plugin.

## 1. Install Docker on Debian
```bash
sudo apt update && sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/debian $(. /etc/os-release && echo $VERSION_CODENAME) stable" \
| sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update && sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo usermod -aG docker $USER   # log out and back in afterwards
```

## 2. Create the Cloudflare Tunnel
1. Cloudflare dashboard > **Zero Trust > Networks > Tunnels > Create a tunnel** (type *Cloudflared*).
2. Copy the **token** from the install command.
3. Add a **Public hostname**: `n8n.yourdomain.com` → service `http://localhost:5678`.

## 3. Configure and start
```bash
git clone https://github.com/0471arciniega-ctrl/RUNNING-N8N-ON-DOCKER-ON-DEBIAN.git
cd RUNNING-N8N-ON-DOCKER-ON-DEBIAN
cp .env.example .env
openssl rand -hex 32        # paste as N8N_ENCRYPTION_KEY
nano .env                   # set N8N_DOMAIN and CLOUDFLARE_TUNNEL_TOKEN
docker compose up -d
```
Open `https://n8n.yourdomain.com` and create the owner account.

## 4. Everyday commands
| Task | Command |
|---|---|
| See status | `docker compose ps` |
| Follow logs | `docker compose logs -f n8n` |
| Update n8n | `docker compose pull && docker compose up -d` |
| Back up workflows + credentials | `docker run --rm -v running-n8n-on-docker-on-debian_n8n_data:/data -v $PWD/backups:/b alpine tar czf /b/n8n-$(date +%F).tgz -C /data .` |

## Troubleshooting
- **Webhooks show `localhost` URLs** → `WEBHOOK_URL` must be your public https address.
- **"Credentials could not be decrypted"** → the `N8N_ENCRYPTION_KEY` changed; restore the old one.
- **Tunnel shows "Down"** → `docker compose logs cloudflared`; check the token.
- **Port 5678 already in use** → another n8n is running: `docker ps`.

## Security notes
- n8n is bound to `127.0.0.1`, so it is only reachable through the tunnel.
- Keep `.env` out of Git (already in `.gitignore`).
- For extra protection, put the hostname behind a Cloudflare Access policy (email login).
