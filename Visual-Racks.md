One of the most requested features of Pyfa is the ability to have visual slot separators like EFT has:

![EFT Slot Separators](imgs/eftSlotSeparators.png)

Unfortunately, due to technical limitations of wxPython (the UI toolkit Pyfa uses), it would be a significant undertaking to properly bring this feature to light with the current implementation of Pyfa. Such an undertaking would be better suited during a rewrite of Pyfa, which is currently planned but not started.

In the meantime, there is a workaround that one can use: coloring the background of slots based on rack. This option is available under `Preferences > General`.

## Update

This feature has been added in main development branch and will be released with v1.1.23. If you're interested in getting it now, see the [pyfa-devel](Pyfa-devel) page.

Old dev screenshot - current branch includes black labels and "Racks" was changed to "Slots.:

![racks](https://cloud.githubusercontent.com/assets/3904767/2611339/b360fc66-bba1-11e3-9e8d-f848e4a87313.png)