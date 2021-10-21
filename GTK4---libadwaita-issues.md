This is a list of all known issues seen in the GTK4 + libadwaita port of Dialect:

- [ ] `GtkPopover` don't have a `focus-widget` property, so the search entry in a language selector isn't focused by default.
- [ ] You cannot press `Escape` to close the language selector if the search entry is focused.
- [ ] Three spinners (the translation spinner and the two listen button spinners) have a visual bug where they seem to jump around. (https://gitlab.gnome.org/GNOME/gtk/-/issues/3833)