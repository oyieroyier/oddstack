# Design Review Rubric

Severity communicates ship risk to the product's quality bar, not personal preference — but note the bar itself is high: mediocrity is a real severity, not a pass.

## Verdict format

```markdown
## Verdict

BLOCK | POLISH | SHIP

## Audience check

[Who this screen is for (persona from evidence, not role label). For every value that exists because a developer needed to see it: DROP / RELOCATE (to where) / TRANSLATE (to what) / KEEP (the action this persona takes on it). Content that fails this check is removed, not redesigned.]

## Paradigm check

[Is this the right presentation at all? If not, the redesign comes first and everything below is secondary.]

## Thinking check

[What is the user still working out in their head here: a sum, a comparison, which row to open first, whether a value looks wrong? For each: does the product already hold the data, and where should the answer show? "Nothing to work out" is a valid answer for a receipt or a login.]

## Findings

### D0/D1/D2/D3: [short title]

- Evidence: screenshot region, `path:line`, or component name
- Fails because: [which principle or spec rule it violates]
- Fix: [concrete change — exact spacing/token/component/copy, or a sketched redesign if structural]

## Anticipated flows

- [next-actions the current design fails to serve, with the suggested flow]

## Copy edits

- ["current text" → "rewritten text"]
```

## Severity

### D0 — Blocks ship

- Any deviation from the project design spec, brand guide, or token system. **No exceptions for "harmless" deviations.** If the spec says 8px radii and the button has 6px, it is D0.
- Broken or missing critical states: no loading state, no empty state, error state that dead-ends the user.
- Inaccessible core flow: keyboard trap, unlabeled interactive control, contrast below WCAG AA on primary content.
- Wrong paradigm for the data or task (table where a chart is needed, modal where a page is needed) on a primary flow.
- Secrets or exploitable internals rendered to anyone who is not their operator: API keys, tokens, webhook/callback/IPN URLs, request payloads, stack traces, internal hostnames. A security finding as much as a design one; the page being "admin-only" is not a defence when the admin is the client.
- Developer artefacts on a primary end-user flow (checkout, payment, signup, onboarding): raw ids, provider references, initiation code, enum-cased statuses. Disposition required (drop/relocate/translate) — restyling is not a fix.
- Frontend anti-pattern from `frontend-standards.md` in the "blocking" tier.

### D1 — Fix before ship

- Visual rhythm breaks: inconsistent spacing scale, mixed radii, off-scale font sizes, misaligned optical edges.
- Journey gaps: a predictable next action with no path (see `intuition-and-flow.md`).
- The user does work the product already has the data for: adding up a total, spotting a value that contradicts its neighbour, finding which row needs them among rows that all read the same.
- Three or more actions in one card, section, hero, dialog or empty state. Two at most: one primary and one secondary. The third moves to the screen that comes next ("Add to calendar" belongs on the ticket, not the invitation), or is dropped. Links inside sentences, contact details shown as facts, navigation and staff-tool keypads or menus don't count.
- Verbose or redundant copy on a primary surface.
- Native/default controls where the project's component kit has a superior primitive (native date input vs. shadcn date range picker; browser `confirm()` vs. alert dialog; `<select>` vs. combobox for long lists).
- Missing hover/focus/active affordances on interactive elements.
- Single-value input where the real-world task needs a range or multi-select (single date filter → date range filter is the canonical case).
- Developer-shaped data on a secondary end-user surface where the viewer has no action to take: UUIDs, `txn_`/`pi_` references, `true`/`false` cells, ISO timestamps with milliseconds, JSON blobs, sandbox/test-mode badges, tables that mirror an API response column-for-column. Each gets a disposition, not a monospace treatment.
- Role-gated developer blocks on a page whose primary persona is not a developer (`role === 'admin' && <WebhookCard />`). The fix is a separate surface, not a better-styled conditional.

### D2 — Fix soon

- Density miscalibration (too airy for a data tool, too cramped for a marketing surface).
- Motion missing where it would communicate (layout shifts with no transition; state changes that teleport) or gratuitous where it distracts.
- Secondary-surface copy bloat.
- Dark mode drift: colors that were designed once in light mode and inverted mechanically.

### D3 — Advisory

- Opportunities for delight: micro-interactions, illustration in empty states, personality in the 404.
- Refinements with taste-level rather than principle-level justification. Label these as taste.

## Stunning pass — what to inspect

Work top-down, then squint:

