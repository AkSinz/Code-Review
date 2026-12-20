# What to look for

Prompts for a careful reader, not a list to tick. Use the parts the change calls for.

## Does it meet the goal

- Every part of the stated goal is there, and nothing the goal didn't ask for has slipped in: an extra refactor, a changed default, a "while I was here".
- **A bug fix removes the cause, not the symptom.** Reproduce the failure before and after. Check the same cause doesn't live on elsewhere (a sibling function, another caller, the other platform). Check the fix doesn't just hide the error.
- **A replacement treats the old feature as the spec:** its fields, rules, permissions and edge cases.
- An intended change of behaviour is said out loud somewhere the reader of the change will see it.

## Is it right

- **Logic:** conditions, boundaries, off-by-one, operator precedence, early returns.
- **Edge values:** empty, null, zero, negative, very large, duplicates, unicode, time zones and daylight saving, rounding, text where a number is expected.
- **States:** empty, loading and error states exist and say something useful.
- **Things at once:**
  - races, and work started but never awaited;
  - a late answer from an older request overwriting a newer one;
  - cleanup when a screen, request or process goes away.
- **Writes:**
  - double submit and retries, and the same call that does work (queues, sends, charges, writes) made twice in one flow;
  - a batch that fails part-way: each item reported, nothing resent or lost;
  - the server's answer applied to the record that was actually sent.
- **Data from outside** (input, network answers, files, the environment) is validated where it comes in, not just cast. Settings are parsed once at start-up, and a bad value is refused.
- **Types that lie:** casts and assertions that hide a real case, such as a null or a missing field.
- **Identity:** text shown to users is never used as a key, a comparison or a submitted value.
- **Errors:**
  - told apart by kind and recognised by type or code, never by message text;
  - logged with context, and shown as what happened and what to do next;
  - no silent fallback to a default, a mock or stale data;
  - a thrown value that isn't an Error is still handled.
- **Growth:** a call per row, a render loop, or a list, cache or retry with no upper limit.
- **Accessibility:** labelled controls, everything works by keyboard, focus is visible and goes where expected, enough contrast.

## Does what worked still work (the impact map)

- **Every user of what changed:** imports and call sites, and the string forms too (route strings, event names, config keys, column names, message keys, style names). Use `ast-grep` for exact call sites and `rg` for string forms.
- **Changed shapes:** function and component inputs, exports, routes, request and response fields, cookies, config keys and their defaults, database columns.
- **Other repos or services that consume it:** read their side instead of guessing. Check that routes, fields, types, errors and versions agree. When both sides change, each side must keep working with the other's old version during the release.
- **Data migrations:** no long locks on big tables, old and new code both work during the release, a way back, and backfills safe to run twice.
- **Partial deletes, copies and syncs:** rows that are kept, skipped or filtered out can still point at rows that are deleted or not copied, through foreign keys (especially ones that can't be deferred), ids held in other tables, or files. Run the copy with that state present, not only on an empty or fresh database.
- **What counts as evidence** that a dependent still works:

  | Kind | Evidence |
  |---|---|
  | Logic | a test or a run that takes the dependent path |
  | UI | the screen checked: screenshots, or the repo's visual checks |
  | An API or contract | requests and responses unchanged, unless the change is about them |
  | Data | existing rows still read and write correctly |
  | Config | defaults unchanged, and every environment's value considered |
  | Dependencies | the lockfile changes only what was meant; no break in the changelog between the versions that touches the usage |

## Is it safe

- **Access:** every protected action is authorised on the server. The tenant is bound on the server and kept in every query. Ids and scope are never taken on trust from the client.
- **The checked value is the used value:** what was validated is what gets sent or stored, not a re-read or re-encoded copy.
- **Filters fail closed:** anything a security check can't read is refused, not waved through.
- **Lists a check reads are complete:** an allowlist, route table, checked-endpoint list or permission map is only as good as its entries. Every entry that takes an id or a tenant declares how that's checked, sibling entries agree, and nothing the check guards is missing from the list.
- **Injection and output:** queries, shell commands, HTML. No unsafe HTML from data, and no open redirects.
- **Secrets and personal data:** none in code, fixtures, logs, error messages or any commit.
- **Money:** whole minor units with a currency code, or a decimal type, never floating point. In client code, never compute totals the server owns.
- **Shares, prorations and reversals** of money, points or rewards are worked out over what is actually affected (the items or payments refunded, the payment types that earned it), not over the whole order. Check them with a mixed case: a split payment, a partial refund, a discount.
- **Ids** larger than the receiving side's number type can hold travel as strings.
- **Web serving:**
  - the platform's security headers;
  - the client's address taken from forwarding headers only through trusted proxies;
  - cross-site writes refused.
- **A proxy or pass-through:**
  - forwards exactly what it means to: headers, paths, and the body as it was framed;
  - can't be steered to another host;
  - doesn't leak cookies across sites.
- **Servers:** one bad request can't take the process down, requests have timeouts, and containers run as a user that can't write the code and carry no secrets.

## Is it proven

- **When there are tests:**
  - they go through the public surface and cover the error and negative cases;
  - a test's name matches what it asserts;
  - one named for a failure path actually takes that path;
  - breaking the behaviour makes a test fail.
- **Brittle tests:** fixed sleeps, reliance on order or timing, a snapshot standing in for an assertion, mocks of the very unit under test, mocks and timers not restored.
- **A check that guards the repo** (a lint rule, a custom test) can actually fail: no skip or catch turns it into a silent pass.
- **When there are no tests,** your own runs are the proof. Say what you ran and what it showed.

## Fit

- One job, one way: search for how the repo already does this before accepting a new mechanism, helper or dependency.
- A new dependency has a reason, is maintained, carries a licence the project can use, and is the package meant, not a look-alike name. Versions are pinned, AI model names included.
- Text shown to users goes through the repo's translations when it has them.
- Generated files are regenerated, not edited by hand. Exported names, routes, flags and output formats stay stable unless the change is about them.
- Risky behaviour can be switched off or rolled back.

## Clean (suggestions unless a defect)

- Scan the added lines for:
  - leftovers: debug output, test values, commented-out code, TODOs;
  - anything shaped like a secret;
  - what an agent tends to leave: suppression comments, skipped tests, snapshots updated just to go green, options or functions that don't exist in the installed version.
- Comments say why, not what.
- Docs that describe what changed are updated with it.
- Commit messages and the MR description match the change. If they don't, it's one line under Suggestions, and the goal check (SKILL.md section 2) already covers a real mismatch.
