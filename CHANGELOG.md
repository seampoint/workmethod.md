# Changes

## 1.3.0 working-draft rules (proposed)

- Add a `permission` kind for a standing permission given by a named person for a class of acts, with its scope and exclusions in `Terms` and its span in `Window`. A `decision` stays an answer about one item.
- A permission is in force from its Date until its Window ends or a later entry with the same label replaces or withdraws it; the latest such entry is its current state. A reader that reports a permission as in force names the last entry it read.
- A permission counts only when its Authority is the method owner or a person the method names for that kind of decision.
- Add an optional `Terms` field for the scope, conditions, limits and exclusions a person set, in their words, on permission, decision, commitment and change entries.
- Add an optional `Basis` field naming the permission or decision a `done` entry relied on. An earlier `done` entry is never a basis.
- Add a "Sources of record" method section naming the file, system or message that counts as the record of a fact.
- The writer order of optional fields becomes Window, Resurface, Same as, Rule, Terms, Basis, Delegate.
- Add an optional `Delegate` field on a `permission`, for a person who may decide in the giver's place for a span, such as cover while they are away. The delegate is named for those decisions while the permission is in force; a delegate's own permissions and decisions count only while the delegation is. A delegation for a span is not a method change.
- Either end of a `Window` may carry a local time on a 24-hour clock. A start without a time begins that day; an end without a time includes the whole day.
- A person is named for a decision only by a line that gives their full name as able to make it; a line that says they may not make it does not name them.
- A method may name an `Authority source:` (an approval system's authority table, for example) for authority recorded outside the method. A person the source lists for a decision, within its limits, is named for it; where a source is named, owning the method is not itself authority over items. A reader that cannot read the source lists such a permission as in force only if the source lists the person, and says to check there.
- Keep the record short: a writer adds a `note` only when it changes what the next reader must know, and routine progress needs no entry.
- An entry without a Date, a Kind and a Label is not saved.
- Readers built for 1.2 still read every entry. They treat `permission` as an unknown kind and do not report whether a permission is in force. Package version numbers are unchanged until release.

## 1.2.0 working-draft rules

- Number rules and keep each number for as long as the rule exists, so overrides, entries and reviews can cite `<method name> rule <n>` reliably.
- Let a rule carry its reason (`Because:`) and what it rests on (`Rests on:`). A reason helps a person apply a rule to a case it did not foresee; it never sets the rule aside. A good reason names what following the rule protects or gains: a failure or harm it prevents, an option it keeps open, or a better result it makes possible.
- Add fixed rules (`Fixed:`). Methods below may add to a fixed rule or make it stricter, never replace or loosen it. A reader that finds a conflict follows the fixed rule and tells the user. This narrows the nearest-method-wins rule for thresholds and limits that a team or project must not relax.
- Add an optional `Rule` field naming the rule an entry applied or departed from, written only when the act clearly turned on that rule.
- Add rule reviews to the applications in section 7.
- Readers that ignore `Rule` still read every entry. `Fixed:` changes precedence: a reader that does not know it applies nearest-method-wins and follows a nearer rule that loosens a fixed rule. A method owner cannot rely on a fixed rule until the assistants reading that tree implement this draft.
- A nearer rule counts as stricter only when every act it allows, the fixed rule also allows. Following a fixed rule over a conflicting nearer rule is recorded as a note, not as a departure.
- A removed rule keeps its line as `Removed in v<number>.` Skipping the number is not allowed, because rendered Markdown renumbers the list.

## 1.1.1 working-draft alignment patch

- Label the format the WORKMETHOD.md 1.1 working draft, since 1.1.0 added the optional Window, Resurface and Same as fields.
- Bring the open-items procedure into line with the specification on joins: a join is one step, a join to a label not in the folder or to the entry's own label is ignored and reported, and chains and loops are never followed.
- Say in the skill that only the method's owner or a person the method names closes a proposal or correction.
- Say where optional fields go: after Method, in the order Window, Resurface, Same as, then any extension fields.
- When a declared record extension is unknown and the method asks for it, add a note entry saying so.
- The specification's fields and rules, the entry format and the examples are unchanged.

## 1.1.0 working-draft record fields

- Add optional Window, Resurface, and Same as fields so a span, a raise day, and a second label can be recorded without editing an earlier entry.
- A decision closes a proposal or correction only when it is dated at or after that entry.
- Teach readers and the open-items procedure to use the fields. This package does not define an attention product.
- A Same as join is one step: chains, loops and joins to a label not in the folder are ignored and reported.
- A writer never gives a proposal or correction the same Date as a decision it follows.
- Minor version: new optional record fields are a format addition. Readers that ignore them still read every entry.

## 1.0.2 working-draft packaging patch

- Rename the standalone attribution file to NOTICE.txt without changing its contents, and reject unsupported or hidden resource filenames in source checks.
- Package the standalone skill inside one workmethod-md folder for native Claude uploads.
- Keep instruction behavior and the WORKMETHOD.md working-draft format unchanged. Claude web native import, file operations and the independent snapshot audit completed in one isolated trial; behavioral gaps remain as documented in docs/qualification.md. Previously released assets remain unchanged.

## 1.0.1 publication candidate

- Distinguish package version from working-draft format status and remove the universal vendor-retention assurance.
- Align reader recognition with compatible two-line headers while requiring all three header lines for newly written methods.
- Align owner-controlled method changes: no autonomous edits, exact confirmation, versioning, readback and recording.
- Clarify item-level labels, the Due exception for changed commitments, coverage disclosures, canonical destinations, host-memory conflicts and unavailable practices.
- Include standalone NOTICE attribution and explicit qualification/known-limit documentation.
- Preserve the example method and record contents. No new Resurface field, cross-tree join or automatic CRM activation is introduced.

## 1.0.0 private draft

Initial specification, standalone skill, starter template, fictional examples and plugin manifests. Subsequent private refactoring split procedure references and clarified when record rules must be loaded.
