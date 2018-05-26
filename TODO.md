## Things we need to do in the future

- ```<property name="window_position">center</property>```
- [x] [Fix packaging dependencies](https://wiki.gnome.org/Projects/PyGObject/IntrospectionPorting#Step_3:_Packaging_changes). Example: apt show meld.
- Remove all deprecation warnings that are displayed when running `export PYTHONWARNINGS=all`.
- Make all code pep8 compliant; ```apt install pep8```.

## Chat with mentor:
- Epoptes freezes without errors when ran from a user that is not a member of the epoptes group.
- Consider converting all dialog classes to derivatives of Gtk.Dialog. For example, class ClientInformation(Gtk.Dialog).
- How to conditionally import Gtk only within remoteassistance class?
- How about module renames, e.g. remote-assistance => remote_assistance.ui?