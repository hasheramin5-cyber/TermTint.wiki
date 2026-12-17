# FAQ and Limitations

## Does TermTint require runtime dependencies?

No. The project is documented as using only the Python standard library at runtime.

## Which Python versions are supported?

The repository documents Python 3.9 and newer. Check package metadata for the exact support declaration in the release you install.

## Does TermTint support RGB?

Yes. It documents 24-bit RGB True Color through `rgb=` and `bg_rgb=`.

## Does it support 256 colors?

Yes. Use `color256=` and `bg_color256=` with an index from 0 to 255.

## What happens when a terminal cannot display the requested color?

With `fallback=True`, TermTint can degrade colors to a lower supported color tier. When color is disabled or unavailable, it can return plain text.

## Does it work on Windows?

The repository documents Windows 10/11 Virtual Terminal support through the standard library. Actual behavior still depends on the host console and environment.

## Does it add ANSI codes to redirected output?

Automatic behavior is stream-aware and avoids ANSI formatting for redirected/non-TTY output according to the project documentation.

## Is TermTint a full terminal UI framework?

No. It focuses on styling text. It does not provide progress bars, spinners, tables, cursor movement, screen clearing, Markdown rendering, syntax highlighting, or interactive widgets.

## Is `visible_len()` exact for every Unicode symbol?

No. It estimates terminal column width and accounts for wide East Asian characters and combining/control characters. Complex grapheme clusters can vary across terminals and fonts.

## Is TermTint a drop-in replacement for Colorama?

Not universally. It offers a different API and does not aim to reproduce every Colorama behavior, especially stream-wrapper behavior.

## Is the API stable?

The project is documented as beta and is preparing for a stable v1.0.0 release. Review release notes before depending on behavior for long-lived production integrations.

## Where should bugs be reported?

Use the GitHub Issues page: https://github.com/hasheramin5-cyber/TermTint/issues

For security-sensitive reports, follow the repository's `SECURITY.md` policy rather than publishing exploit details in a public issue.
