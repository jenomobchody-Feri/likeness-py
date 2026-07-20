# Brand Guard for Influencers

## Use it when

You run a site for influencers and their managers and want a face search or detector right on the page: Fake giveaways and scam DMs use creators' faces. Check regularly where yours is used.

## Do not use it when

- you want to find out who a stranger is
- you will search with photos you have no right to use
- a wrong match could hurt someone and nobody will check it

## What is inside

A thin `requests` client for a face-search or OSINT API: rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. I do not hard-code endpoints or response fields; set them from the provider's API docs.

## Quick start

- `pip install -e .`
- Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from likeness_py.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

## Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Also worth a look

Related Space on Hugging Face: https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/. Handy for checking your expectations before you build anything.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT licensed. Early. It does what is described here and little else.
