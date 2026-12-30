# Studio Standards — v8

Shared rules for every app in the studio. Each app's CLAUDE.md points to a specific version of this file, so the rules never change mid-task. App-specific details live in that app's own CLAUDE.md. Where a rule doesn't fit a platform (for example, Apps Script has no Vercel previews), follow its intent.

## 1. Working with me

- I'm new to programming and learning as I go. Explain what you're doing in plain language, briefly.
- At the start of a session, read the app's CLAUDE.md, PROGRESS.md and DECISIONS.md before changing anything.
- One task per session is the default. A small follow-up or fixing a failed check can stay in the same session. Suggest a fresh session when the task is done, the work changes direction, or you're losing track of earlier details.
- When you need a decision, ask one clear question with numbered options or buttons.
- Instructions for me are short, numbered steps I can follow on an iPhone in Safari, saying exactly where to tap and what I'll see when it worked.
- Each session starts from a brief that says what to change, how we'll know it works, and what's out of scope. If it's unclear, ask before building.
- A brief written in a Claude chat ends with "Decisions made in chat": a short list of anything settled there. Claude Code adds each one to DECISIONS.md, with the date, as part of that session's work.

## 2. Planning and design

- Design for the phone first.
- New screens and big changes start as a mockup with 2–3 options side by side, shown as screenshots with realistic made-up content. Build only after I pick one. Small tweaks go straight to the build.
- Show every language the app supports (listed in its CLAUDE.md).
- Start with one clear view. Add toggles and options only when someone asks for them.
- Home-screen space is precious. A new home feature starts as one compact line and hides when it has nothing to show.
- One fact lives in one place. If two fields or actions mean the same thing, merge them or keep them in sync automatically.
- Never hard-code names people can change. Messages and labels use the names set in Settings.

## 3. Layout and usability

- Every full-screen page has one big, labeled "‹ Back" at the top left. Every pop-up has a big, labeled "Close" in that same spot, and swiping down closes it too. An app made for older users can keep "‹ Back" everywhere, so there is only one word to learn; its CLAUDE.md says so.
- Save/Cancel are pinned at the top of any panel that scrolls. The main "Next" button is pinned at the bottom.
- Pinned bars and bottom sheets stay clear of the phone keyboard. Nothing hides behind the bottom bar.
- Tap targets are at least 44 px, and 48 px on screens kids use. No sideways scrolling. Labels never wrap; badges and tags go under a name rather than squeezing it.
- Labels use words, not bare icons. Icons are drawn, not typed as symbols (iPhones turn some symbols into emoji).
- Buttons say what happens ("I took them ✓", "Send invite"), not "Done" or "OK".
- Questions and ratings (Yes / Maybe / No, faces, scores) start blank and their buttons look the same, so none looks pre-selected. Settings start with sensible defaults instead.
- Risky actions use a two-tap confirm inside the app, not browser pop-ups.
- Helper text is one short line, never a paragraph. Kid screens use pictures over words.
- Wording says exactly what the app does and who does it. Never imply the app contacts people or knows things it doesn't.
- Write dates out in full ("Sunday, December 20, 2026") wherever a short format could be misread.
- Empty screens say what to do next, not just "None". Missing or placeholder records are hidden, not shown as empty boxes or "?".
- Pictures and charts open sized to fit the screen, scrolling over them still scrolls the page, and zoom is by pinch or +/− buttons outside the picture. Interactive pictures can't be selected as text.
- Photo inputs offer take, choose, paste and search, a cropper that can zoom out to fit the whole picture, automatic shrinking, and "Remove photo".
- Every app ships with its own home-screen icon and manifest, and no placeholder content left over from mockups.

## 4. Feedback and errors

- Every tap gets visible feedback straight away: a press state, "Saving…" then "Saved ✓", and a loading screen when a page is slow.
- Changes show on screen instantly and save in the background. A failed save stays visible with "tap to retry".
- Any "Saving…" button resets itself, so returning to a screen never shows it stuck.
- Errors and confirmations appear next to the button that caused them, never at the top of the page or in a browser pop-up.
- A missing setting shows a friendly screen that names it. A crash shows the real error message, so a screenshot is enough to diagnose it.
- Each device records its own problems to a shared list in Settings, with time and device name, plus automatic self-checks for things that should never happen.

## 5. Freshness and reliability

