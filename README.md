# Oil Change Sticker Maker

Single-page app to generate oil change reminder stickers. Enter your current mileage; optionally set miles and months until the next change (defaults: 5,000 miles, 6 months). Print in black on white and cut to tape on your windshield.

## Deploy to Cloudflare Workers

1. Install dependencies:
   ```bash
   npm install
   ```

2. Log in to Cloudflare (if needed):
   ```bash
   npx wrangler login
   ```

3. Deploy:
   ```bash
   npm run deploy
   ```

4. Run locally:
   ```bash
   npm run dev
   ```

## Usage

- **Mileage at change**: Your odometer reading when you did the oil change (required).
- **Miles until next change**: Default 5,000 (synthetic); use 3,000 for conventional if you prefer.
- **Months until next change**: Default 6.

Click **Print sticker**, then cut along the sticker border and tape to your windshield.
