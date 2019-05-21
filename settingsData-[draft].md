# settingsData

Starting in ModernDeck 7.0, we implement an all-new settings management system that dynamically builds the preference page, which makes it easily extensible and retoolable.

## Root/Tabs

The root objects in settingsData are the tabs, which work like so:

	let settingsData = {

		tabOne: {

			tabName: "Tab 1",

			options: {

				// options here

			}

		},

		tabTwo: {

			tabName: "Tab 2",

			enabled: false,

			options: {

				// options here

			}

		}

	}

## Object `tab`

Contains information regarding the tab.

### boolean `tab.enabled` (optional)

`true` = Tab **is** displayed to user.

`false` = Tab is **not** displayed to user.

Default: `true`

### String `tab.tabName`

The string is how the tab is displayed to the user, unlike the internal tab Id.

### String `tab.enum` (optional)

This indicates to the preference loader to use custom UI instead of the standard preference builder. In ModernDeck, this is used for the **About** page and **Mutes** page.

### Object `options`

Subobject that contains each preference, in order of appearance, within the tab.
See below.

# Options

Preference options are flexible and allow for a variety of configurations to help accommodate any sort of preference type.

**Example of a basic, native ModernDeck preference implemented in the system.**

	dockedmodals: {

		headerBefore: "Behavior",

		title: "Use docked modals",

		type: "checkbox",

		activate:{

			disableStylesheet:"undockedmodals"

		},

		deactivate: {

			enableStylesheet:"undockedmodals"

		},
		settingsKey: "mtd_dockedmodals",
		default: false
	}

**Example of an original TweetDeck setting implemented in the system.**

	sensitive: {

		title: "Display media that may contain sensitive content",

		type: "checkbox",

		activate: {

			func: () => {

				TD.settings.setDisplaySensitiveMedia(true);

			}

		},

		deactivate: {

			func: () => {

				TD.settings.setDisplaySensitiveMedia(false);

			}

		},

		queryFunction: () => {

			return TD.settings.getDisplaySensitiveMedia();

		}
	}

## Object _option_

The name of the option should reflect what the option does. Ensure that you're using a unique name for each option.

## _actionParser_ `option.activate`

This will parse the actions for the 

# Activate