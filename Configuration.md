# ⚙️ Configuration

To change a setting, edit `.env` and start the service again:

| Setup | Command |
| --- | --- |
| On your own network | `docker compose up -d` |
| On the internet | `./start-prod.sh` |

---

## 📋 Settings

| Setting | Default | Description |
| --- | --- | --- |
| `OCR_REMOTE_TOKEN` | the shared key | The key bots must send. See [Security](Security) |
| `OCR_NUM_THREADS` | `0` | Processor threads used for each screenshot. `0` uses all cores and reads one screenshot at a time |
| `OCR_MAX_QUEUE` | `16` | How many screenshots can be waiting or in progress at once |
| `MAX_OCR_DIM` | `1600` | Larger screenshots are scaled down until their longest side is this many pixels |
| `MAX_UPLOAD_BYTES` | `15728640` | Largest upload accepted, in bytes (15 MB) |
| `USAGE_DB_PATH` | `db/usage.sqlite` | Where usage counts are stored. Leave it empty to turn counting off |
| `OCR_IMAGE` | `ghcr.io/whiteout-project/ocr-service:latest` | Image to run (internet setup) |
| `CLOUDFLARE_TUNNEL_TOKEN` | empty | Your tunnel's token (internet setup) |
| `PORT` | `8080` | Port to use when running [without Docker](Installation) |

---

## 🚀 Speed

Speed depends mostly on the processor. For a busy service, use a machine with at least 4 cores and set `OCR_NUM_THREADS=2`.

The service divides your number of cores by `OCR_NUM_THREADS` to decide how many screenshots to read at the same time. With 8 cores and `OCR_NUM_THREADS=2`, it reads 4 at once.

---

## 🧠 Memory

Each language takes about 250 MB. A language is loaded the first time a bot uses it and stays loaded until the service restarts.

The `mem_limit` line sets the most memory the service may use. It is 3 GB in `docker-compose.yml` and 6 GB in `docker-compose.prod.yml`.

---

## 🖥️ Several machines

To share the work between machines, set up the internet version on each one with the same tunnel token. Cloudflare spreads the screenshots across them.

A Cloudflare Load Balancer can also send more work to your faster machines.

_See also: **[Installation](Installation)** for setting up the service._
