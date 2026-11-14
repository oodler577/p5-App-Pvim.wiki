# Full embedded manual

Generated from `pvim --manual` for version 0.1.2.

```text
NAME
    pvim - a portable, Perl-centric vi-style terminal editor

SYNOPSIS
      perl pvim [--no-splash] [--no-syntax] [file]
      perl pvim --help
      perl pvim --manual
      perl pvim --version
      perl pvim --batch -c '%s/old/new/g' -c w file

DESCRIPTION
    pvim is an early human-testing release, not a Vim-compatible implementation. The
    editor, disk-backed store, terminal driver, CLI, and this manual are one Perl file.
    No CPAN modules are required. Perl 5.10.0 or later is the target. An
    ANSI/VT100-compatible POSIX terminal is required for interactive use. Native Windows
    supports batch commands and engine tests; use WSL for the UI.

OPTIONS
    --help, -h
        Print usage. --manual prints this full manual without requiring perldoc.

    --version
        Print editor and interpreter versions.

    --batch
        Execute -c commands in order without opening a terminal. Changes are saved only
        by an explicit write command. Errors produce exit status 1; option errors
        produce status 2. This mode uses the same editor engine as interactive use.

    --command, -c *command*
        Execute an ex command. Repeat for multiple commands. Quote shell metacharacters.
        Paths passed inside ex commands are literal, including spaces; no shell
        expansion or command execution is performed. Use "--" before filenames beginning
        with "-".

    --no-splash, --no-syntax
        Suppress the initial unnamed-buffer splash or disable syntax colors.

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
      :set number          show line numbers (default); :set nonumber hides
      :set syntax          enable basic Perl colors; :set nosyntax disables
      :undo / :redo        undo / redo
      :123                 go to line 123; :$ goes to last line
      :s/foo/bar/          replace first occurrence on current line
      :%s/foo/bar/g        replace all occurrences throughout file
      :2,10s/foo/bar/gi    range, global, case insensitive
      :.,$s#old#new#g      current line through EOF, alternate delimiter
      :pt / :perltidy      format buffer if Perl::Tidy is installed
      :help                short controls reminder

    Patterns are Perl regular expressions, not Vim regular expressions. Replacement
    supports "&" for the whole match, "\1" through "\9" for captures, "\t", and escaped
    delimiters/backslashes/ampersands. Replacement is never evaluated as Perl. Only "g"
    and "i" flags are accepted. Multiline substitutions, confirmation, Vim expression
    replacement, named registers, macros, dot-repeat, shell escapes, splits, tabs, and
    visual selection are not implemented.

    Perltidy uses the installed "Perl::Tidy" module with "-npro -l=500", ignores
    project/user tidy profiles, and never invokes a shell. Formatting is undoable and
    does not save. Formatting is capped at 8 MiB and 200,000 lines because Perl::Tidy
    materializes the whole source. Failure leaves the buffer unchanged.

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
    character/grapheme editing. Perl highlighting is an approximate single-line lexer;
    heredocs, multiline quoting, POD, regex literals and embedded languages are not
    parsed. Long lines pan horizontally; they do not wrap.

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
    failure and terminal loss can lose unsaved edits; this release has no recovery.
    Ctrl-C is a normal input byte in raw mode; use Escape then ":q" to quit. Terminal
    resize is handled at the next keypress. Native Windows interactive UI is pending.

INSTALLATION
    Copy this one file to any user-writable directory. Run "perl /path/to/pvim". On
    POSIX, "chmod +x pvim" permits direct execution using the Perl in PATH. No root,
    compiler, make, module installation, or separate fat-packing step is required. The
    release's "pvim" file is already the standalone distribution. See README.md and
    docs/TESTING.md for CI and human-test instructions.

AUTHOR
    Brett Estrade and contributors. Built as an experimental Perl-centric editor.

LICENSE
    Copyright 2026 Brett Estrade. Available under the same terms as Perl 5 itself: the
    Artistic License 1.0 or the GNU General Public License version 1 or later.


```
