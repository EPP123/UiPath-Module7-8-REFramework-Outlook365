# Improve Target Guide

Improving a target means making its [definition](target-definition.md) identify the **same** element more reliably; it never searches for a different one. Each targeting method is improved through its own search step:

| `SearchSteps` | Improved by | Section |
|---|---|---|
| `Selector` (strict) | hardening the selector with `selector-intelligence` | [§ Selector](#selector) |
| `CV` | tightening text, accuracy, occurrence or anchors | [§ CV](#cv) |
| `SemanticSelector` | refining the description | [§ Semantic](#semantic) |

`FuzzySelector`, `TextNative` and `Image` steps are never improved; a fuzzy selector is disambiguated with an anchor instead.

`$REMOTE` marks the remote-capable commands: write `--remote` in its place when the target lives on a remote machine ([ui-automation-guide.md § Live authoring on a remote machine](../ui-automation-guide.md#live-authoring-on-a-remote-machine---remote)), otherwise delete it.

## Selector

Improvement rewrites only a strict `Selector`: the main `TargetAnchorable`'s `FullSelectorArgument`, never an anchor's (an unreliable anchor is replaced, [uia-create-target-guide.md § 8.4](uia-create-target-guide.md#84-wire-the-anchors)). Read the definition's `SearchSteps` first and improve only when it contains `Selector`; never infer it. A window selector is only stabilized ([§ Stabilize a window selector](#stabilize-a-window-selector)).

### Reliability criteria

A strict selector is reliable only if all hold:

1. Every tag has a developer/semantic identifier appropriate to type (`automationid`, `name`, `role`, `aria-label`, `id`, `app`, `cls`); all-last-resort identifiers fail.
2. No purely positional `idx`, `tableRow`, `tableCol`, etc.
3. Values stable: reject purely numeric generated IDs, CSS-in-JS hashes such as `css-1wq41pf`, component IDs with 3+ structural dot segments, framework hashes in tag names.
4. Activity-safe for the definition's `activityType`: `GetText`/`SetText`/`TypeInto` do not primarily identify by `text`, `aaname`, `visibleinnertext`, `innertext`, or a `uia` text element's `name`; `Check`/`Uncheck` not by `checked`/`aastate`; `SelectItem` not by `selecteditem`/`value`.
5. Good structure: typically ~2 tags; 4+ over-specified/fragile; 2-3 meaningful attributes per tag.
6. No `css-selector` attribute.
7. Uniquely resolvable: no tag matches more than one runtime node — fails when wildcard or shared text covers the discriminating value, not merely for containing one. Check, do not assume: per row/card/section scope tag, count matching siblings around the target's `[ref=eN]` in `tree.yml`. Any non-target ref under `selector-intelligence evaluate`'s **Matching candidates** fails this criterion; "matches the first of several" always fails.

Criteria 4 and 7 are element-only; a window selector is judged by 1-3, 5 and 6.

### Improve a selector

Inputs: `$DEF_FILE` (the definition), `$EREF` (the target's `eN` in the current snapshot), `$CURRENT_SELECTOR` (its `FullSelectorArgument`) and `$ACTIVITY_TYPE` (its `activityType`). The seed must match the target: improvement hardens it, it does not find a better target. Prefer a unique volatile seed over a generic one; a seed that lost its target is restored with `target-anchorable resolve-defaults` against `$EREF`.

**Read the attribute rules once.** Before the first selector you improve, read [`selector-improvement-guide.md`](selector-intelligence/selector-improvement-guide.md), once per run, never again between selectors.

The commands below read the tree already captured or loaded; capture nothing new, since a re-capture re-mints every `eN`. Improve one selector at a time: carry steps 1-4 to a conclusion before starting the next. A selector ends **improved** (step 4), **reliable** (step 2: it needs no change) or **unimproved** (left as it was); an unimproved selector stays unreliable, and the caller decides what follows: an anchor, another targeting method, or a warning.

**Step 1 -- Discover what the tree offers.** Author nothing yet:

```bash
uip rpa uia selector-intelligence get-ancestors "$EREF" --selector "$CURRENT_SELECTOR" $REMOTE
uip rpa uia selector-intelligence get-selector-attributes "$EREF" $REMOTE
```

`get-ancestors` prints the ancestor chain top-down, one line per node with role, name, and that node's `eN` ref, annotating each ancestor with the `--selector` tag that matches it. It is the only legal source of additional tags -- guide hard rule 3: an added tag must come from the target's ancestry -- and it is equally how tags to *remove* surface: an annotated intermediate container contributing no reliability. A `--selector` that misses the target exits nonzero and names the divergent tag; that is a diagnosis of the current selector, not a failure of discovery.

When `$CURRENT_SELECTOR` stores `{{variable}}` tokens, pass their values with `--variables` ([cli-reference.md § Get Ancestors](cli-reference.md#get-ancestors)). The annotated tags and the divergent tag keep their `{{variable}}` tokens; the search uses the resolved values.

`get-selector-attributes` prints one node's selector-participating attributes verbatim, empty values included. Repeat it per node you want to include in the selector: the target first, then each ancestor from `get-ancestors` worth adding to the `$CURRENT_SELECTOR`. These outputs are the only legal attribute source -- never lift attributes from `tree.yml`, a screenshot, or `interact get-all`.

Values print double-quoted, so padding stays visible. Copy the text between those outer quotes into the selector -- the quotes delimit the value and never belong in it, and padding inside them is part of the value and must be reproduced exactly.

**Step 2 -- Judge the findings.** Judge what came back against the guide and against [§ Reliability criteria](#reliability-criteria) 1-7 with `$ACTIVITY_TYPE`. Something usable -> step 3. Nothing usable -- no attribute and no added ancestor tag raises reliability -> stop: reliable when `$CURRENT_SELECTOR` already meets criteria 1-7 (evaluate it as in step 3), otherwise unimproved.

**Step 3 -- Evaluate the candidate.** Author the improved selector so it satisfies criteria 1-6 in its own right, then evaluate it before writing it anywhere; `evaluate` is what settles criterion 7:

```bash
uip rpa uia selector-intelligence evaluate $REMOTE --selector "$IMPROVED_SELECTOR" --refs "['<ref of tag 1>','<ref of tag 2>',...]"
```

`--refs` is a JSON array that pairs positionally with the selector's tags: one ref per tag, same order. Every ref comes from step 1's `get-ancestors` chain, which runs top-down and ends at the target -- take the line each tag matches, in tag order. All refs must be `eN` from this tree. Never add `idx` -- evaluate recomputes it (guide hard rule 4).

When the selector stores `{{variable}}` tokens, pass their values with `--variables` ([cli-reference.md § Evaluate](cli-reference.md#evaluate)). The `idx` that evaluate computes on a tag using variable(s) is the position for the selector resolved with the passed variable value(s).

Failure exits nonzero reporting only the reason. Fix the named cause and evaluate again.

Accept the selector only when all three hold:

1. The command succeeded.
2. **Matching candidates** lists `$EREF` alone. Every ref listed matches the selector exactly, so any other one is a collision and fails.
3. **Feedback** raises nothing to address -- not unique, target not among the candidates, and duplicated attribute values each fail.

Otherwise revise from step 1's output and evaluate again. After three rejected attempts, stop, unimproved.

**Step 4 -- Persist the accepted selector.** `$EVALUATED_SELECTOR` is step 3's **Evaluation** selector with every apostrophe rewritten as `\'`, so its attribute quotes survive the single-quoted JSON; `$WINDOW_SELECTOR` is the definition's current `ScopeSelectorArgument`, unchanged:

```bash
uip rpa uia target-anchorable update-definition \
  --definition-file-path "$DEF_FILE" \
  --scope-selector "$WINDOW_SELECTOR" \
  --search-steps "{'strictSelector':{'value':'$EVALUATED_SELECTOR'}}"
```

The selector is improved: step 3's gate already settled criteria 1-7.

### Stabilize a window selector

A window selector -- a `TargetApp`'s `Selector`, or a `TargetAnchorable`'s `ScopeSelectorArgument` -- takes one edit: its `title`. Only window selectors receive this edit; nothing is discovered or added.

Inputs: `$DEF_FILE` (the definition to write), `$WREF` (the window's `wN`/`bN` in the current `window-tree.yml`) and `$CURRENT_WINDOW_SELECTOR` (the window's current selector). The selector ends **stabilized** (step 2 accepted a trimmed title), **stable** (its title needed no edit) or **unstabilized** (step 2 rejected the trimmed title); the last two keep `$CURRENT_WINDOW_SELECTOR`, and the caller decides what an unstabilized title means.

**Step 1 -- Trim the title.** If `title` includes volatile page content beyond app identity, keep only a stable app-identifying substring with wildcards (for example `title='*10 Unread - dan@ - Outlook*'` -> `title='*Outlook*'`). Kept text must be an original substring ignoring wildcards; the rest of the selector stays byte-identical. A title free of volatile content stays unchanged: stable, go to step 3. A title that must also match a value it shares no text with, such as `Calculator` on a German system (`Rechner`), becomes `*`, provided the selector's other attributes identify the window alone.

**Step 2 -- Evaluate the candidate** before writing it, so a candidate that fails never reaches the file:

```bash
uip rpa uia selector-intelligence evaluate $REMOTE --selector "$STABILIZED_WINDOW_SELECTOR" --refs "['$WREF']"
```

The candidate passes when the command succeeds and **Feedback** raises nothing to address besides several matching windows -- unlike [criterion 7](#reliability-criteria) for elements, that is no failure for a window. Accept a passing candidate, unless the original title told those windows apart (compare the **Matching candidates**' titles in `window-tree.yml`): then the trim was too broad, as `Acme CRM - Customers (12 open)` -> `*Acme CRM*` also matching `Acme CRM - Settings`.

`evaluate` scores the same captured tree every time, so never re-run a candidate: revise it once, trimming again to fix what the error or **Feedback** names, or keeping more of a too-broad title (`*Acme CRM - Customers*`). Accept the revision if it passes, even when several windows still match; otherwise the selector is unstabilized: go to step 3.

A result matching several windows comes back with `idx='*'` on its window tag, so at runtime any of them will do. `$EVALUATED_WINDOW_SELECTOR` is the **Evaluation** selector of the accepted result.

**Step 3 -- Persist.** `$NEW_WINDOW_SELECTOR` is `$EVALUATED_WINDOW_SELECTOR` when stabilized, otherwise `$CURRENT_WINDOW_SELECTOR`. Skip when `$DEF_FILE` already holds it (the definition `resolve-defaults` just wrote). A `TargetApp`:

```bash
uip rpa uia target-app update-definition \
  --definition-file-path "$DEF_FILE" \
  --selector "$NEW_WINDOW_SELECTOR"
```

A `TargetAnchorable`'s scope:

```bash
uip rpa uia target-anchorable update-definition \
  --definition-file-path "$DEF_FILE" \
  --scope-selector "$NEW_WINDOW_SELECTOR"
```

## Validate

An improved targeting method is validated on its own: validating the whole definition can pass on another of its methods, such as a sound strict selector beside a CV step that would fail alone. `$DEF_FILE` is the definition and `$STEP` the improved method's [search step name](cli-reference.md#search-step-names):

```bash
uip rpa uia target-anchorable validate $REMOTE --step $STEP --definition-file-path "$DEF_FILE"
```

Results:

- Exit `0`: the target was found, and `Screenshot` holds the screenshot path when one was taken. Read the screenshot and confirm the intended element: a match can be the wrong sibling.
- Exit `1` with an error that the target was not found. No candidate: hidden, occluded, stale, or a wrong selector, ref or description. CV, image, and semantic with the `Image` find method also miss an element outside the visible part of the window: scroll it into view (`interact scroll-into-view`) and validate again.
- Exit `1` with an error that several elements match the target, so it could not be uniquely identified.

A failed validation is not proof of absence, and a generated default often fails: refine before concluding, and validate again after every change. Allow at most three refinements per definition. After the third, the definition is unresolved -- ambiguous if the last result was several matches, otherwise not found -- and keeps the last validation message. Do not publish an unresolved definition ([target-definition.md § Validate](target-definition.md#validate)).

Re-resolving ([target-definition.md § Create](target-definition.md#create)) takes `$WINDOW_DEFINITION`, the definition of the target's window, and `$WREF`, that window's ref. Pass the definition's `activityType`, `name` and `description` again, as `$ACTIVITY_TYPE`, `$ELEMENT_NAME` and `$ELEMENT_DESCRIPTION`.

## CV

Applies to a definition whose `SearchSteps` include `CV`.

Refinement reads what CV sees in `cv-tree.yml` and takes anchor refs from it. Without a current CV snapshot of `$WREF`, capture one into a work folder `$CV_FOLDER`:

```bash
uip rpa uia snapshot capture "$WREF" $REMOTE --type cv --folder-path "$CV_FOLDER"
```

### Stable CV text

`CvText` matches at runtime. Prefer button captions, static labels, menu items, tabs, column headers. Avoid typed contents, dates/times, counters, prices, badges, session IDs, user names, emails, tenants, environment text. Replace only a volatile caption span with `*`. If every distinguishing string is volatile, change ref, occurrence, or anchors instead of tightening text. A `GetText` target has no `CvText` ([selection-activity-types.md](selection-activity-types.md)): tell it apart with an anchor (refinement 4 below), not with text.

### Validate and refine a CV target

Validate with `$STEP=CV` ([§ Validate](#validate)). Found the intended element -> resolved. Found another element -> refinement cannot move a definition to another element: choose `$NEW_EREF` and re-resolve the definition from it ([§ Validate](#validate)), then validate again:

```bash
uip rpa uia target-anchorable resolve-defaults $REMOTE \
  --window-definition-file-path "$WINDOW_DEFINITION" \
  --window-ref "$WREF" \
  --refs "[{'ref':'$NEW_EREF','definitionFilePath':'$DEF_FILE','activityType':'$ACTIVITY_TYPE','name':'$ELEMENT_NAME','description':'$ELEMENT_DESCRIPTION'}]" \
  --output markdown
```

Not found or several matches -> compare same-type/similar-text candidates in the tree and screenshot. No plausible candidate -> retry a better ref if any; the element is not found only when no usable ref remains. Plausible duplicates -> try applicable refinements in order:

1. Tighten stable text, copied from `cv-tree.yml` as CV read it, not from the DOM text or display name. A caption CV reads as a child word under a `""` control still matches that control:

   ```bash
   uip rpa uia target-anchorable update-definition --definition-file-path "$DEF_FILE" --search-steps "{'cv':{'text':'$MORE_SPECIFIC_TEXT'}}"
   ```

   `*` = zero or more, `?` = exactly one; bare text = case-sensitive substring. Other regex metacharacters (`.`, `^`, `$`, `[]`, `|`, etc.) are literal. Fuzzy matching is always on via `CvTextAccuracy` (>0, <=1; default 0.7). Wildcards also tighten the fuzzy branch; retaining the distinctive caption span is valid. A text that leaves the target not found is cleared with `{'cv':{'text':''}}`.

2. Different captions colliding fuzzily -> raise accuracy:

   ```bash
   uip rpa uia target-anchorable update-definition --definition-file-path "$DEF_FILE" --search-steps "{'cv':{'accuracy':$CV_TEXT_ACCURACY}}"
   ```

3. True duplicate captions only -> enumerate the intended 1-based top-to-bottom/left-to-right occurrence; never use occurrence for textless controls:

   ```bash
   uip rpa uia target-anchorable update-definition --definition-file-path "$DEF_FILE" --search-steps "{'cv':{'occurrence':$CHOSEN_OCCURRENCE}}"
   ```

4. Add a nearby distinctive anchor, especially for textless `InputBox`, `Cell`, `TableCell`, or icon; avoid sibling-colliding text:

   ```bash
   uip rpa uia target-anchorable add-anchor $REMOTE --element-ref "$AREF" --window-ref "$WREF" --definition-file-path "$DEF_FILE"
   ```

   On success it prints the added anchor, including `"Index": {N}`, the slot it was written to; use `{N}` as `$SLOT` in the next command. Accepts `--name`, `--description`. Never pass `--folder-path`. Refine:

   ```bash
   uip rpa uia target-anchorable update-anchor-definition --definition-file-path "$DEF_FILE" --index $SLOT --search-steps "{'cv':{'text':'$ANCHOR_TEXT'}}"
   ```

   Prints `"Index": {N}`, the updated slot. If one anchor is insufficient, a second must use different relative geometry, not reinforce the same side.

`update-definition` prints `"DefinitionFilePath": "<path>"`, the definition it updated. Validate again after every text, accuracy, occurrence or anchor change.

## Semantic

Applies to a definition whose `SearchSteps` include `SemanticSelector`.

### Stable description

A semantic description is plain natural language naming the control and its identifying UI details, no selector syntax. It is matched at runtime against whatever is on screen then, so identify the element by what stays the same, not by what happens to be on screen while configuring:

- **Identify by:** control type/role (button, text box, checkbox, dropdown, cell); its static caption, label, or placeholder; the adjacent static label it belongs to; its section, panel, dialog, tab, or column header; stable relative position (`in the top-right toolbar`, `the first row of the results table`).
- **Never mention:** anything the user or the app can change -- current contents of a text box or editable cell, selected dropdown item, checkbox/toggle state, dates/times, counters, totals, prices, badge numbers, session/order/record IDs, user names, emails, tenant or environment names, row data values.
- **Say what the element is and where, not what it currently holds:** `the username text box under the Sign in heading`, not `the text box containing john_doe`; `the Quantity cell in the first order row`, not `the cell showing 4`. Avoid quoting captions inside the description; if an apostrophe is unavoidable, escape it.

### Validate and refine a semantic target

Validate with `$STEP=Semantic` ([§ Validate](#validate)). Found the described element -> resolved. Found another element, or not found -> refine the description: add a distinguishing role, adjacent label, section, or relative position, and set it in place:

```bash
uip rpa uia target-anchorable update-definition --definition-file-path "$DEF_FILE" --search-steps "{'semantic':{'value':'$NEW_DESCRIPTION'}}"
```

Only the description changes: a selector and its anchors stay, and so does the informative screenshot taken when the definition was created. A failed command counts as a failed attempt.

Resolved with a refined description on a semantic-only definition (`SearchSteps=SemanticSelector`) -> re-resolve it once from the final description ([§ Validate](#validate)), so its informative screenshot shows the matched element, then validate it once more:

```bash
uip rpa uia target-anchorable resolve-defaults $REMOTE \
  --window-definition-file-path "$WINDOW_DEFINITION" \
  --window-ref "$WREF" \
  --refs "[{'definitionFilePath':'$DEF_FILE','activityType':'$ACTIVITY_TYPE','semanticDescription':'$NEW_DESCRIPTION','name':'$ELEMENT_NAME','description':'$ELEMENT_DESCRIPTION'}]" \
  --output markdown
```

Skip the re-resolve for a definition carrying other settings to keep (wait settings, click offset), and for a semantic step beside a selector, whose selector and anchors it would drop. Skipped, or the entry failed (`IsSuccess` false) -> keep the updated definition and report its informative screenshot as stale.
