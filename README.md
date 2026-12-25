# Instagram Reels Downloader API

A small serverless API that accepts a public Instagram Reel URL and returns the result from `@jerrycoder/instagram-api`.

## Deploy to Vercel

1. Push this project to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import the GitHub repository containing this project (or set the project root to `insta-api` if it is inside a larger repository).
3. Click **Deploy**. Vercel detects the `api/instagram.js` serverless function automatically.

## Usage

Send a GET request with the Reel URL URL-encoded as the `url` query parameter:

```bash
curl --get 'https://YOUR-VERCEL-DOMAIN.vercel.app/api/instagram' \
  --data-urlencode 'url=https://www.instagram.com/reel/REEL_ID/'
```

Example successful response (the exact data shape is determined by the upstream package):

```json
{
  "success": true,
  "data": {
    "url": "https://example.com/direct-video.mp4"
  }
}
```

Errors are returned as JSON, for example:

```json
{
  "success": false,
  "error": "URL required"
}
```

## Disclaimer

This is an unofficial API that relies on an unofficial third-party package and may stop working if Instagram changes its service. Use only for public content that you are authorized to access, and only for personal or educational purposes. Automated downloading may violate Instagram's Terms of Service or applicable law. You are responsible for complying with all terms, laws, and rights. This project does not use session cookies or support login/private content.
#curl --get 'https://instagram-reels-downloader-api.vercel.app/api/instagram' \
  --data-urlencode 'url=https://www.instagram.com/reel/DaUtO-8Tnkz/?cnvx=MW96dWVyNDZ4cDlpbA=='##