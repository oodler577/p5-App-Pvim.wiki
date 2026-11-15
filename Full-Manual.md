# Full embedded manual

Generated from `pvim --manual` for version 0.1.10.

```text
NAME
    pvim - a portable, Perl-centric vi-style terminal editor

SYNOPSIS
      pvim [--no-splash] [file]
      printf 'hi\n' | pvim
      printf 'hi\n' | pvim -
      pvim --help
      pvim --manual
      pvim -v
      pvim --version
      pvim --batch -c '%s/old/new/g' -c w file

DESCRIPTION
    The opening title is "pvim - portable vim clone". This identifies an early vi-style
    editor with a limited command subset, not a Vim-compatible implementation.
    Interactive portability is tested on Linux and macOS; native Windows supports
    batch/engine use. Other POSIX systems and 32-bit builds are not yet verified. This
    is a human-testing release. The editor, disk-backed store, terminal driver, CLI, and
    this manual are one Perl file. No CPAN modules are required. Perl 5.10.0 or later is
    the target. An ANSI/VT100-compatible POSIX terminal is required for interactive use.
    Native Windows supports batch commands and engine tests; use WSL for the UI.

OPTIONS
    --help, -h
        Print usage. --manual prints this full manual without requiring perldoc.

    --version, -v
        Print editor and interpreter versions. "-v" is a user-confirmed pvim shortcut;
        Vim reserves that flag for Vi mode and uses "--version" for version output.

    --batch
        Execute -c commands in order without opening a terminal. Changes are saved only
        by an explicit write command. Errors produce exit status 1; option errors
        produce status 2. This mode uses the same editor engine as interactive use.

    --command, -c *command*
        Execute an ex command. Repeat for multiple commands. Quote shell metacharacters.
        Paths passed inside ex commands are literal, including spaces; no shell
        expansion or command execution is performed. Use "--" before filenames beginning
        with "-".

    --no-splash
        Suppress the initial unnamed-buffer splash. Opening splash text is centered
        horizontally and vertically, and recenters when the terminal is resized.

STANDARD INPUT
    "pvim -" imports standard input into an unnamed, modified buffer, as in Vim.
    Interactive "pvim" with no filename also imports redirected or piped stdin when
    stdin is not a terminal. This automatic detection is a user-confirmed exception to
    Vim's explicit "-" convention. Use "pvim ./-" for a file named "-". With a named
    file, stdin is not imported; interactive use requires terminal stdin.

      printf 'hi\n' | pvim
      cat source.pl | pvim -
      pvim < source.pl
      printf 'old\n' | pvim --batch -c 's/old/new/' -c 'w result.txt' -

    Input is streamed to the disk-backed store until EOF, preserving bytes and line
    endings. Empty input is also marked unsaved. ":w filename" saves it; ":q" refuses to
    discard it, and ":q!" explicitly discards it. No startup splash is shown. A producer
    that never closes its output prevents editing from starting; finish or stop that
    producer first. Temporary-disk and giant-line limits still apply.

    Interactive keystrokes are read separately from the POSIX controlling terminal
    ("/dev/tty"); input text is never executed as editor commands. Terminal stdout is
    required. Without a controlling terminal, startup fails before consuming the input.
    Redirecting screen output into another pipeline is not supported. "--batch" imports
    stdin only with explicit "-" and requires no terminal. It never writes the imported
    buffer unless a write command is supplied.

NORMAL MODE
    Escape returns to normal mode and cancels pending operators. Most movement and edit
    commands accept a numeric count. Counts on both sides of an operator multiply.

      h j k l / arrows     left, down, up, right
      0 ^ $ / Home End     line start, first nonblank, line end
      w b e                word forward, backward, end (ASCII word classes)
      gg G                 first / last line; 20G or 20gg jumps to line 20
      Ctrl-F Ctrl-B        page forward / backward; PageDown / PageUp also work
      Ctrl-D Ctrl-U        half-page forward / backward
      Ctrl-L or L          redraw
      Ctrl-Z               suspend to shell; fg resumes with a full redraw
      i a I A              insert before/after cursor, first nonblank/end of line
      o O                  open line below/above and insert
      R                    overwrite mode; Backspace moves left
      rX                   replace character with X; 3rX replaces three
      x / Delete           delete character(s)
      dd yy cc             delete / yank / change line(s)
      d c y + w e b h l 0 $ same-line characterwise operators
      D C                  delete / change through end of line
      p P                  put register after/before cursor or below/above line
      J                    join next line with whitespace handling
      u Ctrl-R             undo / redo; one insert session is one undo unit
      /pattern ?pattern    forward / backward regex search, wrapping
      n N                  repeat search in same / opposite direction
      :                    ex prompt
      ZZ                   write and quit
      \t                   format Perl (backslash, then t); same as :pt

    Insert accepts ASCII, Tab, newline, Backspace (including joining lines), and arrows.
    Escape exits insert. Bracketed paste enters insert mode and treats pasted printable
    text, tabs and newlines as data; other controls are discarded. Normal mode "g" waits
    for another "g", matching Vim, unlike XVI2's single "g". "^" means first nonblank,
    while 0 means absolute line start. "cw" on a word leaves trailing whitespace, as in
    Vim. Registers clear when opening a new buffer.

EX COMMANDS
      :w [file]            write; :w! permits replacing existing/changed contents
      :wq [file]           write and quit; :x also writes and quits
      :q / :q!             quit with unsaved guard / discard changes
      :e [file]            open or reload; :e! discards unsaved changes
      :enew / :enew!       new unnamed buffer, with unsaved guard / discard
      :set number          show yellow line numbers; :set nonumber hides (default)
      :undo / :redo        undo / redo
      :123                 go to line 123; :$ goes to last line
      :s/foo/bar/          replace first occurrence on current line
      :%s/foo/bar/g        replace all occurrences throughout file
      :2,10s/foo/bar/gi    range, global, case insensitive
      :.,$s#old#new#g      current line through EOF, alternate delimiter
      :pt / :perltidy      format buffer if Perl::Tidy is installed
      :! command           run a shell command and display output; no buffer edit
      :.! command          filter the current line; !! opens this prompt
      :r !command          insert command output below the current line
      :0r !command         insert command output at the top of the file
      :2,10! command       filter a line range; :.,$! command also works
      :%! command          filter the whole buffer
      :help                short controls reminder

    Patterns are Perl regular expressions, not Vim regular expressions. Replacement
    supports "&" for the whole match, "\1" through "\9" for captures, "\t", and escaped
    delimiters/backslashes/ampersands. Replacement is never evaluated as Perl. Only "g"
    and "i" flags are accepted. Multiline substitutions, confirmation, Vim expression
    replacement, named registers, macros, dot-repeat, splits, tabs, and visual selection
    are not implemented.

    Perltidy uses the installed "Perl::Tidy" module with "-npro -l=500", ignores
    project/user tidy profiles, and never invokes a shell. Formatting is undoable and
    does not save. Formatting is capped at 8 MiB and 200,000 lines because Perl::Tidy
    materializes the whole source. Failure leaves the buffer unchanged.

PERL FEATURES
    Syntax highlighting is deferred. File text is displayed without language colors. The
    optional yellow line-number gutter and terminal status styling remain. There is no
    language server, completion, buffer-aware "perl -c" command, debugger or integrated
    test runner yet.

    "\t" (backslash then t), ":pt" and ":perltidy" invoke optional Perl::Tidy. Search
    and substitution use Perl regexes. Batch commands expose the same editor engine for
    automation. External filters can invoke installed tools explicitly. Visual
    selection, including characterwise "v" and linewise "V", is not present.

SHELL FILTERS
    ":! command" runs a shell command and displays output without altering the buffer.
    Interactive use waits for Enter before returning to the editing screen. ":.!
    command" sends the current line to the command's stdin and replaces it with stdout.
    Normal-mode "!!" opens the current-line filter prompt. ":2,10! command", ":.,$!
    command" and ":%! command" filter ranges or the entire file. Output can grow, shrink
    or delete the selected lines. A replacement is one undo unit and never saves
    automatically.

    ":r !command" inserts stdout below the current line; ":0r !command" inserts it at
    the top. An explicit read address inserts below that line. Read commands do not send
    the existing buffer as stdin. Empty read output leaves the buffer alone.

      :! ls
      :.! tr '[:lower:]' '[:upper:]'
      :2,10! sort
      :%! perl -pe 's/old/new/g'
      :%! perltidy -st -npro -l=500
      :r !date

    This follows Vim's separation of execution, filtering and reading command output.
    Command-history ":!!", filename "%"/"#" expansion inside shell commands, general
    "!motion" filters, and ordinary ":r file" are not implemented yet. Only explicitly
    typed shell/read/filter commands execute programs.

    POSIX uses "/bin/sh -c"; native Windows batch uses COMSPEC/cmd.exe. Commands must
    read stdin and write replacement text to stdout; pipelines/redirection follow the
    shell's semantics. A nonzero command status, output-read error or edit failure
    leaves the buffer unchanged. Up to 4096 stderr bytes become a status diagnostic.
    Successful empty stdout deletes the selected lines. A filter is not a syntax-check
    command: "perl -c" normally emits no replacement source and would erase its range on
    success. Use ":! perl -c path/to/saved.pl" or Ctrl-Z / "fg" for checks. These check
    the saved file, not unsaved buffer text.

    Capture files prevent stdout/stderr pipe deadlocks and bound capture RAM. Input,
    output and the replacement line index use temporary disk; the external command has
    its own resource requirements. Commands are synchronous. Interactive tty state and
    the main screen are restored while a filter runs, then editing resumes. Shell
    commands can modify external files; undo reverses only the buffer edit.

LARGE FILES AND PERFORMANCE
    Opening streams the file into a private temporary backing file while building a
    fixed-width disk line index (24 bytes per line). This takes O(file size) time and
    approximately file size plus 24 bytes per line of temporary disk. Indexing needs
    bounded memory. The source snapshot protects the buffer from subsequent external
    writes. Set TMPDIR to a sufficiently large, private, writable disk.

    Line references live in a compact piece list, initially one piece. Navigation uses
    binary search over pieces and fixed-offset disk index reads. Edits append to scratch
    storage; undo snapshots reference pieces, not whole file contents. RAM and undo
    metadata grow with edits and fragmentation, not initial file size. Saving streams
    data. Screen output updates only changed rows.

    Individual lines, searches, substitutions, and visible-line expansion currently
    materialize a line; giant single lines can use significant RAM and slow typing.
    Search, whole-file substitutions, and saves are synchronous; they can pause the UI.
    Pathological regexes can take arbitrarily long. This is not a promise of bounded
    latency for every file or command. Large-file benchmarks are in tools/benchmark.pl.
    Temporary edit storage and undo history are retained until the buffer closes; there
    is no compaction yet. Use a 64-bit Perl for files beyond 2 GiB.

FILE SAFETY AND ENCODING
    The editor is byte oriented. Printable ASCII and tabs display normally; other bytes
    display as "<HH>", preserving their bytes. It does not provide Unicode
    character/grapheme editing. No language lexer runs during display. Long lines pan
    horizontally; they do not wrap.

    Untouched LF/CRLF line endings, mixed endings, and a missing final newline survive
    round trips. New lines use the first observed newline style. A new unnamed/file
    buffer uses LF and a final newline. Files save via a same-directory temporary file
    and rename; ordinary permission bits are preserved. Symlink and hard-linked save
    targets are refused. Read-only targets are refused even with "!". Ownership, ACLs,
    xattrs, sparse layout and durability across power failure are not preserved or
    guaranteed. No fsync, locking, swap recovery, autosave, or crash journal yet.
    External-content changes are detected by SHA-256 before saving. This is a guard, not
    an atomic compare-and-swap against concurrent writers. Avoid concurrent edits.

    On normal exit and handled terminal errors the tty is restored. SIGKILL, power
    failure and terminal loss can lose unsaved edits; this release has no recovery. All
    handled interactive exits restore the main screen and emit a newline. Ctrl-Z
    restores terminal settings and suspends the editor from normal, insert, replace,
    command-prompt or splash mode. Resume the shell job with "fg" to restore the editing
    screen and mode, retaining unsaved changes. External SIGTSTP follows the same path.
    Bracketed-paste control bytes do not trigger suspension.

    Line numbers are off by default. ":set number" uses a right-aligned three-column
    number field in ANSI yellow, followed by one separating space. The field widens for
    four or more digits without truncating numbers. The number color is terminal UI
    styling, independent of the deferred syntax-highlighting feature.

    Ctrl-C is a normal input byte in raw mode; use Escape then ":q" to quit. Terminal
    resize is handled at the next keypress. Native Windows interactive UI is pending.

INSTALLATION
    Install the CPAN-format tarball with "cpanm", then run "pvim file.pl" or "pvim -v".
    For the standalone download, save it as "pvim", run "chmod +x pvim", then "./pvim
    file.pl". Put it in a directory on PATH to call it as "pvim" anywhere. The
    executable uses the Perl interpreter on PATH. The standalone route needs no root,
    compiler, make, module installation or separate fat-packing step. The release's
    "pvim" file is already self-contained. See README.md and docs/TESTING.md for CI and
    human-test instructions.

BUGS AND SUPPORT
    This is an experimental editor for human testing. Keep backups of important files;
    crash recovery is not implemented. Supported controls and known limits are listed
    above. Report bugs at <https://github.com/oodler577/pvim/issues>. Include "pvim -v",
    operating system, terminal and a minimal reproduction; remove private file contents.
    Documentation: <https://github.com/oodler577/pvim/wiki>.

SEE ALSO
    App::Pvim, Perl::Tidy, <https://github.com/oodler577/pvim>

AUTHOR
    Brett Estrade and contributors. Built as an experimental Perl-centric editor.

LICENSE
    Copyright 2026 Brett Estrade. Available under the same terms as Perl 5 itself: the
    Artistic License 1.0 or the GNU General Public License version 1 or later.


```
