Personal development notes.

## How to run epoptes from a local tree without installation
- Install some epoptes version so that it pulls twisted files etc from there
- Symlink: epoptes/ui/gtk/images -> ../../../data/images
- Symlink: epoptes/ui/icons -> /usr/share/icons
- In epoptes.py, change the following line:
```
-os.chdir('/usr/share/epoptes'
+os.chdir('/home/Public/Development/epoptes/gsoc2018-epoptes/epoptes/ui/gtk')
```
- Create ~/bin/epoptes-devel script:
```
#!/bin/bash

cat <<EOF


#############################################################################
 Running epoptes on $(date)
#############################################################################

EOF

export LANGUAGE=en LANG=en_US.UTF-8
export PYTHONPATH=/home/Public/Development/epoptes/gsoc2018-epoptes
export PYTHONWARNINGS=all
cd /home/Public/Development/epoptes/gsoc2018-epoptes/epoptes/ui/gtk
/home/Public/Development/epoptes/gsoc2018-epoptes/bin/epoptes "$@" # 2> >(egrep --line-buffered -v '/gi/overrides/|  PyGIDeprecationWarning)')
```