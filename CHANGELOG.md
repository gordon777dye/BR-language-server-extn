# Changelog

Each release is on the repository's
[Releases page](https://github.com/gordon777dye/BR-language-server-extn/releases), with its `.vsix`.

## 0.1.9 — 2026-12-15

- **A large workspace no longer runs the server out of memory.** brls held every file's full
  analysis, about 60 times the size of its source, and a workspace of 1,744 files (86 MB) crashed
  it while it was indexing. Now it keeps only each file's `LIBRARY` lines (`DEF LIBRARY` headers
  included), analyses in full the programs those statements name (without their line numbers)
  and the files you have open, and analyses any other file only when a request needs it: find
  references, call hierarchy and rename read the callers from disk and drop them afterwards. The
  same workspace now indexes in about 4 seconds and the server stays under 500 MB. Typing a
  `LIBRARY` statement that names a new program analyses that program at once. Workspace symbol
  search no longer lists labels, or functions other than `DEF LIBRARY`, in files that are neither
  open nor named by a `LIBRARY` statement.
- **When the server stops, VS Code says so,** with **Restart BR Server** and **Show Output**
  buttons, instead of leaving compile and the other BR commands to fail with "Client is not
  running". A command asked of a stopped server offers the same restart, and **BR: Restart
  Server** now works after a crash.
- **BR 5.05 FORM formats:** unsigned binary `U` (1, 2, 4 or 8 bytes), `UL` and `UH` (2, 4 or 8),
  8-byte `B`, `BL` and `BH`, and `FD 10` with up to 18 decimal places. `FD 8` keeps at most 16;
  each wrong width or place count is BR's error 1006.
- **A number literal of more than 15 significant digits is warned of (new rule `long-literal`,
  setting `br.diagnostics.longLiteral`).** From BR 5.05 such a literal is held inexact and compares
  with a tolerance; `VAL("...")` keeps every digit.
- The bundled `brconfig.brls` turns on `OPTION 45` (old style window on a field), the one legacy
  option it lacked.
- The extension has an icon, and its page in VS Code shows the README.

## 0.1.8 — 2026-12-10

- **Hover and help carry the latest BR 5.04 reference text:** error 2117 ("The program did not
  load completely") has its page, errors 304, 1030 and 1036 describe what BR 5.04 adds (a
  structure parameter given something else, `FD` fields), and FORM's `ZD` format says how it is
  stored: one digit a byte, a negative number's last digit overpunched.

## 0.1.7 — 2026-12-09

- **A numeric array section in parentheses is an array where a function takes one,** as BR reads
  it with `OPTION 88` on: `SUM(N(5:8))`, `SRCH(N(5:8),70)`, `UDIM`, `AIDX` and `DIDX` no longer
  report error 1042.
- **An array where a value is owed is reported with BR's own error (new rule `array-as-value`).**
  `N(5:8)`, `N[5:8]` or `MAT N` as a value is 1026 in LET, PRINT, WRITE, READ and INPUT (1030 where
  a string is wanted), 1040 in IF and FOR, 1006 in ON and FIELDS, and 1000 in DO, LOOP and RESTORE.
  In a PRINT, INPUT or WRITE list an array inside a function's arguments is typed by its elements:
  `PRINT LEN(MAT N)` is 1042, as in BR. Arrays passed to a user function are left alone.
- **READ and CHAIN cite BR's codes by position.** In a READ with no file number, a function call or
  an array as the first item is 4100, and 1032 later; in CHAIN, the first argument after the
  program name is 1000 and a later literal or function call 1032.
- **CALL is reported as BR reports it:** a reserved name with no function or statement behind it,
  error 1042 (`CALL X(1)`, `LET X=CALL`, `CALL=5`), or 1000 as the first statement after THEN or
  ELSE. Before, brls said only that something was unexpected.
- **A function defined inside a block (1131, new rule `def-in-block`).** A DEF — one-line or
  multi-line, DEF LIBRARY too — reached while a FOR, DO, block IF or SELECT is open, or an FNEND
  reached while a block begun inside the function is still open, is error 1131 from BR's check of
  the whole program. Reported once for each block.
- **FNEND with no DEF open (306, new rule `fnend-without-def`)**, such as a second FNEND, or one
  after a single-line DEF, and **FNEND in a THEN clause (1130, new rule `fnend-in-then`)**. FNEND
  after ELSE, and END DEF after THEN, still end the function, as in BR.
