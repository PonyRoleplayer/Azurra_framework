# Known issue: warning windows have no title bar

On Linux Mint 27, the warning windows of GTK3 programs don't get the Windows XP title bar.
Linux Mint's GTK gives that bar the plain colour of the window, and themes can't change it.

The themes only fix what they can: the title has a readable colour and the buttons look right
(see `Win_XP/luna/widgets/_messagedialog.scss`). It's possible to force the title bar with a
personal `~/.config/gtk-3.0/gtk.css`, but that's a workaround, so it's not included here.

- [issue.md](issue.md): the report for Linux Mint, with a possible fix. Not posted yet.
- [before-after.png](before-after.png): picture for the report.
