# Where the planner lives

The planner is one private web page (artifact) with its own database, owned by the person. This skill ships the page as `assets/planner.html`. **Never rewrite or restyle that file, and never put their data in it** unless you are using fallback B.

## Find it first
Look for the link in the chat, project or scheduled prompt. Then list their artifacts for one titled "My Brilliance Blueprint". If several match, ask which. Create one only when none exists.

## Create it
1. Publish `assets/planner.html` exactly as it is, title "My Brilliance Blueprint", icon `sun`. Publish from the file if a tool allows that, otherwise send its full contents.
2. Declare its capability, which keeps the data readable by the owner only:
   `{"db":{"rules":[{"path":"","read":"owner","write":"owner"}]}}`
3. Write the documents below with the artifact database tools. Follow the tool's own rules on versions: read a document before changing it.
4. Read one document back to confirm it saved. Only then say the planner is ready.
5. Tell them to keep the page private, because it holds personal details.

## Fallbacks
- **A. No database, but pages work:** put the data as JSON inside the page's `<script id="seed">` (same shape: `{"goals":{"<id>":{...}},"days":{...}}`, every `<` written as `\u003c`). Ticks then stay in that browser. The page has a "Copy my progress for Claude" button: ask for that paste on Sundays. Republishing must keep the same artifact.
- **B. No pages at all:** keep the plan in a document or sheet they connected, with tabs for Today, Week, Goals, Year, People and Shopping.
- **C. Nothing to save to:** give the week as a message and ask them to paste it back on Sunday. Say plainly that you can't remember it otherwise.

## Documents
Dates are `YYYY-MM-DD` in the person's own time zone. Weeks and shopping lists are keyed by their **Monday**. Ids: lowercase letters, digits and hyphens. Leave out fields you have no value for.

**You write**
- `planner/profile`: `{name, country, timezone, units, currency, wake, sleep, theme, vision, lessons:[text], bestWindow, busyDays:[text], food:{likes, avoid, allergies, budget, cookMinutes}, connectors:[text], schedule:{morning, sunday, monthly}, planType}`
- `goals/<id>`: `{domain, title, why, measure, unit, start, target, current, startDate, targetDate, status:"active"|"paused"|"dropped", needsPlan:false, weekly:{do, times}, milestones:[{by, title, value, done}], ifthen:[{if, then}], evidence:[{claim, grade, url}]}`
  `start`, `target` and `current` are numbers, not text, or the progress bar won't show. `target` may be lower than `start`. A parked goal is `paused` with a future `startDate`. `domain` is a domain file name, or a plain name for a new area.
- `days/<date>`: `{focus, actions:[{id, goalId, time, cue, do, steps:[text], tiny, why, link}], nudge:{personId, title, reason, text}, tonight:[text]}`
  Action ids are unique within a day. Order actions by time. `link` must start with https://. Put sets, scripts and recipes in `steps`.
- `weeks/<monday>`: `{focus, outcomes:[text], recap}`. On Sunday, add `recap` to the week that is ending.
- `lists/<monday>`: `{aisles:[{name, items:[{name, qty}]}], meals:[{day, plan}], cartUrl}`
- `reviews/<date>`: `{title, summary, changes:[text]}`

**The page writes, you read**
- `checks/<date>`: `{marks:{<actionId>:"done"|"tiny"|"skip"}, reasons:{<actionId>:text}, energy:"low"|"ok"}`. "tiny" counts as done.
- `entries/<id>`: `{goalId, value, date, at}`. The newest entry is the current value. You may add entries too.
- `listchecks/<monday>`: `{items:{"<aisle>-<item>":true}}`, counted from 0.

**Both write**
- `people/<id>`: `{name, last, how, detail, gap, next, draft, draftBy}`. When `draftBy` is "page" the draft is generic, so replace it with a personal one.
- `goals/<id>`: the page can add goals and edit title, area, why, measure and status. It sets `needsPlan: true` when you need to rebuild.

When you replan a day that already has ticks, keep the ids of actions they have ticked. Always keep at least the next 7 days filled, so the planner works even if a check-in is missed.