- **Completion after `EXIT FOR ` and `EXIT SELECT `** knows the statement is complete. Before, it
  offered nothing at all.
- Each case above was checked against the kit's BR 5.04.

## 0.1.6 — 2026-12-05

- **Subscripts in brackets (BR 5.04).** `A[3]`, `M[1,2]`, `DIM A[5]`, `MAT A[10]`, a section
  with no `MAT` before it (`PRINT NAMES$[1:5]`, `MAT A[1:2]=A[3:4]`), and an element's substring
  `NAMES$[2](1:1)` all parse as BR 5.04 reads them. Brackets after a function are reported as BR
  reports them (`FNT[2]` 1026, `VAL["1"]` 1042), and so is a substring in brackets, `A$[3][2:3]`.
  **New setting `br.option88`** (on by default) says the program is compiled with configuration
  `OPTION 88` on, which still accepts subscripts in parentheses. Off, brls reports each one with
  BR's error 1137 — `A(3)`, `DIM A(5)`, `MAT A$(2:5)`, `MAT A = B(1:3)` — and leaves substrings
  such as `A$(2:3)` alone; `brls -check -option88=false` does the same. Checked against the kit's
  BR over 176 QSMRP programs: every 1137 BR reports, brls reports on the same statement.
- **STRUCT (BR 5.04).** `STRUCT CUST@ NAME$, MAT ADDR$, BAL, ADR@` parses, and so do member paths
  (`CUST@.ADR@.ZIP$`, `C@.BAL`), members by position (`CUST@[2]`, `CUST@[NAME$]`), sections
  (`CUST@[NAME$:BAL]`) and structures passed to functions. As the line is read: a whole structure
  or a section where it is not a value (1136: `LET X=CUST@`, `PRINT MAT CUST@`,
  `FNX(CUST@[1:2])`), a STRUCT after another statement (1100) or with nothing after its name
  (1026). From the whole program, as BR's check before the first line does: a member path the
  structure does not have, or a structure no STRUCT declares (213), and a STRUCT whose name lacks
  `@`, a structure declared twice, a member named twice, a structure that contains itself, or a
  member only STRUCT names (214) — new toggle `br.diagnostics.structures`. A structure is a symbol:
  find-references and rename reach every path that starts from it, and `C@.BAL` in a function is
  a use of its parameter `C@`.
- **A structure member of the wrong type (215), and a structure parameter given something else (304).**
  Where a number is wanted, `CUST@[1]` whose first member is a string — or an array, or a structure —
  is error 215, and the same where a string is wanted; so is `MAT T@ = S@` when one position pairs
  members of different kinds, and a MAT between a structure and an array. Reported when the position
  is a number written out or a member's name (`CUST@[NAME$]`); new rule `struct-member-type`, under
  `br.diagnostics.structures`. A number, a string, a literal or a member such as `S@.A` passed for a
  structure parameter, `DEF FNX(C@)`, is error 304 (`argument-type`), and so is a structure passed
  for any other parameter (BR 5.05); a member structure, `S@.T@`, is a structure. Each case checked against BR 5.05 by br50's `br/parsetest/structtest.py`.
- **A string where a number is wanted is error 1026, as in BR.** `12+M$`, `M$*2`, `-M$`,
  `Q AND M$` and `12+(M$="B")` passed brls and fail BR's LOAD. The last looks like a comparison
  but is not one: outside IF, WHILE and UNTIL a single `=` assigns, so `(M$="B")` stores "B" in
  `M$` and yields a string. The message says to write `==`. A string that runs on into a
  comparison is still accepted, as BR accepts it (`12+OPTION$(18)=="B"`,
  `(D$:=FND$(X)=="Y")`). A LET's two sides are now typed for any value, not only a name or a
  literal: `P=STR$(Q)` and `A$=LEN(B$)` are reported as BR reports them (1026, 1030). Checked
  against BR 5.04's LOAD … SOURCE CHECK on 75 lines, and across the QSMRP corpus, where it
  reports nothing BR loads.
- **`^` raises to a power, as `**` does (BR 5.04),** with the same grouping notes (`2^3^2` is 64,
  `-2^2` is 4). It was reported as error 1026.
