# Addon Suite: A World of Warcraft Addon

## Minimap

### Minimap Icon for Quick Profile Switching and Configuration Access

A minimap icon is available for quick access (no 1 on image), allowing users to effortlessly switch between their favorite profiles (no 2 on image) and open the addon's configuration settings directly from the minimap.  The image below shows the minimap icon for **Addon Suite** and when integrated into **Titan Panel**.
&nbsp;

![image](https://github.com/kapresoft/wow-addon-suite/assets/1599306/8b079a58-2a65-4168-af9a-08f0d1d6732c)

### Minimap Icon Tooltip Information

The tooltip in Addon Suite provides detailed "out of sync information," alerting users about the specific changes that will occur to their addons upon the next game reload. This feature enhances user awareness by displaying which addons will be enabled and which will be disabled after the game is reloaded, allowing users to anticipate and understand the adjustments to their addon configurations before they take effect. 

The **Addon Suite** addon manager enhances your UI experience with a dynamic minimap icon feature. When the addons configured for your selected profile are out of sync, the icon adopts a reddish hue to signal the discrepancy. For a hassle-free synchronization and UI reload, simply ALT-LEFT-Click on the minimap icon. This quick-fix functionality is conveniently detailed in the tooltip that appears upon hovering over the icon, ensuring you're always in perfect sync with a single click.

![image](https://github.com/kapresoft/wow-addon-suite/assets/1599306/6ba06e6f-0f49-40d9-b51b-44fc9b6d3e56)

## Settings: General

### Dependencies

In the General Settings tab where a user selects the addon to enable/disable, when I hover over the AddOn, show the dependencies on hover.

Alternative #1: Indicate that the addon is not loaded by text color (i.e. red)
Alternative #2: Indicate which addon or addons in the case of multi-dependency, which addons were not enabled by text color (i.e. orange)

Example (refer to screenshot below):
Given the following addons installed with multi dependency:

Bagnon_Scrap (depends on Bagnon and Scrap)
BagBrother
Bagnon (depends on BagBrother)
Scrap
With Scrap and Bagnon_Scrap initially checked, the text color of Bagnon_Scrap is red (1 on the screenshot below), indicating to the user that this addon is not loadable. When I hover over Bagnon_Scrap, the tooltip will show Scrap as selected (white color) (2) and Bag Brother in orange (3). In addition the "Dependency disabled" message is also displayed (4).

![image](https://github.com/kapresoft/wow-addon-suite/assets/1599306/8653c58d-e871-4c03-bea8-158a4220a8ca)

Leverage AceConfig for streamlined and user-friendly management of addon settings within the **Addon Suite** addon manager. This feature offers an effortless way to create, switch between, and manage various configuration profiles. It intelligently handles addon dependencies, ensuring users are aware of the interconnections between addons. A distinctive color indicator alerts users when an addon cannot be loaded due to a dependency issue, such as a required addon being disabled. Additionally, detailed tooltips provide valuable insights into each addon, including information about its dependencies and the status (enabled or disabled) of those dependencies, offering users a comprehensive overview and control over their addon environment.

## Settings: Minimap


### Favorite Profiles

Enable users to mark certain profiles as favorites at the character level, enhancing the profile switch menu's usability by filtering favorites for quick access via the minimap icon.

![image](https://github.com/kapresoft/wow-addon-suite/assets/1599306/474d28cb-0f90-4777-8137-3c99f66dbdf6)

### Profile Sync Status Indicator

The **Profile Sync Status Indicator** settings in Addon Suite (no. 1 on image) is designed to promptly notify users of any synchronization discrepancies among selected addons. When there is a mismatch due to changes, the minimap icon changes to a red suite icon (no. 2 on the image), serving as a visual alert. Additionally, when integrated with Titan Panel, this feature displays the number of out-of-sync addons directly on the panel, allowing users to quickly gauge the extent of the sync issues without navigating away from their game interface (no. 3 on image). This ensures that users can efficiently manage and rectify any discrepancies in addon configurations, maintaining smooth and error-free operation.

## Settings: Titan Panel Support

Addon Suite offers enhanced functionality when integrated with Titan Panel. By default, the addon’s minimap icon is automatically hidden when it's displayed on Titan Panel (Item 1 on Image) to reduce screen clutter. This setting **Hide Minimap Icon When Added to TitanPanel** can be toggled on or off according to user preference (Item 2 on Image). Additionally, when Addon Suite detects that the configurations of its component addons are out of sync while displayed in Titan Panel, it provides a visual alert by changing the icon color to red and displaying a text status. This feature ensures that users are immediately aware of any discrepancies in addon settings, enhancing overall management and user experience.

![image](https://github.com/kapresoft/wow-addon-suite/assets/1599306/bde08a5f-2238-4b0f-882b-0236d2effff0)
