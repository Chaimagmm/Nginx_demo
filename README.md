# nginx_demo

Small demo project for learning nginx as a reverse proxy with multiple Node.js backends.

This repo contains:
- `nginx.conf` — a simple nginx configuration with an upstream block that load-balances three Node apps and a TLS server block (self-signed cert used for local testing).
- `docker-compose.yaml` — spins up three identical Node app containers that serve `index.html` on container port 3000 mapped to host ports 3001/3002/3003.
- `server.js`, `index.html`, and an `images/` folder used by the demo apps.
- `nginx_certs/` — self-signed certificate and private key used for local TLS testing (do NOT commit private keys to public repos).

Quick start (requires Docker & Docker Compose)
1. Start the demo backends:

```bash
cd /home/chaima/Desktop/nginx_demo
docker-compose up -d
```

2. Start (or reload) system nginx so it picks up `/etc/nginx/nginx.conf` (you may need sudo):

```bash
sudo systemctl reload nginx
# or start if stopped
sudo systemctl start nginx
```

3. Visit the demo:
- HTTP (redirects to HTTPS): http://localhost:8080
- HTTPS (served by nginx with the self-signed cert): https://localhost:443

Test from the command line:
```bash
curl -vk https://localhost:443/
curl -I http://localhost:8080/
```

Security note
- The private key `nginx_certs/nginx-selfsigned.key` is for local testing only and must NOT be published in a public repository. The repository's `.gitignore` excludes `nginx_certs/*.key` to help prevent accidental commits. If you already committed a key, remove it from history before pushing.

Common troubleshooting
- 502 Bad Gateway: nginx cannot reach the Node upstreams. Ensure the docker containers are running and host ports 3001/3002/3003 are listening.
- TLS errors in browser: your cert is self-signed. Use `mkcert` or a CA-signed cert for a trusted experience.
- Permission errors stopping/starting nginx: use `sudo` or systemctl on systemd-managed systems.

Next steps
- Replace the self-signed cert with a locally trusted one (mkcert) or add HTTP->HTTPS HSTS headers in `nginx.conf`.
- Add health checks and more robust upstream settings to `nginx.conf` if you want to simulate production behavior.

License
This project is provided for learning purposes. Add a LICENSE file if you plan to publish.
