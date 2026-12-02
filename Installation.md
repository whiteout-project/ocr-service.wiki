# 📦 Installation

You need a machine with Git and Docker, including Docker Compose. The published image works on both amd64 and arm64 machines.

Download the service and create your settings file:

```bash
git clone https://github.com/whiteout-project/ocr-service.git
cd ocr-service
cp .env.example .env
```

Then follow one of the two guides below.

---

## 🏠 On your own network

For bots on the same network as the service.

1. **▶️ Start the service:**

   ```bash
   docker compose up -d --build
   ```

   The first start takes longer, because it downloads the OCR models for every language.

2. **✅ Check that it works:**

   ```bash
   curl http://localhost:8080/health
   ```

   A working service answers with `"ok":true`.

Your service address is `http://` followed by the machine's IP address and `:8080`, for example `http://192.168.1.10:8080`. See [Security](Security) to limit who can reach it.

---

## ☁️ On the internet

For bots anywhere else. You need a domain on Cloudflare. A Cloudflare Tunnel gives the service an HTTPS address.

1. **🚇 Create a tunnel** in the Cloudflare dashboard. Give it a hostname, and set the service it points to as `http://ocr:8080`.
2. **🔑 Add the tunnel token** to `.env`, after `CLOUDFLARE_TUNNEL_TOKEN=`.
3. **▶️ Start the service** as root:

   ```bash
   ./start-prod.sh
   ```

4. **✅ Check that it works** by opening `https://` followed by your hostname and `/health`. A working service answers with `"ok":true`.

---

## 🤖 Connect your bots

In each bot, run `/settings`, open **Maintenance**, press **External OCR Service** and save your service address.

You can also set these environment variables on the bot. An address saved in the menu takes priority over `OCR_REMOTE_URL`.

| Variable | Description |
| --- | --- |
| `OCR_REMOTE_URL` | Address of the service |
| `OCR_REMOTE_TOKEN` | The key for your service, if you [set your own](Security) |
| `OCR_REMOTE_TIMEOUT` | How many seconds to wait for an answer (default `60`) |

---

## ⬆️ Updating

**On your own network:**

```bash
git pull
docker compose up -d --build
```

**On the internet:** the service updates itself. Watchtower, a second container, checks for a new version every 5 minutes and restarts the service when it finds one.

Watchtower has full control over Docker on the machine, which is the same as root access. If you prefer to update by hand, remove the `watchtower` section from `docker-compose.prod.yml`, run `docker rm -f watchtower`, and use this to update:

```bash
./update-prod.sh
```

To stay on one version, set its number in `.env`:

```
OCR_IMAGE=ghcr.io/whiteout-project/ocr-service:1.0.2
```

---

## 🧪 Without Docker

For development. You need Python 3.11 or newer. Each language's OCR model is downloaded the first time it is used.

```bash
pip install -r requirements.txt
python app.py
```

_See also: **[Configuration](Configuration)** for all settings, and **[Common Issues](Common-Issues)** if something goes wrong._
