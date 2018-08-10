# Epoptes GSoC2018 Project Status
This is the development log of the Epoptes GSoC2018 Project.

## Preliminary work
As part of my GSoC proposal, I submitted the following pull requests in github:

- [Convert lock-screen to Python 3 / GTK 3 (issue #45)](https://github.com/Epoptes/epoptes/pull/48): migrating lock-screen to Python 3 / GTK 3 was rather straightforward. I took the opportunity to also add support for HiDPI monitors, giving appropriate sizes for the lock screen icon and text, and to make it work in the absence of a window manager (issue [#47](https://github.com/Epoptes/epoptes/issues/47)), for example in client login screens.
- [Convert screenshot to Python3/Gtk3 (issue #46)](https://github.com/Epoptes/epoptes/pull/49): migrating screenshot to Python 3 / GTK 3 was a bit more challenging. Quite a bit of searching was required to map the old API into the new one, and I also bumped into issues with text encodings on stdout on Python 3, and even internal issues with the padding of the pixmap last line. I made sure the result works fine with the current Epoptes version, and I also did some benchmarking research.


## April 23 - May 14: Community Bonding
### April 23 - April 29:
- Created this repository and wiki.
- Installed Ubuntu MATE 18.04 in my workstation and in 32bit/64bit VirtualBox VMs.
- Locally fixed several LTSP issues; I'll properly upstream them later on.
- Affected by [`xtigervncviewer -listen` accepts only one connection](https://github.com/TigerVNC/tigervnc/issues/400). Manually replaced tigervnc with xvnc4viewer which is still available in Ubuntu 18.04 but not in Debian Stretch+.
- Reported [VNC connections crash in newer distributions](https://github.com/Epoptes/epoptes/issues/52).
- Reported [Clicking on fcitx applet hangs Ubuntu MATE](https://github.com/fcitx/fcitx/issues/411).

### April 30 - May 6:
- Verified [bash crashes in qemu-user environments (bionic)](https://bugs.launchpad.net/ubuntu/bionic/+source/qemu/+bug/1751011).
- Participated in [replacement of ifupdown with netplan needs integration for /etc/network/if{up,down}.d scripts](https://bugs.launchpad.net/ubuntu/+source/openvswitch/+bug/1718227).
- Reported [Client DNS is broken with systemd-networkd](https://bugs.launchpad.net/ltsp/+bug/1756260).
- Reported [Files are created in the /target/run directory](https://bugs.launchpad.net/ubuntu/+source/ubiquity/+bug/1767294).
- Closed [Epoptes (or python) ignores /etc/nsswitch.conf (winbind name provider)](https://github.com/Epoptes/epoptes/issues/51)
- Closed [Create a flatpak version of Epoptes on flathub](https://github.com/Epoptes/epoptes/issues/50).

### May 7 - May 13:
- Confirmed that [these patches](https://github.com/LibVNC/x11vnc/pull/25) solve [debian bug #859213, x11vnc: stack smashing detected: x11vnc terminated](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=859213).
- Tried various Python IDEs: spyder, thonny, eric, atom, pycharm. Commented in [Unable to installing atom-amd64.deb on Ubuntu 17.04](https://github.com/atom/atom/issues/14358).
- Chat with the Gtk devs in #gtk; apparently using MessageDialog() without a window isn't a supported use case. We need to rewrite epoptes-client/message using Gtk.Window.
- Answered [Epoptes service not starting on KDE Neon (Ubuntu 16.04)](https://github.com/Epoptes/epoptes/issues/55).
- Updated a few links in http://epoptes.org.
- Read about [GTK+ Stock Items Deprecation](https://docs.google.com/document/d/1KCVPoYQBqMbDP11tHPpjW6uaEHrvLUmcDPqKAppCY8o/pub). We'll need to include translations for all labels now, even simple ones like "Close" or "Save".

## May 14, 2018 - June 15, 2018: Students Work on their Projects
### May 14 - May 20:
- Migrate epoptes-client to Gtk3:
  - Pull request: [message: migrate to Gtk3](https://github.com/eellak/gsoc2018-epoptes/pull/3).
  - Pull request: [remote-assistance: migrate to Gtk3](https://github.com/eellak/gsoc2018-epoptes/pull/4).
  - Pull request: [screenshot: migrate to Gtk3](https://github.com/eellak/gsoc2018-epoptes/pull/5).
  - Pull request: [lock-screen: migrate to Gtk3](https://github.com/eellak/gsoc2018-epoptes/pull/6).

### May 21 - May 27:
- Migrate epoptes to Gtk3:
  - Pull request: [Migrate Epoptes to Gtk3](https://github.com/eellak/gsoc2018-epoptes/pull/7).
  - Replace all deprecated widgets (fortunately glade pinpoints them): GtkHBox, GtkVBox => GtkBox, GtkHButtonBox, GtkVButtonBox => GtkButtonBox, GtkAlignment => GtkGrid etc.
  - Use [PYTHONWARNINGS=all](https://docs.python.org/3.4/using/cmdline.html#cmdoption-W) to discover and replace deprecated code.
  - Pass a parent in set_transient_for() in all dialogs.
  - Read about [GTK Inspector](https://wiki.gnome.org/Projects/GTK%2B/Inspector), to troubleshoot visual issues.

### May 28 - June 3:
- Migrate epoptes-client to Python3:
  - Read python 2 to 3 migration guides.
- Migrate epoptes to Python3:
  - Read python-twisted 2 to 3 migration guides.
- Read about code style guides and software licenses:
  - Read [PEP 8 -- Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/)
  - Read [PEP 257 -- Docstring Conventions](https://www.python.org/dev/peps/pep-0257/).
  - Read [PEP 3101 -- Advanced String Formatting](https://www.python.org/dev/peps/pep-3101/).
  - Read [DEP-5 -- Machine-readable debian/copyright file](https://www.debian.org/doc/packaging-manuals/copyright-format/1.0/).
  - Read about [Sphinx](http://www.sphinx-doc.org/en/master/usage/quickstart.html).
  - Read about [Software Package Data Exchange (SPDX)](https://spdx.org/).

### June 4 - June 10:
- Restructure epoptes-client:
  - Apply [PEP 8](https://www.python.org/dev/peps/pep-0008/), [PEP 257](https://www.python.org/dev/peps/pep-0257/), [PEP 3101](https://www.python.org/dev/peps/pep-3101/), [DEP-5](https://www.debian.org/doc/packaging-manuals/copyright-format/1.0/), [Sphinx](http://www.sphinx-doc.org/en/master/usage/quickstart.html) and [SPDX](https://spdx.org/) guides.
  - Restructure or optimize the code wherever necessary.
  - Resolve smaller pending TODOs.

### June 11 - June 17:
- [x] June 11 - June 15: first evaluations.
- Restructure and optimize the following epoptes files:
  - ltsconf.py, xdg_dirs.py, wol.py, common/__init__.py.

### June 18 - June 24:
- Restructure and optimize the following epoptes files:
  - about.py, send_message.ui, send_message.py, exec_command.py, exec_command.ui, client_information.py, client_information.ui.

### June 25 - July 1:
- Restructure and optimize the following epoptes files:
  - notifications.py, logger.py, spawn_process.py, benchmark.ui.

### July 2 - July 8:
- Restructure and optimize the following epoptes files:
  - benchmark.py, bashplex.py, commands.py, exchange.py.
- File and resolve issue #58: kill old benchmarks on start and avoid blocking.

### July 9 - July 15:
- [x] July 9 - July 13: second evaluations.
- Restructure and optimize the following epoptes files:
  - guiplex.py, uiconnection.py, epoptesd.py, constants.py, bin/epoptes.

### July 16 - July 22:
- Relaunch epoptes using sg when appropriate.
- Avoid hang on gui<=>epoptes connection errors.
- Allow client versions with hyphens.
- Fix launchpad builds and various other issues.

### July 23 - July 29:
- Support launching from systemd->network-online.
- gui.py: sanitize imports, line length, indentation, spacing, menus File, Labels.
- Use Gtk.MessageDialog for common dialogs instead of glade.

### July 30 - August 5:
- gui.py: menus Clients, Help, toolbar, image names.
- gui.py: lower_case functions, some static functions.
- epoptes.ui: use proper names for all widgets.

### August 6 - August 12:
- Restructure and optimize the following epoptes files:
  - config.py, structs.py, setup.py, lib_users.py.
- gui.py: improve thumbshot resizing, drag and drop, pylint warnings, use logger.
- Switch shebang to #!/usr/bin/python3 to match dh_python3.

### August 13 - August 19:
- Implement systemd units, final testing, bug squashing, and uploading.
- Update debian packaging.
- Create launchpad import and recipe for PPA builds.
- [x] August 6 - August 14: students submit code and evaluations.
- [x] August 14 - August 21: mentors submit final evaluations.
- [x] August 22: results announced.