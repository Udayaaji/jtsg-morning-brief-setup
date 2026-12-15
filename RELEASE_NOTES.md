JTSG Morning Brief installer 1.0.3.

Installs the Morning Brief pipeline under your user profile with a private
Python, Claude Code, and a Monday to Saturday schedule with catch-up. See
docs/INSTALL_GUIDE.md for the steps, including the Windows SmartScreen warning.

New in 1.0.3:

- The morning run no longer shows a window. On Windows 11 the run appeared in a
  terminal window, and closing that window stopped the brief part way through.
- A slow or not-yet-connected network after the laptop wakes can no longer stall
  the run. The update download is tried a few times and then given up on, and
  the run continues with the version already installed.
- Opening the laptop now also starts the brief, not only signing in, so an
  interrupted morning gets another chance without anyone clicking anything.
- Installing over an existing copy keeps the run time you set, and no longer
  stops to ask about replacing the Python environment.

Install it over the existing copy with the same answers. The Claude sign-in,
the downloaded pipeline and your briefs are kept.
