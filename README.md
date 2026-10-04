# Hyprland-like windows on Kwin
This tutorial will guide you on how to achieve hyprland-like windows with KWin (the default KDE window manager)

Check out the [INSPIRATION](/INSPIRATION) and [EXAMPLES](/EXAMPLES) folders before going through the guide to make sure this is what you want.
> This is not a guide for a tiling manager. It focuses on the look of hyprland and how to achieve it with KWin. This is great for people who want the look but not the tiling behavior

**My/Tested system details:**
- Fedora 43 KDE Plasma
- KDE Plasma v6.6

## A) Behavior settings
You will not have a titlebar, so you need to configure how to operate your windows without it.

**1. Alt/Meta+Mouse Operations:**
- `Settings -> Window Management -> Window Behavior -> Window Actions`
- Configure the "Inner Window, titlebar and Frame Actions" section to your liking.

**2. Keyboard only operations:**
- Since the settings above are limited to what they can do, you will need to use the keyboard for some things, such as closing apps.
- `Settings -> Keyboard -> Shortcuts -> Window Management` and change things there.
- You can find my keybinds in [MY_CONFIG.md](/MY_CONFIG.md) if you want to take inspiration

You should now be able to fully operate your windows without the titlebar, so we can move onto the visual section of this guide.
## B) Visual Configuration
We will use Klassy to remove the titlebar and make the windows look how we want.

**1. Install Klassy:**
- Follow the installation guide [here](https://github.com/paulmcauley/klassy).

**2. Apply the Klassy window decorations:**
- `Settings -> Colors & Themes -> Window Decorations` and select the "Klassy" option
- You should now be seeing the default Klassy theme on all of your windows, so let's configure that now

**3. Configure Klassy:**
- Open the Klassy settings, which should be an app installed on your PC now
- **Rounded corners:** `Window Decoration -> Window -> Corners` and set the Corner Radious to your desired level (I think anything between 5.00 and 15.00 looks pretty good)
- **Thin borders around windows:**
	- `Window Decoration -> Window -> Thin window outline`
	- Window Outline Thickness: 2.00
	- Active Window:
		- Window Outline Style: Custom colour
		- Custom Colour: #05d5ff
		- Opacity: 70%
	- Inactive Window:
		- Window Outline Style: Custom colour
		- Custom Colour: #05d5ff
		- Opacity: 38%
  	- In order to disable the default outline, we also need to go back to `Settings -> Colors & Themes -> Window Decorations`. There, change the window border setting in the top bar (it will probably say `Theme default (...)` for you)
- **Hiding the titlebar:**
	- `Window Decoration -> Window-Specific Overrides -> User-specified overrides`
	- Create a new "rule" with these settings:
		- Window property: Window Title
		- Regular expression to match: `.*`
		- Hide window titlebar: Always

- Note: Some applications (such as chrome or discord) won't use this style by default. To fix this, press `Alt+F3` while in the application, click `More Actions -> Configure Special Application Settings...` and there add the "No titlebar and frame" property and set it to "No"

If you followed all the instructions correctly, you should now have the same look as in the [EXAMPLES](/EXAMPLES) folder.
