# Karty bez cenzury — Online v1.0

Mobile-first Czech multiplayer party-game web app. Each player joins from their own phone using a room code.

## Required Supabase step
The first SQL script created the base tables. Now run `upgrade_v1.sql` in Supabase SQL Editor. It adds the v1 game phases and secure RPC functions used by the app.

Then enable anonymous sign-ins:
1. Open Supabase Dashboard → Authentication → Sign In / Providers (the label may be Sign-in methods).
2. Enable **Anonymous Sign-Ins** and save.

The app is already configured with the project URL and the publishable key supplied in chat. Publishable keys are intended for client apps. Never put a secret/service-role key in the browser.

## Hosting
Upload `index.html` to a static web host such as Netlify, Cloudflare Pages, or GitHub Pages. No build step is required. Players need internet access.

## Included
- Private six-character room codes; up to 8 players
- Anonymous sign-in (no email/password)
- Lobby, host controls and 5/8/10/15 round options
- Original Czech black prompts and white answer cards
- Judge rotation, anonymous submissions, judging and scoring
- Final scoreboard, reconnect polling and local hand persistence

## Limitations to know
This is a complete playable v1 implementation, but it has not been live-tested against the supplied Supabase project or on multiple real phones. Run the SQL upgrade and enable anonymous sign-ins first. A round can stall if a player disconnects before submitting; the current version does not yet include a timeout/skip-player control. Anonymous identity is tied to the browser session; the room join RPC safely reuses an existing membership for that same browser identity.
