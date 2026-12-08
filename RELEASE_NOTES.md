JTSG Morning Brief installer 1.0.2.

Installs the Morning Brief pipeline under your user profile with a private
Python, Claude Code, and a Monday to Saturday 06:40 schedule with catch-up.
See docs/INSTALL_GUIDE.md for the steps, including the Windows SmartScreen
warning.

New in 1.0.2: if a morning run is interrupted, for example by signing out or
restarting the computer while the brief is being produced, the next start now
runs straight away. Previously a run cut off part way through could block
every retry for up to three hours.

Existing installations keep receiving pipeline updates automatically; this
release changes only the small launcher that starts each run, so install it
over the existing copy with the same answers. The Claude sign-in and the
downloaded pipeline are kept.
