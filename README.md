# RUN INTO 2027

Single-page website for the **RUN INTO 2027 New Year Fitness Marathon**, 1 January 2027, Uttarkashi, Uttarakhand.

Plain HTML, CSS and JavaScript. No build step, no dependencies.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole website |
| `vercel.json` | Vercel settings (clean URLs, basic headers, image caching) |
| `assets/` | Photos, T-shirt and medal images, UPI QR |

## Editing event details

Everything editable is in the `CONFIG` block near the bottom of `index.html`:

- `event.dateISO`: countdown target
- `info`: venue, reporting time, categories
- `categoryOptions`: options in the registration form
- `payment`: fee, UPI ID, QR image path, WhatsApp number (digits with country code, e.g. `919876543210`)
- `contact`: phone, email, WhatsApp
- `images`: paths to photos in `assets/`, for example `"assets/hero.jpg"`
- `faqs`: questions and answers
- `submitEndpoint`: leave empty. Registrations are **not stored anywhere** until a Google Sheets script or Supabase URL is added here.

Values written like `[FEE]` are placeholders. The payment page shows a demo warning until they are replaced.

## Deploying on Vercel

1. Push this repository to GitHub.
2. On vercel.com choose **Add New → Project** and import the repository.
3. Framework preset: **Other**. Leave build command and output directory empty.
4. Click **Deploy**.

Every push to the main branch redeploys the site automatically.
