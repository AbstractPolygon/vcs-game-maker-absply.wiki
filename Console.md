# Compile Log / Console

The bottom panel is a live log of your last ROM build and other app actions such as saving or importing.

- <a id="resize-console"></a>Drag the strip along its top edge to resize the pane taller or shorter.
- Two top-right buttons clear the log or save it to a text file.
- It scrolls independently of the rest of the app, so you can keep it open while working.

## What shows up here

Every click of **Update ROM** (on the [Emulator](Emulator) pane) clears this log and starts a fresh one, then narrates each stage as it runs:

- Bold "stage" lines mark major steps (generating code, preprocessing, compiling, assembling) and a final "Build succeeded" with the build time.
- Plain lines give detail, such as the bank layout being tried.
- If the project needs more banks than one attempt fits, it retries with another bank layout and logs each attempt; if none fits, the error says why.

## App messages

Actions like saving, exporting or importing a project on the [Project](Project) tab log a line naming the file.

## Errors

If a build fails, the log adds a red **Build failed** (or **Failed to generate bBasic code**) line, and a full error message is shown below the log:

- A compiler error shows the offending generated bBasic/assembly line.
- The error stays until a build succeeds.

For errors you can't resolve, include the exact wording in a [bug report](https://github.com/haroldo-ok/vcs-game-maker/issues).
