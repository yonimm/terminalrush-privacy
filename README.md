Public files of Terminal Rush: Idle Airport (GitHub Pages).

- index.html: privacy policy (source: TerminalRush/docs/privacy/index.html)
- terms/: terms of use (source: TerminalRush/docs/terms)
- accessibility/: accessibility statement (source: TerminalRush/docs/accessibility)
  Shared parts (footer, no-cookies notice, accessibility toolbar) come from TerminalRush/docs/site/build_site.py.
- config.json: remote config for the game (update card, kill switch, maintenance). SIGNED: edit
  TerminalRush/docs/remote/config.json, run `python tools/sign_config.py docs/remote/config.json <this folder>/config.json`.
  The game ignores any file without a valid signature.
