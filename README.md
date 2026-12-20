# Dropday

Temporary image hosting and CSV-to-endpoint delivery built with Next.js and Vercel Blob.

## Features
- Upload images individually or as a ZIP archive.
- Create temporary public image links with configurable 10–15 day expiry.
- Deliver CSV/Excel rows as JSON to an HTTPS endpoint using POST or PUT.
- Optional destination authentication header.
- No account system and no retained spreadsheet payloads.
- Daily cleanup of expired image blobs through Vercel Cron.

## Local setup
1. Install Node.js 20 or later.
2. Run `npm install`.
3. Copy `.env.example` to `.env.local` and set the environment variables.
4. Run `npm run dev`.

## Environment variables
- `BLOB_READ_WRITE_TOKEN`: Vercel Blob read/write token.
- `CRON_SECRET`: long random secret used to authorize scheduled cleanup.

## Upload limits
- Up to 100 images per upload.
- 4 MB per image and 40 MB total.
- Expiry between 10 and 15 days.
- Spreadsheet delivery accepts up to 500 rows.

Deploy on Vercel with Blob storage enabled and both environment variables configured. Never commit real secrets or `.env.local`.
