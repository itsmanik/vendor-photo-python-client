# Wedding Vendor Check

![stack](https://img.shields.io/badge/stack-Python%20API%20client-blue) ![license](https://img.shields.io/badge/license-MIT-green)

Fake vendors copy portfolios. Check before you pay a deposit. This repo is a Python API client for couples hiring vendors, with the ai and deepfake detector widget on the page.

> Written for a real page, kept deliberately small.

## Setup

- `pip install -e .`
- Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from vendor_photo_python_client.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

## The embed code

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

A thin `requests` client for a face-search or OSINT API: rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. I do not hard-code endpoints or response fields; set them from the provider's API docs.

## Good to know

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

Ask for references and a contract.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- Async client
- Result export to CSV
- Typed response models

## See also

Demo: https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/ (Hugging Face Space, runs in the browser).

## License

MIT
