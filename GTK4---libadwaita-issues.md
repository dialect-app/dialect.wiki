This is a list of all known issues seen in the GTK4 + libadwaita port of Dialect:

- [ ] Blurred text in Search Provider details, disabled `PopoverMenu` items, etc. (The cause is `dim-label`. Might be GTK bug.)
- [ ] Textviews' context menu disabled element coloring is wrong.
- [ ] Three spinners (the translation spinner and the two listen button spinners) have a visual bug where they seem to jump around. (https://gitlab.gnome.org/GNOME/gtk/-/issues/3833)

### Language Selector-specific Issues

- [ ] Keyboard navigation does not highlight items reliably.
- [ ] `GtkPopover` don't have a `focus-widget` property, so the search entry in a language selector isn't focused by default.
- [ ] You cannot press `Escape` to close the language selector if the search entry is focused.
- [ ] You cannot press `Return` to choose the first language result.