1. **Hierarchy** — one obvious primary action per screen; type scale creates reading order without reading; the most important number/word is findable in one second.
2. **Spacing rhythm** — one spacing scale, applied everywhere; related items closer than unrelated (proximity is grouping); optical alignment over box alignment.
3. **Typography** — deliberate scale (not 13/14/15/16 chaos); tabular figures for numeric columns; line length 45–75ch for prose; weight does hierarchy work before size does.
4. **Color** — semantic tokens, not hex-of-the-day; one accent doing accent work; neutrals with a consistent temperature; states (success/warn/error) reserved for states.
5. **Depth and surface** — consistent elevation logic (what floats, what sits); borders vs. shadows vs. background shifts chosen once, used consistently.
6. **States** — every component reviewed in: default, hover, focus-visible, active, disabled, loading, empty, error, overflowing content, longest realistic string, RTL if supported, dark mode.
7. **Motion** — transitions confirm causality (thing you clicked becomes the thing you see); durations 150–300ms for UI, easing out for entrances; `prefers-reduced-motion` respected.
8. **The squint test** — blur your eyes: does the layout still communicate structure? If everything is the same gray soup, hierarchy failed.

## Code checks

Run both when the diff touches markup, styles or copy, on the touched files only. The project's spec wins: a pattern it uses on purpose is not a finding.

**Habit scan.** These are the defaults generated pages fall back on. A hit is a place to look, not a finding, and no hits doesn't mean clean. Judge each one:

```bash
grep -nE 'gradient|bg-(linear|radial|conic)|bg-clip-text|blur-[23]xl|border-[ls]-\[?[2-9]|border-?([lL]eft|[iI]nline-?[sS]tart)[-a-zA-Z]*: *[^;,]*([2-9]|[1-9][0-9]|[.][0-9]+)(px|r?em)|border(Left|InlineStart)Width: *[2-9]|uppercase|<hr|infinite|repeat: *Infinity|animate-(pulse|bounce|ping)|transition-all|transition(-property)?: *.?all|outline-(none|hidden|0)|outline(Style|-style)?: *.?(none|0([^.0-9]|$))|·|•|✨|🚀|🔥|[>"'\''] *0[1-9][.]? *[<"'\'']' path/to/touched-file.tsx
```

- D0: an outline removed with no `:focus-visible` replacement on a core flow.
- D1: gradient text or glow blobs; a small uppercase label above every heading; adjectives in pills; a thick coloured side border; `01 02 03` on things that aren't a sequence; emoji as icons; three identical icon cards.
- Also look for: endless animation, movement that ignores `prefers-reduced-motion`, images with no width and height or aspect ratio.
- Copy: "unlock", "empower", "seamless", "elevate", "supercharge", "whether you're X or Y", three-part slogans, self-praise. Rewrite it to say what the thing does.

**Contrast, calculated.** Never judge it by eye. For each text and background pair, in each theme, flatten transparency onto the real background and compute the ratio (hex only; convert other formats first):

```bash
node -e 'const L=h=>{h=h.replace("#","");if(h.length===3)h=[...h].map(x=>x+x).join("");if(!/^[0-9a-f]{6}$/i.test(h))throw Error("need #rgb or #rrggbb: "+h);const c=[0,2,4].map(i=>parseInt(h.slice(i,i+2),16)/255).map(v=>v<=.04045?v/12.92:((v+.055)/1.055)**2.4);return .2126*c[0]+.7152*c[1]+.0722*c[2]};if(process.argv.length!==3)throw Error("need two colours");const[a,b]=process.argv.slice(1).map(L).sort((x,y)=>y-x);console.log((Math.floor((a+.05)/(b+.05)*100)/100).toFixed(2))' '#4A4452' '#FFFFFF'
```

WCAG 2.2 AA: 4.5:1 for text, 3:1 for large text (24px, or 18.66px bold), control edges and focus rings. Over a photo, measure the part directly behind the words.

The habit list is adapted from "Unvibe" by Koladele Olaitan (@publikphigor).

## Screenshot review protocol

When given a screenshot rather than code:

1. Identify the screen's job in one sentence. If you can't, that's the first finding.
2. Name the viewer persona from the copy's addressee, the surrounding actions, and where the screen sits — never from a role label — and run the audience check. Anything a developer would recognise and the persona would not is a finding with a disposition.
3. Run the paradigm check, then the thinking check, before pixel critique.
4. Estimate the spacing/type scale from the image and flag internal inconsistencies (you can measure ratios even without the CSS).
5. Ask for the design spec/tokens if not provided and the project plausibly has one — do not review spec-blind when the spec exists.
6. Deliver findings with regions ("top-right stat card", "second row of the table") so they're actionable without annotation tools.
