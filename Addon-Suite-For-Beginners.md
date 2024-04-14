# Addon Suite: A World of Warcraft Addon

## Minimap

### Minimap Icon for Quick Profile Switching and Configuration Access

A minimap icon is available for quick access, allowing users to effortlessly switch between their favorite profiles and open the addon's configuration settings directly from the minimap.
&nbsp;

![image](https://github.com/kapresoft/wow-addon-suite/assets/1599306/68585ad4-0375-4e8d-9b32-3049b37e38c7)

### Synchronizing with the selected profile

The **Addon Suite** addon manager enhances your UI experience with a dynamic minimap icon feature. When the addons configured for your selected profile are out of sync, the icon adopts a reddish hue to signal the discrepancy. For a hassle-free synchronization and UI reload, simply ALT-LEFT-Click on the minimap icon. This quick-fix functionality is conveniently detailed in the tooltip that appears upon hovering over the icon, ensuring you're always in perfect sync with a single click.

![image](https://github.com/kapresoft/wow-addon-suite/assets/1599306/285eee12-ffdb-4aef-938b-18abd54bfec4)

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

![image](https://github.com/kapresoft/wow-addon-suite/assets/1599306/cf392a95-fefb-44b1-9186-85a4ce20d70c)

## Settings: Titan Panel Support

Certainly! Here’s a concise Wiki topic paragraph for the "Settings: Titan Panel Support" section of your WoW addon "Addon Suite":

---

## Settings: Titan Panel Support

Addon Suite offers enhanced functionality when integrated with Titan Panel. By default, the addon’s minimap icon is automatically hidden when it's displayed on Titan Panel (Item 1 on Image) to reduce screen clutter. This setting **Hide Minimap Icon When Added to TitanPanel** can be toggled on or off according to user preference (Item 2 on Image). Additionally, when Addon Suite detects that the configurations of its component addons are out of sync while displayed in Titan Panel, it provides a visual alert by changing the icon color to red and displaying a text status. This feature ensures that users are immediately aware of any discrepancies in addon settings, enhancing overall management and user experience.

![image](https://github.com/kapresoft/wow-addon-suite/assets/1599306/bde08a5f-2238-4b0f-882b-0236d2effff0)
