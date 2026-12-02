# 🔐 Security

## 🔑 Use your own key

Bots send a key with every screenshot. The default key is in the bots' source code, so anyone can use it. To accept only your own bots, set a private key:

1. Set `OCR_REMOTE_TOKEN` in the service's `.env` to a long random value.
2. Start the service again (see [Configuration](Configuration)).
3. Set the environment variable `OCR_REMOTE_TOKEN` to the same value on each bot, and restart the bot.

---

## 🏠 On your own network

Limit the service to one network address. In `docker-compose.yml`, put the machine's local IP address in front of the port:

```yaml
ports:
  - "192.168.1.10:8080:8080"
```

Use `127.0.0.1` if your bots run directly on the same machine.

---

## ☁️ On the internet

Use the Cloudflare Tunnel from the [Installation](Installation) page. It encrypts the connection and keeps port 8080 closed.

Two pages open without a key:

| Page | What it shows |
| --- | --- |
| `/health` | Whether the service is running and how busy it is. Keep it open, because bots check it when they start |
| `/metrics` | How many requests the service received, by day, result and language |

To hide `/metrics`, add a custom rule to your domain in the Cloudflare dashboard. Set its action to **Block** and use this expression with your own hostname:

```
(http.host eq "ocr.example.com" and http.request.uri.path contains "/metrics")
```

---

## 🛡️ Built-in limits

The service limits the size of uploads, the dimensions and formats of images, the languages it loads and the number of screenshots waiting. Its container runs as a regular user with memory and process limits.
