# Spec: Folder Pattern Filter for Ingestion

Status: Draft, ready for implementation
Owner: Francesca
Last updated: 2026-12-13

## 1. Summary

Users can already pick folders to **include** in ingestion. This feature lets them attach a
**filename pattern** to an included folder. Then only files whose filename matches the pattern
are ingested. This applies to files already in the folder and to files that arrive later.

The pattern is a **restricted subset of standard regex**. It is real regex syntax, so users
and docs can refer to normal regex references. Anything outside the allowed subset is
rejected when the user saves.

## 2. Context: existing behavior (do not change)

- A user clicks a folder to put it in the **Include** category.
- Including a folder includes everything inside it, **including nested subfolders**.
- A user can **exclude** a specific subfolder. An excluded subfolder and everything below it
  is never ingested.
- Included content is passed to the next phase (the "downstream" ingestion step).

> Implementer: find the existing include/exclude model and the code path that sends files
> downstream before you start. Name them in your PR description.

## 3. Behavior

### 3.1 Where patterns live

- A pattern can only be set on a folder that is in the **Include** category.
- The UI shows a "Filter by filename" control on included folders. Clicking it opens a
  popover with:
  - an **Include pattern** text field (required to turn the filter on)
  - an optional **Exclude pattern** text field (see 3.3)
  - an **"Exact text"** checkbox (see 4.5). When it's checked, everything typed is matched
    literally, so `report (final)` means exactly those characters.
  - an **"Apply to all nested folders"** checkbox, on by default (see 3.4)
  - a live preview (see 3.7)
  - Save / Cancel / Clear
- When the pattern is empty or cleared, the folder behaves as it does today and includes everything.

### 3.2 What is matched

- **Filename only**, including the extension, e.g. `Invoice_2024.PDF`.
  The folder path is **not** part of the match.
- **Case-insensitive.**
- **Search semantics:** the pattern matches if it is found *anywhere* in the filename
  (like `re.search`, not `re.fullmatch`). Users anchor with `^` and `$` when they need to.
  - `invoice` matches `2024_invoice_final.pdf`
  - `\.pdf$` matches `report.pdf` but not `report.pdf.bak`
- Filenames are Unicode NFC-normalized before matching.

### 3.3 Include and exclude (AND / OR / NOT)

Standard regex has OR (`|`) but no simple AND or NOT, and lookarounds are not allowed (see 4).
So the logic is expressed like this:

| Need | How |
|---|---|
| OR | `invoice\|receipt` inside one pattern |
| NOT | the optional **Exclude pattern** |
| AND NOT | Include pattern + Exclude pattern together |

**Rule:** a file is ingested if and only if:

```
folder is included
AND file is not inside an excluded subfolder
AND (include pattern is empty OR filename matches include pattern)
AND (exclude pattern is empty OR filename does NOT match exclude pattern)
```

Example: Include `invoice|receipt`, Exclude `draft` → ingests `Invoice_Q3.pdf`,
skips `invoice_DRAFT.pdf`.

### 3.4 Nested folders

- A pattern on a folder applies to **all files in its subtree**, except excluded subfolders.
- Subfolder exclusion is done with the existing exclude click, **not** with the pattern.
  Patterns never match folder names.
- **"Apply to all nested folders" checkbox** (on by default):
  - **On:** the folder's pattern applies to every file in the folder **and all its
    subfolders, at any depth**, except excluded subfolders. Those subfolders can't have their own
    pattern. Their popover shows the pattern read-only: "Inherited from `/Archive`
    [Edit on /Archive]".
  - **Off:** the folder's pattern applies **only to files directly in this folder**. Each
    direct subfolder gets its own popover, its own pattern and its own checkbox, so it can
    have completely different logic.
- **One rule per file, never combined.** Each file is governed by exactly one pattern: the
  pattern on the file's own folder, or the nearest folder above it that has "apply to nested"
  on. Patterns from different levels are **never** combined. This keeps "why was this file
  included?" answerable by looking at one place.
