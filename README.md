# Rebuild & Build: two-year training plans

Standalone static site hosted with Vercel. One page, four plans (switch in Settings):

- **Back-safe**: Calm → Restart → Rebuild, then six 16-week cycles of Strength base, Hypertrophy and Athletic power. Daily back and leg check-ins drive green/amber/red guidance, a back- and side-extension ladder rebuilds the strained muscles, and barbell back squats, barbell RDLs and running sprints unlock only after the barbell gate on the Back care tab (the first 6 barbell sessions are always a gentle intro). No deadlifts.
- **Build (2-year)**: the same two-year structure for any healthy adult, without the back-care work: a Start phase to learn the lifts, a 6-week Foundation, then the same six cycles built on the back squat, bench press, RDL from the rack, overhead press and pull-ups, with sprints, jumps, bounds, throws and a progressive core plan. Five main days plus an optional sixth. No deadlifts.
- **Build + Neck care**: the Build plan for people with long-lasting neck pain. Adds a daily 10-minute Neck Care routine (chin tucks, range of motion, upper-back mobility, stretches), a daily neck check-in that drives green/amber/red guidance, a six-step neck strength ladder, a neck setup cue on every lift that can load the neck, and automatic amber-day swaps (machines instead of a bar on the shoulders, supported pressing instead of the barbell overhead press, no hanging, sprints or jumps).
- **Knee to marathon**: for patellar (or quadriceps) tendon pain, about a year from a sore knee to a full marathon. Settle (2 weeks of isometric holds, hip and calf work, cycling), Strength (6 weeks of heavy slow resistance), Spring (4 weeks of hops, skips and walk-runs), Run base (8 weeks), Build (10 weeks, ending with a half marathon) and Marathon (18 weeks, long runs up to 32 km, a 3-week taper and race day), then Maintain. A daily knee check-in drives green/amber/red guidance with per-exercise swaps, and gates at the end of Settle, Strength and Spring decide when to move on; "Not yet: repeat the last week" re-runs that week and moves everything after it.

Flexible scheduling on every plan:

- **Pick any session**: from Rebuild/Foundation onwards, the Today tab shows the week's seven sessions (rest day included) as cards. Pick any one for the day; finished ones grey out. Turn it off in Settings for the fixed weekday order.
- **Training days this week**: on the Today tab, choose how many days you can train (and which ones), at the start of the week or midway. What is left of the week is combined to fit, and the sheet shows every muscle group next to a full week. Finished sessions never change, and finishing one never reshuffles the next. The week after goes back to the full plan unless you pick "N days too".
  - Back-safe, Build and Build + Neck: the heavier sessions lead a day each and the smaller ones are folded into the day they suit best. Main lifts, the back-extension ladder, the barbell gate, deload sets and amber-day swaps all still apply, with one hinge a day and about 45 to 80 minutes a session. Sprints stay on their own day, or are left out.
  - Knee to marathon: built from the plan's spacing rules instead. Easy cardio gives way first, strength may follow an easy run (never the day before the long run), two runs are never joined, no distance is added, and heavy slow legs, hops and walk-runs keep a day between them. If the days left can't hold those gaps, a session is left out and the page says why. Gate days keep their place and race week stays as written.
- **The day you did it**: every session has an editable "Done on" date, and moving it takes its sets, notes and check-in along. If an earlier session was never marked complete, the Today tab offers to file it on its own day in one tap, and "Mark complete" asks which day it was, so today stays free for the next session. A day can hold two sessions.
- **Skip a day**: "Skip today" (or the banner for a day with nothing marked) first uses up the week's rest day, so the other sessions stay in the week and the next week still starts on time. Only when the rest day is already taken (or in the fixed-order phases) does it push the session and the rest of the plan back one day.
- **Travel days**: mark a trip (Today tab or Settings). The plan pauses for those days and resumes where you left off the day after; block end dates move with it. Each travel day has a no-gym session for a pull-up bar, dip bar and bands, rotating upper body, legs and core, Cindy (20-minute AMRAP) and rest; you can pick a different one for any day. The knee plan rotates knee strength and a run or walk instead.

All plans rotate accessories and progress core and athletic work from cycle to cycle, deload in the last week of every block, and re-test benchmarks at the end of each cycle.

Workout progress, notes, and profile settings are saved in the current browser using local storage, with a separate log for each plan. By default nothing leaves the device. If you turn on **Sync across devices** in Settings, the page makes a random 20-character sync code and stores the log in the site’s Redis database under a hash of that code, with no name, email or account. Open the sync link (or enter the code) on another device to use the same log there; logs are merged day by day and the most recently edited version of each day is kept. A tab still running an older version of the page can't wipe second sessions or short weeks (see `cv` in `api/sync.js`). Anyone with the code or link can see and change that log, so share it only with your own devices. The page loads its typefaces from Google Fonts.

## Sync setup

Sync runs through one serverless function, `api/sync.js`, with no build step and no dependencies.

1. In the Vercel project, add the Upstash Redis integration (Storage → Upstash → Redis). It provides either `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` or `KV_REST_API_URL` and `KV_REST_API_TOKEN`; either pair works.
2. Redeploy. Until both variables are set, the page keeps working and saves on the device only; Settings shows sync as paused.

Local testing: `node tools/dev-server.js` (optional port, default 8765) serves the page and the sync function. Without Upstash variables it uses an in-memory store that is cleared when the server stops. `http://localhost:8765` and `http://127.0.0.1:8765` keep separate browser storage, so they work as two devices.

General guidance only, not medical advice.
