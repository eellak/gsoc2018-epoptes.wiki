## Things we need to do in the future

- Fix epoptes icon width: https://bugzilla.gnome.org/show_bug.cgi?id=680953
- Fix epoptes showing the same thumbnail in all clients!
- [Fix packaging dependencies](https://wiki.gnome.org/Projects/PyGObject/IntrospectionPorting#Step_3:_Packaging_changes). Example: apt show meld.
- Remove all deprecation warnings that are displayed when running `export PYTHONWARNINGS=all`.
- Consider converting all dialog classes to derivatives of Gtk.Dialog. For example, class ClientInformation(Gtk.Dialog).
- [PEP 8: do not use bare except](https://www.python.org/dev/peps/pep-0008/).