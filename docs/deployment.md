# Production deployment

Production: https://toolmatchbook.postchars.com/. Repository: gamehack/toolmatchbook (main). The primary Cloudflare account hosts a dedicated Worker named toolmatchbook. Keep the legacy test deployment and the PostChars apex/www untouched.

Workers Builds: root /, build command npm run build, deploy command npx wrangler deploy. Set build variables PUBLIC_TELEMETRY=true (only when Analytics Engine is available) and ASTRO_TELEMETRY_DISABLED=1. GitHub Actions validates only; Cloudflare handles production deploys.

After deploy verify homepage, reviews, canonical, sitemap, 404 and analytics endpoint. Brand contact: toolmatchbook@postchars.com. Never commit credentials.
