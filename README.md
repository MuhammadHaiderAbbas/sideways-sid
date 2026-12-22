# Sideways Sid ($SIDEWAYS)

One-page website for Sideways Sid, a Solana meme coin about a crab who never goes up and never goes down. He just walks sideways.

Live site: https://muhammadhaiderabbas.github.io/sideways-sid/

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site: HTML, CSS, the illustrated beach scene (inline SVG) and a small script |
| `favicon.svg` | Browser tab icon |
| `og.png` | 1200×630 link-preview image used when the site is shared on X or Telegram |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Live settings (Supabase)

The site reads its launch settings from the `public.sid_site_config` table in Supabase, so the contract address and links can change without a new commit. The site uses the project's publishable key, which is public and read-only.

| Column | Shown on the site as |
|---|---|
| `ca` | Contract address in the hero, plus the Copy button. The Buy buttons link to `https://pump.fun/coin/<ca>` |
| `pump_url` | Optional override for the Buy buttons (must be an `https://pump.fun` link) |
| `x_url` | X buttons and footer link (must be an `https://x.com` or `https://twitter.com` link) |
| `telegram_url` | Telegram buttons and footer link (must be an `https://t.me` link) |
| `dev_buy_percent` | Creator's launch buy in the tokenomics section |
| `launch_at` | Launch time, shown in each visitor's local time until the contract address is set |
| `status` | `prelaunch`, `live` or `graduated` (for tracking) |

Row-level security lets anyone read this table but not change it. Changes are made with the service role, for example:

```sql
update public.sid_site_config
set ca = '<contract address>', dev_buy_percent = 2, status = 'live'
where id = 1;
```

If Supabase can't be reached, the site falls back to the `CONFIG` values at the top of the script in `index.html`.

The private `public.sid_posts` table holds the content calendar for X and Telegram posts. It has no public access.

## Disclaimer

$SIDEWAYS is a meme coin made for entertainment. It has no intrinsic value, no utility and no expectation of financial return. Nothing here is financial advice.
