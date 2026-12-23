# OR Target Attachment

Attach Object Repository screens/elements to XAML activities.

CLI invocation, paths and JSON options: [ui-automation-guide.md § Working with UIA CLI](../ui-automation-guide.md#working-with-uia-cli).

## IdRef Contract

Linker addresses `sap2010:WorkflowViewState.IdRef`. Every linked activity MUST have file-unique `<ClassName>_<N>` IdRef, e.g. `NApplicationCard_1`, `NClick_1`, `NClick_2`, `NTypeInto_1`. Number per class; continue highest existing `N` at `N+1`.

This matches Studio naming and preserves clean reopen.

## Fast Path: Linking OR Entries to Activities

Write activities with unique IdRefs and no `.Target` child (nor nested target such as `.SearchedElement.Target`); then attach via `link-screen` and `link-elements`.

Write each element activity with `ScopeIdentifier` set to the `ScopeGuid` of the scope activity it attaches to, also inside a single scope activity ([xaml-authoring-guide.md § Attaching Activities to a Scope](xaml-authoring-guide.md#attaching-activities-to-a-scope)). Some activities have several targets, each with its own scope identifier: set every one, as the activity doc describes.

> **Never parallelize `link-screen` and `link-elements`:** both mutate same `.xaml` and corrupt concurrent writes. Link screen, then all elements in one `link-elements` call.

### 1. Link a screen to an ApplicationCard

```bash
uip rpa uia object-repository link-screen \
  --workflow-file-path "<WORKFLOW_XAML_PATH>" \
  --activity-id "<ACTIVITY_REF_ID>" \
  --reference-id "<SCREEN_REFERENCE_ID>" \
  --project-dir "<PROJECT_DIR>"
```

| Flag | Required | Description |
|------|----------|-------------|
| `--workflow-file-path` | Yes | Absolute path to `.xaml` file inside project directory (e.g., `C:/MyProject/Workflows/Main.xaml`). Relative path resolves against working directory, not `--project-dir`. |
| `--activity-id` | Yes | `sap2010:WorkflowViewState.IdRef` on target activity — typically `NApplicationCard_1`. |
| `--reference-id` | Yes | OR screen reference. |

### 2. Link elements to UI activities

Batch all workflow `(activity, element)` pairs into one `--elements` JSON array, one entry per pair. Entry fields and defaults: [link-elements.schema.json](schemas/link-elements.schema.json).

```bash
uip rpa uia object-repository link-elements \
  --elements "[{'workflowFilePath':'<WORKFLOW_XAML_PATH>','activityId':'<ACTIVITY_REF_ID_1>','referenceId':'<ELEMENT_REFERENCE_ID_1>'},{'workflowFilePath':'<WORKFLOW_XAML_PATH>','activityId':'<ACTIVITY_REF_ID_2>','referenceId':'<ELEMENT_REFERENCE_ID_2>','targetProperty':'SearchedElement.Target'}]" \
  --project-dir "<PROJECT_DIR>" \
  --output table
```

**Set `targetProperty`** only when target is not default `.Target`. `NClick`, `NTypeInto`, `NGetText` use default; `NMouseScroll` uses `SearchedElement.Target`.

**Element reuse:** when same element referenced by multiple activities (e.g., same field clicked then typed into), include one JSON entry per activity, repeating `referenceId` in each.

### Linking Rewrites the Whole File

Both commands load the `.xaml` through the workflow designer and serialize it back, so the injected `.Target` / `.TargetApp` is not the only change. Attributes the designer treats as non-canonical are dropped — an authored `IsDisplayNameAuto="False"` on `NApplicationCard` does not survive. Attribute order changes on touched activities, and `xmlns` declarations left unused are removed. Expect a post-link diff larger than the injected targets.

Linking also renames an activity that still has the default activity name, as Studio does when it sets a target. An element activity named `Click` or `Click '<old element>'` becomes `Click '<element name>'`, and a card with `IsDisplayNameAuto="True"` is renamed after its application (`Use Application: Calculator`). A display name you wrote is kept. `target-anchorable link` and `target-app link` rename the same way, an element after its definition's `name` (plain `Click` when it has none).

Author the activities, link, then re-check anything cosmetic set by hand. Never re-add a dropped attribute in a loop: the linked file is authoritative, and the injected targets are the payload that matters.

## Linking Failed: Check the File Deserializes

Both commands load the `.xaml` through the workflow designer, so a file that cannot be deserialized blocks linking. You have this case when the command prints `The property '<Name>' was not found on the activity.` followed by `This can happen when the workflow contains validation errors that prevent its activities from loading correctly.` A load-blocking error anywhere in the file aborts deserialization of the whole activity tree, so the requested activity resolves without its real properties — the offending XAML is often in an unrelated activity. Causes: malformed XAML, an unescaped `{` starting an attribute value, a missing `x:TypeArguments`, an unknown type or member (including one whose package is missing or version-mismatched), or a property setter that throws. Fix the XAML, then retry.

Do not try to clear the ordinary validation errors first. `Target or Input UI Element must be set.` and `The Use Application/Browser activity is not yet configured.` are the expected pre-link state and disappear once you link. Linking also succeeds with unrelated semantic errors outstanding (missing required fields, scope violations, design-time-discovery errors), so there is no ordering deadlock.

> `link-elements` prints one row per entry and exits `1` when any entry failed to link. The linked entries are already in the file: relink only the failed ones.

## Fallback: Embedding OR Entries When Linking Fails

Use only after ruling out the load failure above and `link-screen`/`link-elements` still error for specific reference ID. Embed OR XAML in matching activity for failed reference only, not whole screen.

### 1. Get the screen XAML for the ApplicationCard

```bash
uip rpa uia object-repository get-screen-xaml \
  --reference-id "<SCREEN_REFERENCE_ID>" \
  --project-dir "<PROJECT_DIR>"
```

Returns `<TargetApp>`; embed inside ApplicationCard:

```xml
<uix:NApplicationCard.TargetApp>
  <uix:TargetApp .../>
</uix:NApplicationCard.TargetApp>
```

### 2. Get element XAML for UI activities

```bash
uip rpa uia object-repository get-elements-xaml \
  --reference-ids "['<REF_1>','<REF_2>','<REF_3>']" \
  --project-dir "<PROJECT_DIR>" \
  --output markdown
```

Get the XAML of every element to embed in one call: list all their references in the `--reference-ids` JSON array instead of running the command once per reference. The output has one section per reference: its `ReferenceId`, then the `<TargetAnchorable>` element under `XAML` in a code block, or `IsSuccess` false and the error in `Message` for a reference that failed. Embed each `<TargetAnchorable>` in the activity's `.Target`, or in a nested target property such as `SearchedElement.Target`:

```xml
<uix:NClick ...>
  <uix:NClick.Target>
    <uix:TargetAnchorable .../>
  </uix:NClick.Target>
</uix:NClick>

<uix:NTypeInto ...>
  <uix:NTypeInto.Target>
    <uix:TargetAnchorable .../>
  </uix:NTypeInto.Target>
</uix:NTypeInto>

<uix:NGetText ...>
  <uix:NGetText.Target>
    <uix:TargetAnchorable .../>
  </uix:NGetText.Target>
</uix:NGetText>
```

| Parameter | Source |
|-----------|--------|
| `<SCREEN_REFERENCE_ID>` | OR screen reference |
| `<REF_1>`, `<REF_2>`, … | OR element references, one entry each in the `--reference-ids` JSON array |

For reused element (e.g., field clicked then typed), place same `<TargetAnchorable>` in each activity `.Target`.