- **DIR (BR 5.04)** takes several names (`DIR *.brs,*.prc -T`) and the words `PATHS` and `FILES`,
  anywhere in its operands; under `-O` they are error 1006, as in BR.
- **Language data from BR 5.04:** the STRUCT keyword and its abbreviation `STR` (STOP is now
  `STO`), and the pages of the new errors 214, 215, 1136 and 1137.
- **An error that a file has a character with no CP437 code says where it is:** the line, the
  column and the character (`'’' (U+2019)`), for Compile on save, Show Lexi Expansion and `brls`'s
  Lexi commands.
- **SELECT CASE, EXIT FOR and CONTINUE DO/FOR (BR 5.04).** These now parse as BR 5.04 reads them,
  and brls checks them as BR's check before a program runs does: a `CASE` or `END SELECT` with no
  open `SELECT`, or inside an `IF`, `DO` or `FOR` within it (1128); a `SELECT` never closed, or an
  `END IF` where `END SELECT` is due (1133); a `CASE` after `CASE ELSE` (1129); a `CASE` value of
  the other type from its `SELECT` (1132); `ELSE` inside a `SELECT` (1125); an `EXIT` or `CONTINUE`
  outside any block of its kind (1126, 221, 1128); and a `LOOP` or `NEXT` that a `CONTINUE` goes to
  and that shares its line (1134). As a line is read: a statement after `SELECT` (1100), a `CASE`
  that does not start its line or has more than two terms with an operator (1129), and anything
  but another `END` after `END IF` or `END SELECT` (1102). Before, brls rejected most `CASE`
  values and warned that the rest compiled and did nothing, which was true before 5.04. A `SELECT`
  folds as a whole and each `CASE` as a branch, and there is a `select` snippet.
- **`CASE` is the keyword only with a blank after it,** as in BR 5.04: `CASE = 1` is a `CASE`
  statement (outside a `SELECT`, error 1128), while `CASE=1` and `CASE(1)=2` are assignments to a
  variable named `CASE`. brls read `CASE = 1` as an assignment.
- **`SELECT (1+2)` and the like are no longer rejected:** a parenthesised numeric expression where a
  string or a number may stand was read as a broken string.
- **The language data is read from BR 5.04's keyword lists,** which BR now keeps in one file. New:
  the `CHECK` qualifier (`LOAD … SOURCE CHECK`).
- **FORM's `FD` format (BR 5.04),** a decimal number in 8 bytes: `FD 8`, or `FD 8.d` with d from 0
  to 99 or a variable. Any other width, or more places, is reported with BR's error 1006. Before,
  every `FD` was rejected.
- **Documentation follows the sense of a word, not just its spelling.** Completion in an
  `EXECUTE` string documents a command's operands as what they are to the command: `CHECK` after
  `LOAD … SOURCE` points at LOAD's SOURCE CHECK, where it was described as the CHECK box among the
  screen controls. Hover and completion on a clause keyword show its own topics: the `NEXT` in
  `READ #1,NEXT` is no longer described as the FOR loop's, nor `TRACE ON`'s `ON` as the ON
  statement. `brls -keyword` lists each sense's own topics the same way.
- **Hover and help describe BR 5.04:** `SELECT` and `CASE` have the SELECT CASE topic, `EXIT FOR`
  and `CONTINUE DO`/`FOR` the loop reference, `FD` the FORM reference, and the new errors 1128,
  1129, 1132, 1133 and 1134 their pages.
- **Lexi treats comments as the original Lexi does**, in every dialect: a comment line ending in
  an operator (`*/`, a lone `/*`) joins the next line; a template string inside `/* … */` is
  translated; and a `#SELECT#`, `#CASE#`, `#CASE ELSE#` or `#END SELECT#` inside a `!` comment is
  acted on, so commenting one out with `!` does not remove it (one that only mentions a directive
  is left as written). These were part of the `legacy` dialect key. The FileIO and ScreenIO masters
  and ClockWorks' programs now expand byte for byte as the original expands them.
