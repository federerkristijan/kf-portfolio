## Hetzner server connection

1. migration agents to opt/agent-companion-api
2. connect server to supabase DB
3. test the connection agents-android app

## Agents features

1. Read and answer gmail
2. extend chat visualisation - find an online open-source library
3. VIsualisation of reminders and google calendar
4. Alarm - add a music file, play first 8 seconds
5. Mood tracker - check with the user every day evening at 20h, a simple smiley face based mood questionnaire (5-6 different moods)
6. Priority setter - based on the schedule and appointments, what to do first
7. create iOS App


## Security pipeline

1. test CodeqQL, why it is failing
2. strict prompts and python blocks against prompt injections

## Blog formatting

1. Add tags to the "github repositories as supply-chain entry points" post (currently has none)

## Dependencies & security

1. Upgrade Node to 24 LTS (or >=22.13) — eslint 10 requires `^20.19.0 || ^22.13.0 || >=24`, local v22.12.0 throws EBADENGINE. Also brings npm 11, which stops stripping `libc` metadata from the lockfile
2. Upgrade Next.js from 16.4.2 — 7 moderate advisories, production-facing; `next build` prints its own upgrade nudge
3. Upgrade nodemailer from 10.0.6 — 3 moderate addressparser advisories; runs the contact form
4. Upgrade framer-motion to ^12 — v11.13.1 declares `peerOptional react@^18.0.0` against React 19, which forces `--legacy-peer-deps` on every install
5. Refresh the stale `brace-expansion` override in `package.json` — `>5.0.7` no longer covers the advisory range (extends to 5.0.11)
6. Check CI for Alpine/musl images (lockfile lost `libc` filtering) and for any `npm ci --omit=dev` (`@types/react` is now marked dev-only)
7. Consider committing an `.npmrc` with `legacy-peer-deps=true` so dev and CI resolve identically — can be dropped once item 4 lands
