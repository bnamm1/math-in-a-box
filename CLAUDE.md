# Math in a Box website — maintenance notes

Public site for Math in a Box (mathinabox.org): free, laser-cut math kits for kids experiencing homelessness in San Francisco. Student-led by Brandon Nam; this repo is the whole site.

## Layout
- `index.html` — the entire site: styles at the top, one `<section>` per part (hero, stats, story, what's inside, history timeline, research, team, partners, get involved, contact), then the language-toggle script at the bottom.
- `brandon.jpg` — team headshot (480×480). Add more photos the same way (`<img class="headshot" …>` in a `.person` card).
- `CNAME` — must stay exactly `mathinabox.org` (GitHub Pages custom domain). Never delete it.
- `.nojekyll` — keep; tells GitHub Pages to serve files as-is.
- Hosting: GitHub Pages from `main` / root. A push to `main` is live within a minute or two. No build step.

## The Korean toggle (read before editing any text)
The 한국어 / English pill in the top bar swaps text from a dictionary in the `<script>` at the bottom of `index.html`:
`var KO = { "<english text>": "<korean html>", … }`.
- Keys are each element's **English text content, whitespace-normalized** (`textContent.replace(/\s+/g,' ').trim()`), without HTML tags. Values are the Korean **innerHTML** (links and `<b>` tags are reproduced inside the value).
- Which elements are swapped is governed by the `SEL` selector list in the same script.
- **Every time an English string changes, update its key in `KO` to the new English text** and refresh the Korean value. A string with no matching key simply stays English in Korean mode, with no error — so check Korean mode after every edit (click the toggle).
- Conventions: people, organization and event names stay in Latin script; puzzle names are Korean with the English in parentheses when English is the established term (e.g. 모자 타일 (Hat Tiles)); "kids experiencing homelessness" → 주거 불안정을 겪는 아이들; polite 합니다체 throughout. Dates: `Nov 2026` → `2026년 11월`.
- English is the default for every visitor; there is no browser-language auto-detection. Keep it that way unless Nathan asks.

## Timeline rules
- `<li>` entries in `.timeline` are in date order. Things that have happened use past/present tense and a plain `<li>`. Planned things carry `class="next"` (dashed marker) and say "planned" / "coming up" in the text. Flip wording and class only when Nathan confirms something happened.
- Link organizations on first mention (`target="_blank" rel="noopener"`).

## Content rules Nathan has set
- Keep Aria Krishnamoorthy's title as "Curriculum Lead". Linda Green is "Adult ally".
- Do not name the youth leadership program behind the summer-2025 research.
- Nothing about Redwood City (the LifeMoves pilot is Daly City only).
- No ages, phone numbers or family names on the page. Contact is hello@mathinabox.org only.
- Per-kit cost figures: $20 per kit, $500 per shelter site, $2,000 per hundred kits.
- The 12-month curriculum section is intentionally not on the public site.

## Checks before pushing
- Open the page at phone width (~400px): no horizontal scroll.
- Toggle to Korean and scan for any English left in the section you edited.
- Dark mode is supported via CSS tokens; new colors go through the `:root` variables, not literals.
