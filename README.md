# ADSPY — Marketing Intelligence Lab

A dark, responsive competitor-creative research MVP.

## Features
- Email/password sign-up and sign-in with Supabase Auth
- Private competitor watchlist
- Creative vault for ad hooks, copy, formats and source URLs
- Rule-based creative category classification
- Explainable hook, offer, CTA and relevance scores
- JSON and CSV exports
- Meta Ads Manager CSV import for ad-level campaign performance
- Supabase Edge Function for authenticated Meta Marketing API Insights sync (`ads_read`)
- Meta Ad Library CSV import for competitor creatives
- Research Q&A based on the user's saved sample
- Row-level security on user-owned records

## Deploy
This is a static single-page app. Connect this repository to Netlify and set the publish directory to `/` (repository root). No build command is required.

## Configuration
Supabase project URL and publishable key are currently configured in `index.html`. These are browser-safe public credentials. Never place a Supabase service-role key or other secret in frontend code.

## Meta connection setup
1. Create a Meta developer app at https://developers.facebook.com/apps/ and configure Facebook Login.
2. In Supabase Dashboard → Authentication → Providers, enable Facebook and enter the Meta App ID and App Secret.
3. Add this OAuth callback URL to the Meta app: `https://rskblwbcgawqtrjxrxrr.supabase.co/auth/v1/callback`.
4. Ensure the app requests `ads_read`. Meta may require App Review / Advanced Access and business verification before production use.
5. Sign in to ADSPY, open Performance Room, connect Facebook Ads, choose an ad account and sync.

The Edge Function validates the ADSPY user's JWT, uses the temporary Facebook provider token for the request, and writes metrics through the user's RLS-scoped session. It does not store the Meta access token.

## Important limitations
- Competitor ads can be imported from a Meta Ad Library CSV export. There is no automated general-purpose scraper in this build.
- Meta's official Ad Library API does not return ordinary commercial ads that had no EU delivery; for India-only commercial ads, it is therefore not a general competitor-ad feed. The API is primarily available for political/issue ads and ads delivered in the EU/UK/Brazil. See https://developers.facebook.com/docs/graph-api/reference/ads_archive/.
- Performance Room is a placeholder until an authorised Meta Marketing API integration is configured.
- Creative scores are transparent heuristics, not ROAS, conversion or profitability predictions.
- AI Analyst uses local deterministic summaries; no paid model API is called.
