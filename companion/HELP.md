## Evertz Router Panel

Use an Evertz CP-1000E 16 key router control panel as a surface.

This has only been tested with the CP-1000E. Other CP series panels may work, but have not been tried.

The panel's own configuration is not changed. Companion only sends temporary layouts, which the panel forgets when it loses the connection or power.

### Setting up a panel

1. Give the computer running Companion an address in the same subnet as the panel.
2. In **Surfaces > Remote**, add a connection for this module and enter the panel's IP address.
3. Choose whether the keys are one row of 16 or two rows of 8. For one row, the button grid needs to be wide enough for all 16 keys.

UDP port 2001 must not be in use by anything else on the computer. Several panels can share it.

### What the panel can show

- Two lines of five characters per key, plain ASCII only. Add a line break to the button text to choose where it splits.
- Red, green and mixes of the two. There is no blue, so blue buttons appear yellow-green.
- Three colours at once. With more, the least used become the closest colour already showing. At most seven keys can use the third colour.
- Brightness cannot be adjusted.

### Key presses

The panel does not report when a key is released, so every press is a quick tap. Press-and-hold actions will not work.
