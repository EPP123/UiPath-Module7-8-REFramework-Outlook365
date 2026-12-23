# Target Definition

A target definition is the file representation of one window ([`TargetApp`](../activities/common/Target.md#targetapp)) or element ([`TargetAnchorable`](../activities/common/Target.md#targetanchorable)) that the `uip rpa uia` CLI works with ([cli-reference.md](cli-reference.md)).

## Contents

One JSON file, `<name>.json`, with two properties:

- `content`: the serialized `<uix:TargetApp>` / `<uix:TargetAnchorable>` XAML as a string (selectors, targeting methods, anchors; [Target.md](../activities/common/Target.md)). Its selectors are XML-escaped (`&lt;`, `&gt;`, `&apos;`, `&quot;`, `&amp;`); unescape one before passing it to a command or code.
- `metadata`: design-time data.

| Field | On | Meaning |
|---|---|---|
| `name`, `description` | both | Object Repository entry name and description |
| `interactionMode` | window | Input mode of the Use Application/Browser card; project default after `resolve-defaults`, none after `create-definition` without `--input-mode` ([input-methods-guide.md](input-methods-guide.md#carry-the-proven-method-into-the-workflow)) |
| `activityType` | element | [Selection activity type](selection-activity-types.md); default `None` |
| `anchor0`…`anchor3` | element | `name` and `description` of each anchor |

- `name` is required by `create-screen` and `create-elements` (unless its `--elements` entry gives one), not by `link`. `target-anchorable link` names the activity after an element's `name` when it has the default activity name ([uia-target-attachment-guide.md § Linking Rewrites the Whole File](uia-target-attachment-guide.md#linking-rewrites-the-whole-file)).
- `activityType` tunes what `resolve-defaults` and `enable-steps` generate, and which search steps `create-definition`, `update-definition`, `enable-steps` and `disable-steps` accept.
- A definition has no identity: reference ID and content hash are stripped on write. Identity comes from where it is published (the `referenceId` of `replace-*`, or the activity of `link`).
- The window selector is `Selector` on a window definition. An element definition holds its own copy in `ScopeSelectorArgument`, taken at creation from the window definition, or from `--scope-selector` with `target-anchorable create-definition`; later window changes do not reach it.

## Create

New targets come from [`uia-configure-target`](uia-create-target-guide.md), which writes `window.json` and `target-<N>.json` to `.local/.uia/.configure-target/` (`$WORK_FOLDER` below). Create definitions from the live UI, with `target-app resolve-defaults` for a window and `target-anchorable resolve-defaults` for an element; never write or copy one by hand. An existing file at a `definitionFilePath` is refused unless `--overwrite` is given. `--window-ref` is mandatory for a CV ref (`cve*`/`cvw*`) and a `semanticDescription`, with a snapshot of that window captured or loaded: without it both fail with `Could not find the application`, even with the snapshot loaded. An `eN` ref resolves without it. Each `--refs` entry writes its own `definitionFilePath` and succeeds or fails on its own ([cli-reference.md § Exit codes](cli-reference.md#exit-codes)); one malformed entry fails the whole call with `Invalid '--refs' value: entry at index <i> is missing …`, or with an error naming the file when the entries come from a file.

```bash
uip rpa uia target-app resolve-defaults \
  --refs "[{'ref':'w1','definitionFilePath':'$WORK_FOLDER/window.json','name':'Login Page','description':'Acme HR sign-in page'}]" \
  --output table
uip rpa uia target-anchorable resolve-defaults \
  --window-definition-file-path "$WORK_FOLDER/window.json" --window-ref "w1" \
  --refs "[{'ref':'e42','definitionFilePath':'$WORK_FOLDER/target-1.json','activityType':'Click','name':'Login Button','description':'Submits the sign-in form'}]" \
  --output markdown
```

Only when the application cannot be captured and the selectors are given (by the user, or from existing artifacts such as the Object Repository or the project's workflows), `target-app create-definition` and `target-anchorable create-definition` write the definition from them ([window](cli-reference.md#create-definition-1), [element](cli-reference.md#create-definition)). This is a last resort: asking the user to open the application is better. Never pass selectors that were guessed or composed. Whether they find the window or element is not checked, so report the definition unvalidated until [§ Validate](#validate) passes. As with `resolve-defaults`, an existing file at `--definition-file-path` is refused unless `--overwrite` is given.

To register new elements or screens in the Object Repository from definitions, check [object-repository-guide.md](object-repository-guide.md).

## Get from activity / Object Repository

An existing target is staged into a definition from where it lives:

| Source | Stage |
|---|---|
| OR screen | [object-repository-guide.md § Get definition file for a screen](object-repository-guide.md#get-definition-file-for-a-screen) |
| OR element | [object-repository-guide.md § Get definition file for an element](object-repository-guide.md#get-definition-file-for-an-element) |
| Use Application/Browser card | `target-app get-definition --activity-id --workflow-file-path` |
| Element activity | `target-anchorable get-definition --activity-id --workflow-file-path [--target-property]` |

These commands print the path they wrote, `"DefinitionFilePath": "<path>"`, not the definition; read the file to see it.

IMPORTANT: An activity whose target references an Object Repository entry is staged from that entry, never from the activity: `get-definition` drops the reference, and `link` then embeds the target, detaching the activity from the entry.

Staging from OR fills the entry's name and description. Staging from an activity fills the application's name and an empty description; an element's name is filled only when the activity's display name quotes it, as in `Click 'Submit'`. Window staging also fills `interactionMode` from the screen or the card. No stage command fills anchor names. An element staged from an activity gets that activity's `activityType` (`None` when no value fits the activity). An element staged from OR gets `None` unless Studio stored a type on the entry, and that `None` can be deliberate: activities of different types (a Click and a Hover) can share the entry. Set a type with `target-anchorable update-definition --activity-type` only when the task changes what the type tunes ([§ Contents](#contents)) and every activity that uses the target has that type; otherwise keep the staged value.

## Update

Change a window with `target-app update-definition`, an element with `target-anchorable update-definition`, `enable-steps`, `disable-steps`, `fuzzify`, `add-anchor`, `remove-anchor`, `update-anchor-definition`, `enable-anchor-steps`, `disable-anchor-steps` or `fuzzify-anchors`.

An unpublished definition is changed in place. An existing target is staged ([§ Get from activity / Object Repository](#get-from-activity--object-repository)), changed, validated ([§ Validate](#validate)) and written back to the same source, so its reference or activity link keeps working:

| Source | Write back |
|---|---|
| OR screen | [object-repository-guide.md § Update an existing screen](object-repository-guide.md#update-an-existing-screen) |
| OR element | [object-repository-guide.md § Update an existing element](object-repository-guide.md#update-an-existing-element) |
| Use Application/Browser card | `target-app link` |
| Element activity | `target-anchorable link` |

IMPORTANT: Never update by re-running `uia-configure-target`: it returns a matching entry unchanged, or adds a second one when none matches. Broken selectors: [uia-recover-selector-guide.md](uia-recover-selector-guide.md).

Change rules:

- Read the file freely; change it only with the change commands, never by hand.
- Selector values come from `resolve-defaults` or `selector-intelligence`. The one value you write yourself is a substitution: an existing attribute value, or a volatile span of one, replaced with `{{variable}}` ([selector-variables.md](selector-variables.md#in-definition-files)) or `*`. Before the `update-definition` call, verify that the tag list and every attribute name are byte-identical to the definition just read and only the substituted spans differ. A missing attribute is never added by hand. A volatile window title is such a substitution ([uia-improve-target-guide.md § Stabilize a window selector](uia-improve-target-guide.md#stabilize-a-window-selector)), also when recovery rebuilds a window selector that matches no window ([uia-recover-selector-guide.md § RECOVER-3](uia-recover-selector-guide.md#recover-3-repair-the-window-selector-when-the-window-itself-is-gone)).
- Three writes go beyond a substitution:
  - a screen's changed window selector is copied unchanged into its elements' scope selectors ([object-repository-guide.md § Update an existing screen](object-repository-guide.md#update-an-existing-screen));
  - a re-pointed element gets its previous scope back ([uia-edit-target-guide.md § Re-point](uia-edit-target-guide.md#re-point));
  - with the application not reachable, recovery seeds a selector from the dead one ([uia-recover-selector-guide.md § RECOVER-3](uia-recover-selector-guide.md#recover-3-repair-the-window-selector-when-the-window-itself-is-gone), [§ RECOVER-4](uia-recover-selector-guide.md#recover-4-re-identify-the-target-then-rebuild-its-selector)).

## Validate

Validate a window with `target-app validate`, an element with `target-anchorable validate`, `validate-anchor` or `preview-text`. They leave the file unchanged.

Change commands do not validate. `validate` checks the definition against the live application (`--variables` for `{{variable}}` tokens): run it on the finished definition, before publishing, unless the guide you follow skips it, such as for a name or description edit.

- **Application reachable:** Do not publish the definition when `validate` finds nothing, several elements, or an element other than the intended one. Report it with the last validation result. `validate` searches the target together with its anchors, as at runtime: a target its anchors tell apart passes, and several matches of an anchor checked alone (`validate-anchor`) are no failure ([cli-reference.md § Validate Anchor](cli-reference.md#validate-anchor)).
- **Application not reachable:** nothing can be validated. Publish the definition and report it unvalidated.