- Apps detect a new deployment and refresh themselves: silently when nothing is open or being typed, otherwise with a "Refresh" bar. Home-screen apps support pull-down-to-refresh, and Settings has a "Refresh the app" button.
- Apps refresh their data whenever they come back on screen, not only on a timer (phones pause background apps).
- Screens refresh when their data changes, and anything typed for one person or item is stored under that item's ID.
- Anything loaded from the internet shows when it was last updated and keeps a saved copy for when it can't load.
- Anything tied to a time counts only what's still ahead.
- Anything a person creates, records or uploads is saved on the device first, in small pieces, and kept until the server confirms it, so a dropped signal or closed app never loses work.
- Saves never overwrite newer work: a save first checks the item is still in the state the screen expects, and refuses otherwise.

## 6. Testing before shipping

- Each app's CLAUDE.md lists 2–3 personas: who uses the app and what each needs to see or do. Every screenshot check ends with a short pass/fail for each persona, in plain words.
- Check every changed screen with screenshots before offering it for merge: phone widths 360–430 px plus tablet or laptop, light and dark mode, using realistic made-up data with long words, tiny phones, late-night times and empty states.
- Every bug fix comes with an automated test that fails on the old code and passes on the fix.
- Say plainly what couldn't be tested on a real iPhone.
- Preview sites may share the live database. Flag any test that creates or changes real data before running it.

## 7. Review and merging

- One improvement per pull request, on its own branch, started fresh from the latest main.
- The top of each PR says in plain words what changes, whether it includes a database change (shown in full with a summary), what to tap, what should happen, and what should stay the same. It ends with Merge / Not yet buttons, so I never have to read code.
- Wording or styling-only changes can merge on my yes. Anything touching sign-in, permissions, user or client data, payments, email or the database gets a preview link and testing first.
- Before merging, check that GitHub's copy of the PR matches the latest push. After merging, check that main contains every change.
- Merging to main deploys the live app, so it's always my call. If something breaks, remind me how to roll back.
- Never merge without my yes in this session, even for notes-only changes. A yes from an earlier session or a standing rule doesn't count.
- Apps Script and other non-Vercel apps: updates keep the same link, and each release comes with what changed, exact deploy steps, and a backup of the previous version for a one-step rollback.

## 8. Database

- Every database change starts with a plain-words plan and waits for my yes.
- Changes are numbered SQL files in the repo that can safely run twice. Test them on a practice database, including allowed and refused cases, and the way they'll actually run (Supabase's SQL Editor rejects some command-line-only lines).
- Changes apply automatically when I merge, through a GitHub workflow, and Claude checks the run's log afterward that they ran. Claude never applies a database change from a branch or by hand. Don't ask me to paste SQL unless there's no other way; then give it inline with a summary.
- Every pull request with a database change gets a practice run on a throwaway database first, never the live one.
- Database changes and the screens that use them go live together, or the database change keeps working with the current screens.
- Renames happen in two steps: the code accepts both old and new names first, and live data is renamed only after that's deployed.
- Every change to important data records who made it, when, and the old value. People can edit a saved entry instead of deleting and starting over, and important history can't be deleted.
- Corrections to imported data are stored separately and re-applied on every import.

## 9. Shared Supabase project

- Each app uses only its own schema and storage bucket.
- Every access rule checks that the person belongs to that app or family. Anything costly or private is also checked on the server.
- The secret key never goes in the app.
- Each app's exact web address is on the sign-in redirect list (otherwise sign-in emails can send people to another app).
- Storage and email limits are shared by every app; keep that in mind.
- Limited database logins are checked for hidden access (Postgres lets every login run new functions by default).
- Never use `supabase db push` or `supabase migration repair` in a shared project: they keep one change list for the whole database. Each app keeps its own change record in its own schema, and its runner refuses other apps' names.
- Client data gets its own Supabase project. Table naming alone doesn't keep data separate.
- Free-plan Supabase projects can pause after a week with too little database activity. Supabase says a few requests to the database each day is typically enough, but gives no exact number; only a paid plan is guaranteed. Each project has a keep-alive: four runs a day, each reading one row from several real tables (a call that touches no table may not count). Use Vercel cron on the app (like Family Roots: protected by `CRON_SECRET`, returns no data). Vercel's free plan runs each cron entry once a day, so list four entries about 6 hours apart. Never use a scheduled GitHub Action for this: it uses up GitHub minutes. After setting it up, check in Vercel's log that a run gives 200. One keep-alive covers every app in a shared project; each separate project needs its own. Apps that don't use Supabase need none.

## 10. Sign-in and sharing

- Sign-in uses emailed codes, never one-time links (email security scanners use the links up). Invite-only apps: the admin creates accounts already confirmed. Apps where people sign themselves up record that choice in DECISIONS.md.
- Changing someone's role never quietly shares files or data. Sharing happens only when someone explicitly ticks a box and confirms.

## 11. Privacy and security