- **Every Lexi tool from the command line.** What the original Lexi's `fnApplyLexi`,
  `fnUndoLexi` and its editor tools do, `brls` now does too, with the editor's own code:
  `-expand` (the BR a file expands to; `-map` writes the original's source map, `-nomarkers`
  leaves out BR's line-count markers), `-addnumbers` and `-stripnumbers` (to stdout, `-o FILE`,
  or back to the file with `-w`), `-compile` (Lexi expanded first, BR's error on the source
  line), `-run`, and `-extract` (a compiled program's source; `-strip` takes the numbers out).
  `-lexi FILE` names the dialect for all of them. Files are written as BR reads them: CP437,
  CRLF.
- **`brls -check` and `brls -e` read Lexi source,** as the BR it expands to, as `-workspace` and
  the editor do: each finding on its source line with the BR line number it becomes. Before,
  they read Lexi as BR and reported every `[[name]]` and directive as a syntax error.
- **`brls -help` explains how to run brls:** a usage summary of each mode — the language server
  (no flags), `-check`, `-e`, `-workspace`, `-keyword`, `-next`, `-dap`, and the Lexi and BR
  commands above — with examples and the exit status, before the list of flags.
- **The bundled BR runs with the legacy options** (`br/brconfig.brls`), which put back what BR
  4.33 to 5.04 changed: `OPTION 6`, `8`, `22`, `51`, `77`, `79 3`, `81`, `84 0`, `86`, `88` and
  `CONSOLE OFF`. Among them, `OPTION 22` makes `INDEX` and `OPEN KFNAME=` create Btree rather than
  Btree2 indexes, `OPTION 51` stops deleted records being reused, and `OPTION 86` keeps comparisons
  with single-quoted literals exact. A `br.run.*` setting, `$BR_AI_UTIL`/`$BR_AI_USER` or the kit's
  configuration still takes precedence.

## 0.1.5 — 2026-12-01

- **Compile works without the kit.** The extension now ships a BR (`br/`: the x64 Release server,
  the client DLL it loads, and `brconfig.brls`). *Compile*, *Run* and the other BR commands use it
  when no `br.run.*` setting, `$BR_EXE`/`$BR_AI_UTIL`/`$BR_AI_USER`, or `context\dev\tools` names
  one. Before, an application without `context\` got "cannot find BR". The bundled configuration
  sets `OPTION 60`, so what it compiles loads in BR 4.3. With no `context\`, relative `br.run.*`
  paths are taken from the workspace folder.
- **A `br` task type**, so *Run Build Task* (Ctrl+Shift+B outside a BR editor) and `tasks.json`
  can compile: `{ "type": "br", "command": "compile", "file": "${file}" }`, or with no `file` the
  active editor's. Lexi files are expanded first, as *Compile* does. The task's terminal shows the
  result as `file:line`. In a BR editor, Ctrl+Shift+B still compiles straight away.
- **The bundled BR is under the Business Rules License Agreement,** included as `br/LICENSE.md`
  and in `THIRD-PARTY-NOTICES.md`.

## 0.1.4 — 2026-11-25

- **Command options are checked as BR checks them,** in `EXECUTE` strings. Each command takes only
  the options its handler in BR reads, and one it doesn't is reported with BR's error: `COPY a b -A`
  and `FREE x -A` (1006, BR 5.03), `RENAME a b -R`, `MOVE a b -D`, `DIR -X`, `SEARCH x a.txt -L -C`,
  `INDEX … RE` (7605: a keyword needs three letters), `STATUS -Q` (1000), and `SYSTEM -W` and
  `SYSTEM +64` (4501, BR 5.03). A name after an option is reported too, since BR reads it as one. A
  command with no options reads a dash word as a word (`AUTO -5`).
- **Lines BR accepts are no longer reported:** `COPY`, `RENAME` and `MOVE` with one name;
  `PROTECT f BOGUS` and `SORT a b`, whose extra words BR ignores; anything after `MKDIR`, `RMDIR`
  and `VERIFY`. `INDEX` takes `SHRI`.
- **`BREAK … AFTER n`** (BR 5.03) is checked in `EXECUTE` strings: `BREAK TOTAL AFTER 5`,
  `BREAK 1200 AFTER 99 IF X>0`, `BREAK AFTER 2 IF X>100`. A system function after `BREAK`
  (`BREAK LEN`) and `DEBUG STEP OUT` check clean too.
- **FileIO layouts that share a prefix** are reported. Each one gets a warning on its prefix
  that names the others, because a subscript is a layout's prefix and a field's name, so the
  same field name in two such layouts would be one subscript for two fields. This shows in the
  editor, where an edit to one layout updates the others that are open, and in `-workspace`.
- **FileIO subscripts that name no field** are warned about (`unknown-subscript`). A numeric
  variable whose name starts with a layout's prefix but names none of its fields, such as `CO_NAMX`,
  is reported on the line you're typing. **BR: Show All Errors** reports them across the whole
  program until you close it. It checks only the program it's given. The check isn't always on,
  because a program being moved to FileIO can still have variables of its own with those prefixes.
  Setting: `br.diagnostics.fileioSubscripts`.
- **FileIO layouts are coloured** with the same kinds as BR source, so a theme colours both alike.
  Field names and key segments are variables. The prefix is a namespace and FORM codes are types.
  File names and date masks are strings, and what FileIO never reads is a comment. Descriptions
  aren't coloured. Semantic colouring is now on by default for layouts and BR source.
- **FORM codes in BR source are coloured,** as types with their sizes as numbers. This covers
  `FORM` statements and `USING "FORM …"` strings.
- **Column 4 completion follows the field's type.** A numeric field is offered `DATE(Days)`. A
  string field is offered `DATE(cymd)`, `DATE(ymd)`, `DATE(mdy)` and `DATE(mdcy)`.
- **Hovering in a layout** says what the part under the cursor is: the field, the key segment, or
  the column.
- **More layout checks**, from Appendix A of ONBOARDING.md:
  - `DATE(serial)` in column 4 is a warning, because it isn't a day number to FileIO;
  - so is a date mask on a numeric field, which should hold a BR day number, `DATE(days)`;
  - and a mask on a string field that lacks a year, a month or a day, since BR takes the missing
    part from today's date;
  - a key segment's `(start:end)` that runs past its field is a warning;
  - Information notes cover a description over 80 characters, column 4 text that FileIO ignores
    (including a subscript written there), and column 5 text that isn't a byte range.
- **A variable given a value by `READ`, `REREAD`, `INPUT`, `LINPUT` or `RINPUT`** is now
  highlighted as written there, as a `LET` target is. It was highlighted as read.

## 0.1.3 — 2026-11-24

- **Debugging (beta).** BR programs can now be debugged in VS Code and in Cursor. Give
  `DEBUG LISTEN` in BR, then start **Attach to BR**. You get:
  - line breakpoints, placed by BR's line numbers after Lexi processing;
  - conditions, hit counts and logpoints;
  - breakpoints by name: a function, a variable or a label;
  - stopping on errors;
  - stepping;
  - the call stack across `GOSUB`s, functions, libraries and `CHAIN`;
  - variables, watch and hover;
  - BR commands typed in the Debug Console as `BR <command>`.

  It needs a BR 5.03 build that has the new debugger messages, on Windows. The README's new
  **Debugging** section covers both editors, BR's limits, and the parts not yet tested.
- **TRACE (BR 5.03).** brls checks and completes BR 5.03's new forms of the statement.
  - **The modes** `LINES`, `LABELS` and `PRINT` can be given in any order, then `OFF`, or `ON`. A
    bare `TRACE`, which now means `TRACE ON`, is accepted.
  - **A trace file:** `>file` or `>>file` comes last. An unquoted name runs to the next blank and
    is the file's name as written, so `>F$` names a file and isn't taken for the variable. A
    quoted name may be a string expression.
  - **On the console,** the trace options of `RUN` and `GO` in `EXECUTE` strings are checked:
    `RUN TRACE LABELS >t.txt`, `GO TRACE PRINT OFF`.
- **FORM specifications.** In a `FORM` statement, or a `USING "FORM …"` string, the format codes
  (`C`, `PD`, `PIC(` …) are offered where a specification begins. Hovering over a code describes
  it.
- **FileIO layouts** have four more checks:
  - a key suffix other than the letters `U`, `Y`, `B` and `P` is an error;
  - a `B` or `P` suffix on a field whose FORM isn't binary or packed decimal is a warning;
  - a repeat factor in a layout row (`4*C 30`) is an error, because each field needs a row of its
    own;
  - a byte range in column 4, which is the date-format column, is a warning, since FileIO never
    reads it.
- **`WAIT=` is spelled as BR spells it** in completion and in messages. It was shown as `WAITEQ`.
  Hover now shows `WAIT=` in the syntax of `READ`, `WRITE`, `CLOSE`, `PRINT`, `INPUT`, `LINPUT`,
  `RINPUT`, and `INPUT`/`RINPUT` `FIELDS` and `SELECT`.
- **Hover links for clause keywords follow BR's exact spelling.** For example, `WAIT` and `WAIT=`
  are no longer taken for each other, and `KEY=` no longer stands in for `KEY>=`. `RESERVE` and
  `RELEASE` link to the file statements.
- **A name over 30 characters** is reported with its length. The message notes that a `$` isn't
  counted. A function name that is too long used to be reported as "every BR function name
  begins FN"; it is now reported as too long.
- **`COUNT`, `DATA`, `NOCOUNT` and `NODATA` are no longer offered as RUN and GO command qualifiers.** BR's
  table no longer has them.
- **Error descriptions:** 4178 is new (a restricted session's client didn't log in in time), and
  4156's description now says when BR raises it: from a console client, or in local mode where
  BR can't open a new session (a Mac).
- **`LIBRARY` names stay correct when workspace folders change.** brls matches a `LIBRARY` name to
  a file by the file's path within the workspace folder that holds it. That name was worked out
  when the file was first read, so adding or removing a folder could leave it out of date until
  the server restarted. Each file's name is now worked out again when the folders change. A file's
  name changes only in these cases:
  - **An open file that a newly added folder holds** is now named by its path within that folder.
    The same goes for a file in a folder added inside another one.
  - **An open file from a folder that was removed** is named by its path within a folder that
    still holds it, if one does, and otherwise by its full path.
  - **A file kept under its full path because of a clash** gets its short name back when the
    other file goes. A clash is two folders that each hold, say, `lib/x.brs`.

  No file on disk is renamed.
- **Colouring sends only what changed.** When the editor asks for it, brls sends the changes to
  the semantic colouring rather than the whole file's.
- **`br.trace.server`** now also records brls's responses and how long each request took. At
  `verbose` it records the result or the error too.

## 0.1.2 — 2026-11-22

- **The SEARCH command (BR 5.03)** is recognised in `EXECUTE` strings: its attributes, pattern
  (a word, a quoted string or a `/regex/`), file names, options and redirection are checked and
  completed. `SE`, its abbreviation, is no longer reported as an error.
- **`HELP$`** takes BR 5.03's third argument, `"BROWSE"`. With three arguments the second must be a
  string, and a number there is reported, as BR refuses it.
- **TYPE, COPY, MOVE and RENAME** with several file names are no longer reported as errors.
- **Hover links** go only to what documents the word as it is used. The `DATE` function no longer
  links to the `DATE` configuration statement, nor `POS` the function to the `POS` format code.
- **`BTREE_VERIFY`**, which BR 5.03 removed, is no longer offered as a STATUS topic.
- **Installing in Cursor** is described in the README.

## 0.1.1 — 2026-11-20

- **Your own Lexi dialect.** A project can have its own `lexi.json`, the file that spells every word
  Lexi recognises and everything it writes. **BR: Create lexi.json (Lexi dialect) in the Workspace**
  starts one from the built-in dialect; the `br.lexi.dialect` setting names another file. brls reads
  it again whenever it changes. The dialect also decides which files count as Lexi, the numbers Add
  and Strip Line Numbers use, and the words the Lexi snippets insert.
- The dialect file needs to hold only what it changes: the rest keeps the built-in values.
- A dialect file brls can't use is marked with an error on the file itself, at the key or rule
  concerned, including a misspelled key.

## 0.1.0 — 2026-11-20

The first release.

- BR language support from the brls language server: diagnostics, completion, snippets, signature
  help, hover, parameter-name hints, go to definition, references, highlights, rename, outline,
  workspace symbols, call hierarchy, document links, folding, expand selection, semantic colouring
  and quick fixes.
- Line numbers: the next number on Enter, and **BR: Add Line Numbers** / **BR: Strip Line
  Numbers**.
- Lexi source checked as the BR it becomes, and **BR: Show Lexi Expansion**. The original Lexi is
  used instead when the `crs-dev.vslang-br` extension is installed and disabled.
- Running BR from the editor: compile, run, compile on save, view compiled programs, decompile,
  search compiled programs, and BR's runtime information.
- FileIO layouts: diagnostics, hover, outline and formatting, and their subscript constants in BR
  source.
- Servers bundled for 64-bit Windows and 64-bit Linux.
