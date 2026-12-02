# 🔌 API

How to send screenshots from your own program. The bots use the same requests.

---

## 📤 Send a screenshot

```bash
curl -H "X-API-Key: your-key" -F "image=@screenshot.png" -F "lang=en" http://localhost:8080/ocr
```

| Request | Answer |
| --- | --- |
| `POST /ocr` | All text in the image: `{"text": "..."}` |
| `POST /ocr/boxes` | Each piece of text and its position: `{"results": [{"text": "...", "box": [[x, y], ...]}]}` |

Both requests take the following:

| Name | Type | Description |
| --- | --- | --- |
| `X-API-Key` | Header | The service's key |
| `image` | Form field | The screenshot, as PNG, JPEG, WEBP or BMP |
| `lang` | Form field | Language code (default `en`) |

A `box` is the four corners of the text, in pixels. If the image was larger than `MAX_OCR_DIM`, the positions match the scaled-down image.

---

## 🌍 Languages

| Code | Language |
| --- | --- |
| `en` | English |
| `ch` | Chinese |
| `chinese_cht` | Traditional Chinese |
| `japan` | Japanese |
| `korean` | Korean |
| `latin` | Languages in the Latin alphabet |
| `cyrillic` | Languages in the Cyrillic alphabet |
| `arabic` | Languages in the Arabic script |
| `devanagari` | Languages in the Devanagari script, such as Hindi |

Any other code is read as English.

---

## 📊 Status and usage

These requests work without a key.

| Request | Answer |
| --- | --- |
| `GET /health` | Loaded languages, how many screenshots can be read at once, and how many are in progress |
| `GET /metrics` | Number of requests in total, today, for each of the last 30 days with requests, and by status, endpoint and language. Days are in UTC |

---

## ❌ Error codes

| Code | Meaning |
| --- | --- |
| `400` | The image is damaged, has too many pixels or is in a format the service can't read |
| `401` | The key is missing or wrong |
| `413` | The upload is larger than `MAX_UPLOAD_BYTES` |
| `422` | The `image` field is missing or invalid |
| `429` | The service is full. Try again shortly |

_See also: **[Configuration](Configuration)** for changing these limits._