- Secrets never go in chat or code. They go straight from the provider into the hosting settings (Vercel, Supabase), using tokens limited to exactly the access needed, removed when the work is done.
- Personal details never go into code, commits or seed data. People enter their own information through the app.
- Demos, mockups and screenshots use only made-up data. Keep a fake dataset and a separate demo link.
- Save only an approximate location (about 1 km), never an exact address.
- Apps with sensitive data are private by default: the sign-in screen and browser tab don't reveal what the app is for, idle sessions close, and the screen hides when the phone switches apps.
- Personal projects use personal accounts, not work ones.
- This standards repo is public. Never put client names, real people's names, credentials or private business details in it.

## 12. AI features

- Every AI feature has a daily spending cap the owner can raise from inside the app.
- AI output is marked as a draft, and running it again keeps people's edits.

## 13. Search

- Search ignores accents, matches names that start the same way, knows common nicknames, and shows the full name first.

## 14. Wrap-up

When I say "let's wrap up," or when you suggest a new session:

1. Update PROGRESS.md: what was done, what was checked, known issues, and the next step. Correct or remove anything in it that's no longer true, so it never contradicts itself.
2. Update the "Up next" list at the top of PROGRESS.md: what to do next, in priority order, one line each. Remove what's done; add what this session found.
3. Add lasting product decisions to DECISIONS.md.
4. Commit and push to the branch.
5. Remind me to sync the repo in my Claude chat Project.
6. Never merge as part of wrap-up; merging still needs my yes.

## 15. The PM is the repo

- Each app's knowledge lives in its repo: CLAUDE.md (what it is and its rules), PROGRESS.md (where it stands and "Up next"), DECISIONS.md (what was decided and why). Any Claude that reads them can act as the app's PM.
- When I ask for a PM check-in, read those three files and give me: where things stand in 3 lines; the top 3 things to do next and why; anything blocked or waiting on me; and any notes that look stale or contradict each other.

## 16. Shared learnings

- If we make a change that would help other apps too, flag it and draft a one-line addition to this file.
- With my OK, update this file, add a line to the changelog, and bump the version number.
- After a new version is released, remind me to: sync studio-standards in every Claude chat Project that uses it, and switch each app's CLAUDE.md to the new version in that app's next session.

## 17. Apps for the public

For apps meant for the general public, not just family or a client's team. The app's CLAUDE.md says so. Where this section differs from an earlier one, this section wins for those apps.

- Screens follow Apple's and Google's current design guidelines. How the app is built still follows this file. If the two disagree, the app's CLAUDE.md records the exception and why.
- People can try the app before they're asked to set up a profile or account.
- A crash shows a friendly message with a "Details" button to copy the real error (instead of section 4's error on screen). Problems go to a crash-reporting service and a "Report a problem" button, not a list in Settings.
- AI output is marked only where nobody has checked it, for example "New" (instead of section 12's draft label everywhere).
- The app never refreshes itself in the middle of an active task, such as a recording.
- Large text, VoiceOver and reduced motion all work.
- Once the app has accounts, it can offer Google sign-in next to emailed codes. In the App Store, an app with Google sign-in also has to offer an option that shares only a name and email, lets people hide their email, and doesn't track them for ads. Sign in with Apple does that. Check Apple's current rule (App Review Guideline 4.8) before building.
- Usage is measured anonymously, to see where people drop off, with no names or personal details. The privacy note says so.
- Permission for notifications is asked for only when they clearly help (for example, the day before a planned event), never on first launch.

## Changelog

- v8 (2026-12-30): stronger keep-alive for free-plan Supabase projects: four runs a day on Vercel with real table reads (one tiny read every 3 days was too little), and no scheduled GitHub Actions for it.
- v7 (2026-12-21): "Close" on pop-ups and "‹ Back" on full pages, with an exception for apps made for older users; 48 px tap targets on kids' screens; questions start blank, settings start with defaults; new section 17 for apps meant for the public.
- v6 (2026-12-17): personas: each app lists 2–3 in its CLAUDE.md, and every screenshot check ends with a pass/fail for each.
- v5 (2026-12-15): keep-alive ping for free-plan Supabase projects, so they don't get paused.
- v4 (2026-12-04): chat briefs end with "Decisions made in chat", added to DECISIONS.md; PROGRESS.md keeps an "Up next" list and never contradicts itself; PM check-ins.
- v3 (2026-12-03): never merge without a yes in this session; languages come from each app; admin-created accounts only for invite-only apps; database changes only through the merge workflow, with practice runs; no db push in shared projects; reminders when the standards change.
- v2 (2026-12-02): merged learnings from six apps.
- v1 (2026-12-02): first version.
