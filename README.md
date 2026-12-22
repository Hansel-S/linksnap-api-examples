# linksnap-api-examples
This is an API project.
Starter code examples for **LinkSnap API** — a fast, lightweight REST API that generates rich link previews (title, description, favicon, Open Graph / Twitter Card image, and site name) from any public URL.

👉 **[Try LinkSnap API on RapidAPI](https://rapidapi.com/HanselS/api/linksnap-api)** (Free tier: 50 requests/month)

## What It Returns

```json
{
 "url": "https://example.com",
  "title": "Example Domain",
  "description": "This domain is for use in illustrative examples.",
  "favicon": "https://example.com/favicon.ico",
  "image": "https://example.com/og-image.png",
  "site_name": "Example"
}
```
## Quick Start

Replace `YOUR_RAPIDAPI_KEY` with your free key from [RapidAPI](https://rapidapi.com/HanselS/api/linksnap-api).

### JavaScript (`fetch`)

```javascript
const targetUrl = "https://example.com";
const apiUrl = `https://linksnap-api.p.rapidapi.com/preview?url=${encodeURIComponent(targetUrl)}`;

async function getLinkPreview() {
  const response = await fetch(apiUrl, {
    method: "GET",
    headers: {
      "x-rapidapi-key": "YOUR_RAPIDAPI_KEY",
      "x-rapidapi-host": "linksnap-api.p.rapidapi.com"
    }
  });
  const data = await response.json();
  console.log(data);
}
getLinkPreview();
```

### Python (`requests`)

```python
url = "https://linksnap-api.p.rapidapi.com/preview"
params = {"url": "https://example.com"}
headers = {
    "x-rapidapi-key": "YOUR_RAPIDAPI_KEY",
    "x-rapidapi-host": "linksnap-api.p.rapidapi.com"
}

response = requests.get(url, headers=headers, params=params, timeout=10)
print(response.json())
```
