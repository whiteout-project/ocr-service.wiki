# ⚠️ Common Issues

Two logs help you find the problem:

| Log | Where |
| --- | --- |
| Service | Run `docker logs ocr-service` |
| Bot | `log/bot.txt` in the bot's folder |

---

## 🤖 In the bot

**"`Could not reach External OCR Service`" when the bot starts**
* Open the service address followed by `/health` in a browser.
* If it opens, check the address in **Maintenance**, **External OCR Service**, and any firewall between the bot and the service.
* If it fails, run `docker ps` to check that the service is running.

**"`External OCR /ocr HTTP 401; using local OCR.`"**
* The bot and the service have different keys. Set the same `OCR_REMOTE_TOKEN` on both.
* The bot still reports the service as connected when it starts, because that check works without a key.

**"`HTTP 413`" in the same message**
* The screenshot is larger than the limit. Raise `MAX_UPLOAD_BYTES` in `.env`.

**"`HTTP 429`" in the same message**
* The service is full. If it happens often, follow the [speed tips](Configuration#-speed) or use a faster machine.
* You can also raise `OCR_MAX_QUEUE`. Bots then wait longer for an answer.

**"`External OCR /ocr failed (); using local OCR.`"**
* The service took longer than the bot waits, which is 60 seconds by default. Follow the [speed tips](Configuration#-speed), or raise `OCR_REMOTE_TIMEOUT` on the bot.

---

## 🖥️ In the service

**"`ERROR: .env is missing.`"**
* Run `cp .env.example .env` and add your tunnel token.

**"`set OCR_IMAGE in .env`"**
* Your `.env` has no `OCR_IMAGE` line. Add `OCR_IMAGE=ghcr.io/whiteout-project/ocr-service:latest`.

**The service restarts when several languages are in use**
* It may have reached its memory limit. Raise `mem_limit` in the compose file you use (see [Memory](Configuration#-memory)).

**Watchtower keeps restarting with "`client version 1.25 is too old`"**
* Run `git pull` and `./start-prod.sh` to get the current `docker-compose.prod.yml`.

**`/metrics` shows `"enabled":false`**
* Counting is turned off or its file is unreadable. Set `USAGE_DB_PATH=db/usage.sqlite` in `.env`, start the service again and check its log for `usage`.

---

Still stuck? Join [our discord server](https://discord.gg/apYByj6K2m) and include the lines from the log.
