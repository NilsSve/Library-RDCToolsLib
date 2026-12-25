<!-- Written by DFUnitTestBuilder 2026-12-25. It writes this file again at its next run: change the stubs, not this file. -->
# Filling in the DFUnit test stubs of RDCToolsLibDev26.0

Instructions for an AI coding tool asked to fill in the test stubs in this folder. Claude Code reads them
through `CLAUDE.md` beside this file; Codex, Copilot, Cursor and others read `AGENTS.md` itself.

DFUnitTestBuilder (https://github.com/NilsSve/DFUnitTestBuilder) wrote a DFUnit test stub for each of the
riskiest methods no test calls. A stub declares the method's parameters, calls the method, and is skipped with
`Send Skip "...: TODO ..."`. It proves nothing until it is filled in: real values, the expected result.

- The workspace: `C:\Projects\DF20\Libraries\RDCToolsLib\RDCToolsLibDev26.0.sws`
- The stubs: `C:\Projects\DF20\Libraries\RDCToolsLib\DFUnitTests\Stubs\` - one `o<File>-Tests.pkg` per source file
- The test program: `C:\Projects\DF20\Libraries\RDCToolsLib\AppSrc\UnitTests.src`

## The methods, riskiest first

Work from the top. Each method's stub is the procedure `Test_<method>` in the stub file of its source file.

1. `SuggestionsFindIncremental` (class cSuggestion_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 288 - 64 lines, 9 decisions, called from 1 place
2. `CrystalConnectionProperty` (class cCrystalDbAutoConnect) - AppSrc\cRDCCrystalDbAutoConnect.pkg, line 268 - 22 lines, 3 decisions, called from 4 places
3. `Initialize_StatusPanel` - AppSrc\RDCStatpnl.pkg, line 194 - 20 lines, 2 decisions, called from 6 places
4. `ShowSuggestion` (class cSuggestion_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 217 - 32 lines, 4 decisions, called from 2 places
5. `SuggestionsSQLFullText` (class cSuggestion_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 426 - 47 lines, 6 decisions, called from 1 place
6. `SuggestionsValidation` (class cSuggestion_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 505 - 41 lines, 6 decisions, called from 1 place
7. `AdjustSuggestionListSize` (class cSuggestionControl_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 665 - 21 lines, 3 decisions, called from 2 places
8. `OnSuggestionTimer` (class cSuggestionControl_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 867 - 29 lines, 5 decisions, called from 1 place
9. `OnSelectSuggestion` (class cSuggestion_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 597 - 27 lines, 5 decisions, called from 1 place
10. `OnFindSuggestions` (class cSuggestion_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 563 - 26 lines, 5 decisions, called from 1 place
11. `SuggestionsFindFullText` (class cSuggestion_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 378 - 31 lines, 4 decisions, called from 1 place
12. `Key` (class cSuggestionControl_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 826 - 16 lines, 3 decisions, called from 2 places
13. `SelectSuggestion` (class cSuggestionControl_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 725 - 13 lines, 2 decisions, called from 2 places
14. `UpdateStatusBar` - AppSrc\RDCStatusPanel.pkg, line 410 - 9 lines, 1 decision, called from 8 places
15. `DeActivateSuggestionList` (class cSuggestionControl_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 784 - 3 lines, 1 decision, called from 8 places
16. `OnInitializeReport` - AppSrc\cRDCCrystalDbAutoConnect.pkg, line 431 - 33 lines, 6 decisions, no call found in the selected files
17. `ParentForSuggestion` (class cSuggestionControl_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 749 - 12 lines, 3 decisions, called from 1 place
18. `CreateSuggestionTimer` (class cSuggestionControl_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 852 - 9 lines, 2 decisions, called from 2 places
19. `Add_Suggestion` (class cSuggestion_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 279 - 5 lines, 1 decision, called from 4 places
20. `CheckForCrystalRDC` (class cCrystalDbAutoConnect) - AppSrc\cRDCCrystalDbAutoConnect.pkg, line 322 - 19 lines, 2 decisions, called from 1 place
21. `DoPercentageAdvanceBy` - AppSrc\Working.pkg, line 46 - 15 lines, 1 decision, called from 2 places
22. `ShowSuggestions` (class cSuggestionControl_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 694 - 14 lines, 2 decisions, called from 1 place
23. `OnFindSuggestions` (class cRDCCJGridColumnSuggestion) - AppSrc\cRDCCJGridColumnSuggestion.pkg, line 245 - 13 lines, 2 decisions, called from 1 place
24. `CheckCrystalEnvironment` (class cCrystalDbAutoConnect) - AppSrc\cRDCCrystalDbAutoConnect.pkg, line 304 - 10 lines, 2 decisions, called from 1 place
25. `ActivateSuggestionList` (class cSuggestionControl_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 770 - 10 lines, 1 decision, called from 2 places
26. `AddVersionInfo` (class cCrystalDbAutoConnect) - AppSrc\cRDCCrystalDbAutoConnect.pkg, line 370 - 29 lines, 4 decisions, no call found in the selected files
27. `FindSuggestions` (class cSuggestionControl_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 712 - 8 lines, 1 decision, called from 2 places
28. `Up` (class cSuggestionControl_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 811 - 3 lines, 1 decision, called from 2 places
29. `Down` (class cSuggestionControl_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 818 - 3 lines, 1 decision, called from 2 places
30. `Crystal_ADO_Settings` (class cCrystalDbAutoConnect) - AppSrc\cRDCCrystalDbAutoConnect.pkg, line 240 - 17 lines, 1 decision, called from 1 place
31. `CheckForCrystalCDO` (class cCrystalDbAutoConnect) - AppSrc\cRDCCrystalDbAutoConnect.pkg, line 348 - 14 lines, 1 decision, called from 1 place
32. `OnWindowsHook` (class cSuggestionHookMouse) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 58 - 14 lines, 2 decisions, no call found in the selected files
33. `OnKillFocus` (class cSuggestionControl_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 794 - 11 lines, 2 decisions, no call found in the selected files
34. `EnableCancelButton` - AppSrc\RDCStatusPanel.pkg, line 348 - 6 lines, 1 decision, called from 1 place
35. `SetStatusMsg` (class cCrystalDbAutoConnect) - AppSrc\cRDCCrystalDbAutoConnect.pkg, line 407 - 3 lines, 1 decision, called from 1 place
36. `PopupStatusPanel` (class cCrystalDbAutoConnect) - AppSrc\cRDCCrystalDbAutoConnect.pkg, line 413 - 3 lines, 1 decision, called from 1 place
37. `IsEnabled` - AppSrc\cRDCDbRichEditor.pkg, line 82 - 3 lines, 0 decisions, called from 8 places
38. `EncodeString` - AppSrc\Base64Functions.pkg, line 64 - 26 lines, 1 decision, no call found in the selected files
39. `DecodeString` - AppSrc\Base64Functions.pkg, line 93 - 23 lines, 1 decision, no call found in the selected files
40. `Progress_Bar_Overall_Visible_State` - AppSrc\RDCStatusPanel.pkg, line 223 - 3 lines, 0 decisions, called from 4 places
41. `Progress_Bar_Overall_Visible_State` - AppSrc\RDCStatusPanel.pkg, line 340 - 3 lines, 0 decisions, called from 4 places
42. `CreateConnectionString` (class cCrystalDbAutoConnect) - AppSrc\cRDCCrystalDbAutoConnect.pkg, line 223 - 12 lines, 1 decision, no call found in the selected files
43. `Define_cSuggestion_mixin` (class cSuggestion_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 193 - 14 lines, 0 decisions, called from 2 places
44. `SafeSetFieldValue` (class cSuggestion_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 265 - 9 lines, 0 decisions, called from 2 places
45. `ShowSuggestion` (class cShowSuggestion) - AppSrc\cRDCSuggestionsBaseClasses.pkg, line 122 - 8 lines, 0 decisions, called from 2 places
46. `OnIdle` - AppSrc\Working.pkg, line 68 - 8 lines, 1 decision, no call found in the selected files
47. `OnWindowsHook` (class cSuggestionHookKbd) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 87 - 6 lines, 1 decision, no call found in the selected files
48. `Define_cSuggestionControl_mixin` (class cSuggestionControl_mixin) - AppSrc\cRDCWinSuggestionMultiColumn.pkg, line 652 - 6 lines, 0 decisions, called from 2 places
49. `Progress_Bar_Visible_State` - AppSrc\RDCStatusPanel.pkg, line 200 - 3 lines, 0 decisions, called from 2 places
50. `Progress_Bar_Visible_State` - AppSrc\RDCStatusPanel.pkg, line 329 - 3 lines, 0 decisions, called from 2 places
51. `OnSelectSuggestion` (class cRDCCJGridColumnSuggestion) - AppSrc\cRDCCJGridColumnSuggestion.pkg, line 264 - 9 lines, 0 decisions, called from 1 place

## Methods that need more tests

Many branches, few tests: a test calls each of these methods, but it has more branches - every `If`, `Else If`,
`Case`, `While`, `For` and `Repeat` - than tests that call it by name. Most branches per test first. When asked to
add more tests, for each method:

1. Read the method, its callers, and the tests that call it now, until you know which ways through it they take.
   List the method's own `If`, `Else If`, `Case` and loop lines, and which of them no test reaches yet.
2. Add a test for each way no test takes yet: each branch on that list first, then the edge values (zero, empty,
   the limit and one past it), the error paths. One case per test procedure, with its own name and its own
   `{ Published = True }`, beside the tests it has now - in the test file named, or the one that tests its class.
   One empty-input test is not enough for a method with many branches: it tries the easiest way only. Write as
   many tests as the method has branches no test takes - a method listed here has dozens.
3. Do not add a test that only repeats one there is. A way that cannot be reached from a test - it needs the
   network, a dialog, or a method the builder's list of methods no test can run names - leave it, and say so;
   never fill it with an assert that cannot fail (rule 2 of How to fill in a stub).
   A method whose tests try every way worth trying: leave it - after 2 rounds that add no test for it, it leaves this list.
4. Compile and run the tests after each method. A new test that fails because the code is wrong stays failing,
   marked `// Shows a bug:` - rule 5 of How to fill in a stub. Never change the code under test.
5. Only these methods in one run: the change stays small enough to review.

1. `SubRepairAllFiles` (class cDatabaseFunctions) - AppSrc\cDataBaseFunctionsClass.pkg, line 470 - 23 decisions, 1 test calls it - its tests: `DFUnitTests\oDataBaseFunctionsClass-Tests.pkg`
2. `ProcessExitCode` (class cRDCAsyncProcess) - AppSrc\cRDCAsyncProcess.pkg, line 174 - 3 decisions, 1 test calls it - its tests: `DFUnitTests\oRDCAsyncProcess-Tests.pkg`
3. `OnCreateColumn` (class cCJGridColumnButton) - AppSrc\cRDCCJGridColumnButton.pkg, line 93 - 5 decisions, 4 tests call it - its tests: `DFUnitTests\oRDCCJGridColumnButton-Tests.pkg`
4. `CheckCollatingSequence` (class cDatabaseFunctions) - AppSrc\cDataBaseFunctionsClass.pkg, line 75 - 5 decisions, 4 tests call it - its tests: `DFUnitTests\oDataBaseFunctionsClass-Tests.pkg`
5. `IsProcessRunning` (class cRDCAsyncProcess) - AppSrc\cRDCAsyncProcess.pkg, line 150 - 2 decisions, 1 test calls it - its tests: `DFUnitTests\oRDCAsyncProcess-Tests.pkg`
6. `Construct_Object` (class cDbGridContext_mnu) - AppSrc\cRDCDbCJGrid.pkg, line 159 - 6 decisions, no test calls it by name - the tests reach it only through other methods
7. `Construct_Object` (class cGridContext_mnu) - AppSrc\cRDCCJSelectionGrid.pkg, line 149 - 4 decisions, no test calls it by name - the tests reach it only through other methods
8. `CreateProcessWEf` - DFUnitTests\UnitTestProcesses.pkg, line 47 - 3 decisions, no test calls it by name - the tests reach it only through other methods
9. `ColumnStringArray` (class cRDCCJGridColumnSuggestion) - AppSrc\cRDCCJGridColumnSuggestion.pkg, line 210 - 3 decisions, no test calls it by name - the tests reach it only through other methods
10. `KillProcess` (class cRDCAsyncProcess) - AppSrc\cRDCAsyncProcess.pkg, line 204 - 3 decisions, no test calls it by name - the tests reach it only through other methods

## How to fill in a stub

1. Read the method under test, and its callers, until you know what it is for. The stub cannot know that.
2. Replace the TODOs: real parameter values, the object to call, and an assertion of the expected result -
   `AssertIAreEqual`, `AssertSAreEqual`, `AssertNAreEqual`... (expected value first), or the changed state for a
   procedure. Copy the procedure for each branch worth a test (`If`, `Case`, the edge values), each with its own
   name and its own `{ Published = True }`.
   An assert must be able to fail: `(bResult = True) or (bResult = False)`, or the length of a text alone, holds
   whatever the method does - the method looks tested, and nothing is checked. When the result depends on this
   computer - the registry, Windows' settings and colours, the network, the clock - test what does not, with
   input the test sets itself (a colour set on the parent object, a stored answer); when nothing is left, treat
   the method as rule 6 says, rather than assert what always holds.
3. A class's method is called on an object the stub creates and destroys. Any other is called on `hoSubject`,
   which is 0 - and the stub returns early - until you point it at the object that declares the method. Never
   send a message to a handle that may be 0: that is error 98 in the middle of the run.
4. Set up what the method needs in the fixture's `Setup`, and undo it in `TearDown`. A test that changes records
   runs on a copy of the data, never the live database: if you cannot tell which this workspace has, ask.
   To change a record: `Reread <file>`, change it, `SaveRecord <file>`, `Unlock` - never `Lock` before `Reread`:
   Reread locks too, so one Unlock leaves the transaction open, every save in it is undone when the program
   ends, and closing it gives error 4236. A test leaves no lock and no transaction open.
5. Never change the code under test to make a test pass. A test that shows a bug stays failing: put
   `// Shows a bug: <why, in one line>` right above its `{ Published = True }`, and report it.
6. Delete the stubs not worth a test (`Construct_Object`, `End_Construct_Object`, events the runtime sends), and
   those of a method no test can run - it opens a dialog or a message box, starts another program, or is a whole
   run of the program. Do not turn such a stub into a test that only skips itself: it tests nothing.
   Add a line for such a method to `DFUnitTests\NotUnitTested.txt` instead: its name, then `//` and why.
   The builder leaves the methods it names off its lists, and writes no stub for them.
7. Keep each file's line ends (CRLF) and encoding as they are - a UTF-8 byte order mark at its start included;
   write a new file with CRLF line ends, in UTF-8 with a byte order mark at its start, as the Studio does. Never
   change a file under `DfPkg\`: it is a package.
8. A failed assert does not end the test procedure: guard what follows it (an array index, a handle), and put
   changed data back before the asserts. A test that sends `ExpectError` must send `UnExpectError` itself.
9. While you work on one fixture, run only it (the test program's `-f` option), and end a run that takes more
   than a minute: a test that hangs is almost always a loop of its own that never ends.
10. Never change the test program's own file (the `.src`), and in the root fixture only add a `Use` line for a
    test file. Each stub starts with a `TODO - not filled in yet` Skip or failing Assert and a `Procedure_Return`, so it
    calls nothing: delete those two lines once the stub is filled in.
11. `Use` only packages that declare classes and global methods. A package that declares objects (a view, a
    dialog, an `oX.pkg`) or needs the real program's globals adds them to the test program, or stops it compiling:
    test such a method through its class, or leave its stub and say why.
12. No `Panel`, view or dialog in a test, and no `Popup` or `Activate`: a window flashes up during the run, or
    waits for a click and stops it. A method that needs a parent window gets a `ModalPanel`, created and destroyed
    in the test, never paged.
13. Always run the test program with `-c`: without it, it opens its window and waits.

## DataFlex mistakes to avoid

An AI coding tool makes these again and again - each one costs a compile or a run:

- A loop ends with `Loop`: `For iItem from 0 to (iCount - 1)` ... `Loop`, `While (...)` ... `Loop`, `Repeat` ... `Until (...)`.
  There is no `Next`. One block left open gives a screen of errors far below it (`End_Object without Object`,
  `Classes cannot be nested`, the Published meta-tag): fix the first error, and compile again.
- A test file Uses every package it needs itself - the class it builds on, the data dictionary, the table -
  and never counts on another test file having Used it first: '4. Run tests' moves a filled-in stub file into
  the test file of its name, which the test program may Use before that other one (error 4345, MUST BE DEFINED).
- A function is called inside an expression only after it is declared, above it in the file (error 4367,
  Function Not Found). Inside a class or object, call it with `Get` - `Get MyFunction to iValue` - or as
  `(MyFunction(Self))`.
- `Field Table.Column` cannot go inside parentheses: `(Field_Current_Value(hoDD, Field Customer.Name))` does not
  compile. Use the command form - `Get Field_Current_Value of hoDD Field Customer.Name to sName` - then the variable.
- Do not give a helper the name of a built-in function (`LineCount`, `Length`, `Pos`, `Replace`...): every
  expression that calls the built-in then fails to compile. Give helpers a name of their own - start it with `_`.
- A string has no backslash escapes: `"\n"` is a backslash and an n. A line break is `(Character(13) + Character(10))`.
  A double quote goes inside single quotes: `'say "hi"'`.
- Error 98, `Invalid message`, means the object has no such method. The test program's application object is
  not the real program's: code under test that asks `ghoApplication` for something of the real program fails
  this way. Test it on a stand-in object that has the method, or leave the stub and say why.
- A test that needs records creates them in `Setup` and finds them by its own values - never by a record
  number or ID seen in the live data: the copy it runs on may not have it.
- Never hand the code under test a file or folder that does not exist - or an empty name - unless you have read
  that it checks for that first: many DataFlex readers show an error box (`Filename missing`), and the run waits
  for a click. Create a real scratch file in `Setup`, and delete it in `TearDown`.
- A data dictionary's save events - `Backout`, `Creating`, `Update`, `Validate_Save`, `Deleting`,
  `Validate_Delete` - read the table's record buffer (`Customer.Name`), not the DDO's field buffer that
  `Set Field_Changed_Value` fills. Only `Request_Save` moves the field buffer into the record buffer, in this
  order: lock and re-find the records, `Backout` (existing records), save switched parents, move the changed
  fields to the record buffers, `Creating` (new records), `Update`, `Validate_Save` (non-zero undoes it all),
  save, unlock. So `Set Field_Changed_Value` followed by `Get Validate_Save` checks an empty or old buffer, and
  passes or fails by chance - it is not a bug in the data dictionary. To test one event alone: `Send Clear` the
  DDO, `Move` the values into the table's buffer (`Move 'x' to Customer.Name`), then call the event. To test the
  whole save: `Set Field_Changed_Value`, `Send Request_Save`, then check `Err` and the record - on a copy of the
  data (rule 4). An event that sends `UserError` raises an error: put `ExpectError` / `UnExpectError` around it.
- Never let a test change the workspace's Filelist.cfg - code that adds a table to it (`Set_Attribute
  DF_FILE_ROOT_NAME`, `Structure_End` on a new slot) writes into the real file, and a run that stops on an error
  before its clean-up leaves the entry behind, once per run. Such a method is not unit tested: list it in
  NotUnitTested.txt with the reason. (DFUnitTestBuilder puts a changed Filelist.cfg back after a run, and says so.)
- Never write a path of this computer into a test (`C:\Projects\...`, the user's own folders): the tests run on
  other computers too. A file a test writes goes in the temp folder - `Get vGetTempPath to sFolder` (vWin32fh.pkg),
  then `vFolderFormat` - and the test deletes it again. A file of the workspace is found from the workspace:
  `Get psHome of (phoWorkspace(ghoApplication)) to sHome`, or the first folder of `psAppSrcPath` / `psProgramPath`
  (`Get PathAtIndex of (phoWorkspace(ghoApplication)) sPaths 1 to sFolder`). A path a test only passes as a value
  and never opens is made up, as `C:\WS\Shop.sws`.

## Into the test program

These stubs are in `C:\Projects\DF20\Libraries\RDCToolsLib\DFUnitTests\Stubs\`, a folder the test program compiles: no copy needed. The
root fixture `Use`s each file whose code under test the test program has already. A file it does not `Use` yet
tests a package the test program does not have: add its `Use` line only once the test is filled in and that
package compiles there (rule 11).

Once a stub file has no TODO left, DFUnitTestBuilder's '4. Run tests' moves it up to `C:\Projects\DF20\Libraries\RDCToolsLib\DFUnitTests\`, with the
other tests - merged into the test file of the same name there, when there is one. Leave the moving and the
merging to it: do not move or merge test files yourself.

## Compile and run

**In a sandbox (Codex CLI on Windows, say): run the compiler and the test program outside it.** Ask the user's permission
to run each of the two commands below unsandboxed (escalated). Inside the sandbox they run as another Windows user,
on a desktop nobody sees: a DataFlex message box there waits for a click that never comes, the run hangs, and no
results are written. Writing the test files needs no such permission.

After each file you fill in: compile the test program, from the workspace folder `C:\Projects\DF20\Libraries\RDCToolsLib\`:

```
"C:\Program Files\DataFlex 26.0\Bin64\df-cli.exe" build-file "C:\Projects\DF20\Libraries\RDCToolsLib\AppSrc\UnitTests.src" --workspace "C:\Projects\DF20\Libraries\RDCToolsLib\RDCToolsLibDev26.0.sws" --cfg "C:\Projects\DF20\Libraries\RDCToolsLib\AppSrc\UnitTests.cfg" --toolchain 26.0.0+windows-64 --output-dir "C:\Projects\DF20\Libraries\RDCToolsLib\Programs"
```

A compile error names the file and line: fix the test file, not the code under test. Then run it, from `C:\Projects\DF20\Libraries\RDCToolsLib\Programs\`:

```
Start-Process .\UnitTests64.exe -ArgumentList '-c -o UnitTests.results.xml --coverage UnitTests.coverage.txt' -Wait
```

Keep the `Start-Process ... -Wait`: UnitTests64.exe is a Windows program, not a console one, so a plain `.\UnitTests64.exe ...` in PowerShell
returns at once while the tests still run - the results file you then read is the last run's, and runs pile up.
In a Bash shell, `./UnitTests64.exe ...` waits as it is. Read the results file only once the command has returned.

With `.\` - from PowerShell, or any shell that does not look in the current folder (`./` in bash). `-c` runs
the tests with no window. Exit code 0: every test passed; -1: one failed.

**Read the results in `UnitTests.results.xml`** (JUnit XML: every test, and each failure with its message). The
test program writes its console report straight to the console window, so redirecting its output to a file, or
piping it, gives an empty file: do not wait for it. Each test must pass, or fail for a reason you can name. The
coverage file tells DFUnitTestBuilder which methods have a test.

## When you are done

Tell the user which failing tests you fixed, which you marked as showing a bug and why, which stubs you filled
in, which stubs you deleted, and which tests you added - and any way through a method you could not test. Analyze in
DFUnitTestBuilder then shows the methods still without a test.

**Last, write that same summary into `C:\Projects\DF20\Libraries\RDCToolsLib\DFUnitTests\AIDone.txt`** - plain text, a few lines. DFUnitTestBuilder
watches for that file: it shows the summary, and tells the user you have stopped. Write it **whenever you stop**
and hand back to the user - all done or not: with work left (stubs not filled in, say), say what is left and why.
Only a question you wait for an answer to is not a stop. Write nothing else into it.