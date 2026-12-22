# ADSPY — Marketing Intelligence Lab

A dark, responsive competitor-creative research MVP.

## Features
- Email/password sign-up and sign-in with Supabase Auth
- Private competitor watchlist
- Creative vault for ad hooks, copy, formats and source URLs
- Rule-based creative category classification
- Explainable hook, offer, CTA and relevance scores
- JSON and CSV exports
- Research Q&A based on the user's saved sample
- Row-level security on user-owned records

## Deploy
This is a static single-page app. Connect this repository to Netlify and set the publish directory to `/` (repository root). No build command is required.

## Configuration
Supabase project URL and publishable key are currently configured in `index.html`. These are browser-safe public credentials. Never place a Supabase service-role key or other secret in frontend code.

## Important limitations
- Competitor ads are manually entered; automated Meta/Google ad collection is not implemented.
- Performance Room is a placeholder until an authorised Meta Marketing API integration is configured.
- Creative scores are transparent heuristics, not ROAS, conversion or profitability predictions.
- AI Analyst uses local deterministic summaries; no paid model API is called.
