## Things we need to do in the future

- ```<property name="window_position">center</property>```
- [x] [Fix packaging dependencies](https://wiki.gnome.org/Projects/PyGObject/IntrospectionPorting#Step_3:_Packaging_changes). Example: apt show meld.
- Remove all deprecation warnings that are displayed when running `export PYTHONWARNINGS=all`.
- http://peak.telecommunity.com/DevCenter/PythonEggs#accessing-package-resources
- Prepare for deprecated stock icons by inserting all required translations in the codebase, without switching to stock icons yet!

## Chat with mentor:
- Docstrings, licenses, imports, main().
- Consider converting all dialog classes to derivatives of Gtk.Dialog. For example, class ClientInformation(Gtk.Dialog).
- Or maybe converting them to functions instead of classes, when appropriate (e.g. thumbnail).
- How about module renames, e.g. remote-assistance => remote_assistance.ui? And server-backwards compatibility, e.g. remote-assistance wrapper?
- How to conditionally import Gtk only within remoteassistance class?
- Epoptes freezes without errors when ran from a user that is not a member of the epoptes group.