- **Turning the checkbox off:** so nothing changes unexpectedly at that moment, the
  parent's pattern is **copied** into each direct subfolder, with each subfolder's checkbox on.
  Show: "Pattern copied to 3 subfolders. Edit each one to give it its own rules."
  If a subfolder has an overridden pattern from before (see next point), restore that
  instead of copying.
- **Turning the checkbox on** when subfolders have their own patterns: confirm first with
  "3 subfolders have their own patterns (A, B, C). They'll be overridden by this one.
  They're kept and come back if you turn this off again."
- **A subfolder with no pattern under a parent with the checkbox off** includes all its files
  (today's behavior). The parent's popover warns: "2 subfolders have no pattern and will
  include all their files."
- **A new subfolder appears:**
  - under a parent with the checkbox on → it inherits the pattern automatically.
  - under a parent with the checkbox off → it gets a **copy of the parent's pattern**, the
    same as if it had existed when the checkbox was turned off.

  Example:

  ```
  Archive/        include: 2026   exclude: 2025   [nested: OFF]
  ├── Months/     exclude: october                [nested: ON]
  │   └── Q4/     (inherits Months)
  └── Misc/       (no pattern; user cleared the copied one)
  ```

  | File | Ingested? | Governing rule |
  |---|---|---|
  | `Archive/2026_plan.pdf` | ✅ | Archive |
  | `Archive/2025_plan.pdf` | ❌ | Archive (include fails) |
  | `Archive/Months/2026_october.pdf` | ❌ | Months (exclude matches) |
  | `Archive/Months/2025_march.pdf` | ✅ | Months only. Archive's "exclude 2025" doesn't reach here because nested is OFF |
  | `Archive/Months/Q4/november.pdf` | ✅ | Months (inherited) |
  | `Archive/Misc/anything.pdf` | ✅ | none, so everything is included |

- **The rules check filenames only.** A file named `november.pdf` (with no `2026` in its name)
  does **not** match `2026`, even inside a folder called `2026`. Users who want "everything in
  the 2026 folder" should include that folder with the existing click and not use a pattern.
  The UI must make this clear (see 4.6).

### 3.5 New, renamed, moved and deleted files

Ingestion state must always equal "the rule in 3.3 applied to the current filesystem".

| Event | Result |
|---|---|
| New file arrives in an included folder | Evaluate it. Ingest if it matches, otherwise skip. |
| File renamed | Re-evaluate. It may be added or removed. |
| File moved in, out of, or between folders | Re-evaluate against the new location's rule. |
| File deleted | Existing behavior (unchanged). |

### 3.6 Editing a pattern

- When a pattern is saved, created, changed or cleared, **re-evaluate every file** in the
  folder's subtree:
  - files that now match and aren't ingested → **add**
  - files that were ingested and no longer match → **delete from downstream** (hard delete).
    The source file is untouched, so it's re-ingested if a later pattern matches it again.
- Before saving a change that will **remove** already-ingested files, show a confirmation:
  "This will remove N files that are currently ingested. [Show files] [Cancel] [Save]".
- The re-evaluation must be **idempotent** (running it twice changes nothing) and safe to
  retry after a crash. Implement it as a reconcile step ("desired set vs current set"),
  not as a list of one-off add/remove events.

### 3.7 Live preview

- As the user types (debounced ~300 ms), show:
  - a validation error (see 4.3), or
  - "**X of Y files match**" plus a scrollable sample of matching **and** non-matching
    filenames.
- The preview must call the **same matching function** as the real ingestion code.
- For very large folders, the count may be computed server-side and paginated. The preview
  must not block the UI.

### 3.8 Showing what the pattern does in the folder tree

Pattern results must look **different** from the existing include/exclude styling, so users
can tell "included because of the folder" from "included because of the pattern". Never use
color alone: each state has its own icon and tooltip.

| State | Look (suggested) | Tooltip |
|---|---|---|
| Included by folder, no pattern | existing included style | existing |
| **Included by pattern** | existing included style + **filter icon** + highlight tint on the matched part of the name | "Matches `invoice` (set on `/Finance`)" |
| **Filtered out by pattern** | dimmed + filter-off icon | "Doesn't match `invoice` (set on `/Finance`)" or "Matches exclude `draft` (set on `/Finance`)" |
| Excluded folder | existing excluded style | existing |

Folders:
- A folder with its own pattern shows a **filter badge**. Hover shows the pattern.
- A folder that inherits a pattern shows a lighter filter badge: "Inherited from `/Finance`".
- A folder with a pattern shows a count, e.g. "**12 / 40 files**".
- An inactive or overridden pattern shows greyed with the reason.

The highlight on the matched part of the filename (e.g. **invoice** in
`2024_`**`invoice`**`.pdf`) uses the match position from the same matching function. This is
also shown in the popover preview.

## 4. Pattern language: allowed regex subset

### 4.0 What users actually need to know

Users type something that **looks and works like regex**. Under the hood, it's checked
against a short allow-list (4.1–4.3) and anything outside it is rejected before it runs.
Users don't learn a new language. They use a small, safe part of the one they know.

The popover shows this cheat sheet:

| I want… | Type | Example |
|---|---|---|
| **contains** (the default) | just the text | `invoice` |
| **starts with** | `^` in front | `^invoice` |
| **ends with** | `$` at the end | `\.pdf$` or `pdf$` |
| **OR** | `\|` between options | `invoice\|receipt` |
| **NOT** | put it in the **Exclude** field | Exclude: `draft` |
| **AND, in this order** | `.*` between parts | `2026.*invoice` |
| **any characters** (wildcard) | `.*` | `^report.*final` |
| **exactly this text** (no special meaning) | tick **Exact text** | `report (final)` |

"Contains" is already the default because matching is "anywhere in the filename" (3.2).
There's no separate mode for it.

AND in any order (e.g. "contains 2026 **and** contains invoice, in either order") isn't
possible in safe regex. See Q4.

### 4.1 Allowed

| Token | Meaning | Example |
|---|---|---|
| Literal characters | letters, digits, `_`, `-`, space, other non-special characters | `invoice` |
| `\.` and other escaped specials | literal `.`, `(`, `)`, `[`, `]`, `*`, `+`, `?`, `\|`, `^`, `$`, `\` | `\.pdf` |
| `.` | any single character | `inv.ice` |
| `*` `+` `?` | quantifiers (0+, 1+, 0/1) applied to the previous item | `.*`, `\d+` |
| `\|` | OR | `pdf\|docx` |
| `( … )` | grouping | `(pdf\|docx)$` |
| `[ … ]`, `[^ … ]` | character class, ranges allowed | `[0-9]`, `[a-z_]` |
| `\d` `\w` `\s` | digit, word character, whitespace | `\d\d\d\d` (`{4}` isn't allowed, see Q3) |
| `^` `$` | start and end of the filename | `^report` |

The wildcard is `.*`, which is standard regex, **not** the glob `*`.

### 4.2 Rejected

- Lookarounds: `(?=`, `(?!`, `(?<=`, `(?<!`
- Backreferences: `\1`, `\k<name>`
- Any `(?…)` construct: named groups, inline flags, non-capturing groups
- Bounded repetition `{n}`, `{n,m}` *(see Q3)*
- **Nested quantifiers**: a quantified group that contains a quantifier, e.g. `(a+)+` or `(.*)*`
- Lazy or possessive quantifiers: `*?`, `+?`, `*+`
- Group nesting deeper than 2
- Empty pattern pieces: `a||b`, `(|a)`, `()`
- Patterns longer than **200 characters**

### 4.3 Validation pipeline

Validation runs **on both the frontend (instant feedback) and the backend (the gate that
decides)**. Both use the same rules. Share the rule definitions or keep a shared test file of cases.

1. **Length check:** 200 characters or fewer.
2. **Tokenize** against the allow-list in 4.1. Any unknown token → error that includes the position.
3. **Structural checks:** balanced parentheses and brackets, nesting depth ≤ 2, no nested
   quantifiers, no empty alternatives, and no quantifier with nothing before it.
4. **Compile** with a linear-time regex engine (**RE2**: `google-re2` in Python, `re2`
   in Node, or Go's `regexp`), with case-insensitive flag. A linear-time engine guarantees
   no catastrophic backtracking even if a bad pattern slips through steps 1–3.
5. Store the **raw pattern string** (plus a version/timestamp). Recompile from the string
   when needed. Do not store compiled objects.

### 4.4 Error messages

Errors must be plain-language and point at the position. Include helpful hints for common
mistakes:

| Input | Message |
|---|---|
| `*.pdf` | "`*` needs something before it. To match anything, use `.*` – did you mean `.*\.pdf`?" |
| `(?=abc)` | "Lookaheads aren't supported. Use the Exclude field to filter out files." |
| `(invoice` | "Missing closing `)` for the `(` at position 1." |
| `(a+)+` | "Repeating a group that already repeats isn't supported." |
| `a{3}` | "`{…}` repetition isn't supported. Write the character out, e.g. `aaa`." |

### 4.5 Typing plain text

Most users will type plain words, not regex. Plain words must work without any special
knowledge:

- `archive 2026` matches any filename containing "archive 2026" (case-insensitive, anywhere).
  Spaces are literal.
- `.` in plain text matches any character, so `v1.2` also matches `v1x2`. This is accepted because
  it only matches slightly more, and the preview shows it.
- Plain text with regex symbols breaks or changes meaning: `report (final)`, `c++ notes`,
  `budget [v2]`, `Q&A?`. When validation fails **and** the input contains `( ) [ ] + ? *`,
  the error adds: "Looks like you meant this as exact text. [Match as exact text]". Clicking it
  turns on the **Exact text** checkbox.
- When **Exact text** is on, the input is escaped before validation (`re.escape` or the
  equivalent). It always validates and always matches literally.

### 4.6 Folder-looking input

Patterns never match folder names. When a user types something that looks like a folder,
explain that and offer the right tool instead of letting it fail silently:

- **Input contains `/`** → block saving with: "Patterns only match file names, not folders.
  To leave out a folder, exclude it. [Choose a folder to exclude]". The button opens the
  existing subfolder picker in exclude mode.
- **Input matches a subfolder name in this tree but 0 file names** → allow saving, but warn:
  "`<input>` matches a folder name, but no file names. Patterns only check file names.
  [Exclude folder `<name>` instead]".
- The popover always shows a short hint under the fields: "Matches file names only
  (including extension). Not case-sensitive."

## 5. Data model (proposed)

Add to the existing included-folder record:

```
filter_include_pattern : string | null
filter_exclude_pattern : string | null
filter_exact_text      : boolean (default false; applies to both fields)
filter_apply_to_nested : boolean (default true)
filter_overridden      : boolean (true when an ancestor with apply_to_nested=true takes over;
                         the pattern is kept so it can be restored)
filter_version         : integer (bumped on every save; used for concurrency and reconcile)
filter_updated_at      : timestamp
filter_updated_by      : user id
```

Adjust this to fit the existing schema. Keep the pattern on the folder's include record and
don't create a separate table unless the existing model forces it.

## 6. Non-functional requirements

- **Permissions:** any admin user can create, edit or clear patterns. This is the same
  group that can include and exclude folders today. Patterns are visible to everyone who can see the folder's
  include settings.
- **Hidden and system files** (`.DS_Store`, `~$temp.docx`, etc.) are already filtered out
  by the existing system **before** patterns are checked. No change is needed. They don't count in
  the preview.
- **Security:** the backend never trusts frontend validation. It runs the full pipeline (4.3) on every save.
- **Performance:** matching is O(filename length) per file (RE2). Re-evaluating a 100k-file
  folder should run as a background job with progress, not in the save request.
- **Auditability:** log every pattern change (who, when, old → new, number of files added and removed).
- **Observability:** count files skipped by pattern per folder. Expose this count in the UI or logs so
  "why wasn't my file ingested?" can be answered.

## 7. Acceptance criteria / test cases

### Validation

| Pattern | Valid? |
|---|---|
| `invoice` | ✅ |
| `invoice\|receipt` | ✅ |
| `^report_\d\d\d\d\.pdf$` | ✅ |
| `(pdf\|docx)$` | ✅ |
| `[a-z]+_final` | ✅ |
| `.*\.csv` | ✅ |
| `*.pdf` | ❌ quantifier with nothing before it |
| `(?=a)b` | ❌ lookaround |
| `(a)\1` | ❌ backreference |
| `(a+)+` | ❌ nested quantifier |
| `((a\|b)\|(c\|d))` → depth 2 | ✅ |
| `(((a)))` | ❌ depth > 2 |
| `a{2,5}` | ❌ bounded repetition |
| `(invoice` | ❌ unbalanced |
| 201-character pattern | ❌ too long |

### Matching (case-insensitive, search semantics, filename only)

| Include | Exclude | Filename | Ingested? |
|---|---|---|---|
| `invoice` | – | `2024_INVOICE.pdf` | ✅ |
| `\.pdf$` | – | `report.pdf.bak` | ❌ |
| `invoice\|receipt` | `draft` | `Receipt_draft.pdf` | ❌ |
| `invoice\|receipt` | `draft` | `receipt_final.PDF` | ✅ |
| `invoice` | – | file `/Invoices/notes.txt` (folder name matches, file doesn't) | ❌ |
| (empty) | – | anything | ✅ (today's behavior) |

### Plain text and folder hints

| Input | Exact text | Result |
|---|---|---|
| `archive 2026` | off | valid, matches `Archive 2026 summary.pdf` |
| `report (final)` | off | valid regex, but matches `report final.pdf`, **not** `report (final).pdf`. The preview shows this |
| `report (final)` | on | matches `report (final).pdf` only |
| `c++ notes` | off | ❌ error, offers "Match as exact text" |
| `c++ notes` | on | matches `C++ notes.md` |
| `Reports/2026` | either | ❌ blocked, offers "Choose a folder to exclude" |
| `october` where a subfolder is named `October` and no file names contain it | off | saves, shows the folder-name warning |

### Nested rules

- All six rows of the example table in 3.4 are required tests.
- Turning "apply to nested" **off** changes **nothing** that's ingested at that moment (the pattern
  is copied).
- Turning it **on** overrides subfolder patterns after confirmation. Turning it off again
  restores them exactly.
- A new subfolder under an ON parent inherits. Under an OFF parent, it gets a copy.
- The tree shows the correct icon, tooltip and count for every state in 3.8, and the
  tooltip names the folder whose rule governs the file.

### Lifecycle

- Saving a pattern ingests matching existing files in the folder and **all nested subfolders**.
- Files in an **excluded subfolder** are never ingested, even if they match.
- A new matching file added later is ingested. A new non-matching file is skipped.
- Renaming `a.txt` → `a.pdf` under pattern `\.pdf$` ingests it. Renaming back removes it.
- Changing the pattern removes previously ingested files that no longer match, after the
  user confirms.
- Clearing the pattern ingests everything in the folder again.
- Running the reconcile twice in a row produces no changes the second time.
- The frontend preview count equals the number of files the backend actually ingests.

## 8. Edge cases

Each line is a required behavior. Add a test for every one.

### Pattern contents
- **Include and exclude both match** a file → **exclude wins**, so the file is skipped.
- **Include empty, exclude set** → valid. Means "everything except…".
- **Whitespace-only** pattern → treated as empty. Leading and trailing whitespace is trimmed
  on save. Spaces in the middle are kept.
- **Pattern matches 0 files** → allowed (files may arrive later). The preview shows a warning:
  "No files match right now".
- **Pattern matches every file** → allowed. Saving shows no warning.
- **Non-ASCII filenames** (`Café.pdf`, `résumé.docx`, `日本.txt`): NFC-normalize both the
  filename and the pattern. Case-insensitive matching must work for non-ASCII letters (RE2
  does this with Unicode case folding).
- **Filenames with no extension**, **multiple dots** (`backup.tar.gz`) and **leading dots**
  match like any other string. Nothing about extensions is special.
- **Very long filenames** (255+ characters) → no limit on the filename side. RE2 is linear.

### Folders
- **Rules are attached to the folder's ID, not its path.** Renaming or moving a folder within
  the included tree keeps its rules.
- **Renaming a folder never changes what's ingested**, because folder names don't match.
- **A folder with rules is moved out of the included tree** → its files are removed (they're no
  longer included). Its stored rules are kept but **inactive**, and come back if the folder
  returns.
- **A subfolder is excluded** → everything under it is skipped, whatever the patterns say.
  Its own stored rules are kept but inactive.
- **A parent folder is removed from Include** → all descendants stop being ingested. Child rules
  are kept but inactive. The UI shows them greyed out with "inactive: parent not included".
- **A subfolder has a pattern, its parent has none** → the subfolder's pattern governs its
  files. Files directly in the parent are all included.
- **Clearing a parent's pattern (nested ON)** → the whole subtree includes everything.
  Overridden subfolder patterns are restored.
- **Clearing a parent's pattern (nested OFF)** → only the parent's direct files change.
  Subfolders keep their own patterns.
- **A folder with its own pattern is moved into a subtree whose ancestor has nested ON** → its
  pattern becomes overridden (kept, greyed, "Overridden by `/X`"). It's restored if it's moved
  out again.
- **Deep chains** (`A` OFF → `B` OFF → `C` ON → `D`) → each file is governed by exactly one
  pattern. Test that `D`'s files use `C`'s pattern and nothing from `A` or `B`.
- **The same filename exists in two folders** → each file is evaluated by the rules on its
  own path.

### Timing and concurrency
- **A pattern is edited while a reconcile for the previous version is running** → cancel the
  running job and start one for the newest `filter_version`. A job must never apply results
  for an older version.
- **Files arrive during a reconcile** → they're evaluated against the newest saved version.
  Reconciling the same file twice gives the same result (idempotent).
- **Two admins edit the same folder's pattern at once** → the save includes the
  `filter_version` it started from. A stale version gets "Someone else changed this filter.
  Reload?" and doesn't overwrite.
- **A file is renamed back and forth quickly** → the final state wins. Intermediate add/remove
  events may be collapsed.
- **A save removes N already-ingested files** → the confirmation dialog (3.6) is mandatory, with
  the file list viewable. No confirmation is needed when a save only adds files.

## 9. Out of scope (v1)

- Matching on full path or folder names
- Matching on file content or metadata (size, date, author)
- AND between two include patterns (possible v2: multiple include rows, all required)
- Patterns on non-included or excluded folders
- Sharing or reusing saved patterns across folders

## 10. Decisions log

| # | Decision |
|---|---|
| D1 | Users type a restricted regex subset. Plain text works as-is. An "Exact text" checkbox escapes everything. |
| D2 | Matching uses "anywhere in the filename" semantics, is case-insensitive, and includes the extension. |
| D3 | Folder names never match. Folder exclusion uses the existing exclude click, and the UI points users to it. |
| D4 | Files that no longer match after a pattern edit are removed (with confirmation). |
| D5 | Renamed and moved files are re-evaluated. |
| D6 | Any admin user can edit patterns. |
| D7 | Hidden and system files are already filtered out before patterns are checked. |
| D8 | Nested folders use an "Apply to all nested folders" checkbox (default on). Each file is governed by exactly one pattern. Patterns are never combined across levels. |
| D9 | Turning nested off copies the parent's pattern to subfolders. Turning it on overrides (but keeps) subfolder patterns. |
| D10 | Files that stop matching are hard-deleted downstream. Source files are untouched. |
| D11 | Pattern matches get their own icon, tint and tooltip in the tree, distinct from the existing include/exclude styling. |

## 11. Open questions

- **Q3 `{n}` repetition:** `{n}` means "exactly n of the previous thing". For example, `\d{4}`
  means "four digits in a row", which matches any year such as `2025` or `2026`. Without it, users write
  `\d\d\d\d`. It's safe under RE2. Allow `{n}` and `{n,m}` with a cap (e.g. ≤ 10)?
- **Q4 AND in any order:** `2026.*invoice` only matches when 2026 comes before invoice. To
  support "contains both, any order", add a **"+ Must also match"** button that adds more
  include rows (a file must match all of them). This is the only safe way, since the regex
  version needs lookaheads. In v1 or later?
