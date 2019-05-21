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

If this tab is an enum page, pass along options as an empty object `{}`

See below for how to implement options.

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

This actionParser is called when a preference needs to be activated. This can occur in two main situations.
If `type` is `"checkbox"`,
1. When the page is first started, and the box is checked
2. When the user checks the box in the Settings window.

If `type` is NOT `"checkbox"`,
1. (Excludes `type "button"` and `type "link"`) When the page is first started, also passing on the current setting to the activateFunc, if applicable.
2. The preference was activated in the Settings menu. How this works depends on the type.

**`type="dropdown"`**

After an option in the dropdown menu is selected.

**`type="textbox"` and `type="textarea"`**

After the user has finished writing text and unfocused the textbox/textarea.

**`type="slider"`**

After the user has let go of the slider in a new position.

**`type="button"` and `type="link"`**

After the user has pressed the button or link

## _actionParser_ `option.deactivate` (`type="checkbox"` only)

_`option.deactivate` only works when `option.type` is checkbox_

The actionParser is called when the checkbox is deactivated 

## _[mixed type]_ `option.default`

This specifies the value it is set to if there is no saved setting value for it before.

## boolean `option.enabled` (optional)

**Hides the option from the menu entirely**, similar to `tab.enabled`

`true` = option **is** displayed to user.

`false` = option is **not** displayed to user.

## String `option.label` (optional)

A supplemental text label for `option.type`s `"button"` and `"link"` 

## String `option.title`

The title is what the preference is called. It is the button text in the case of `option.type` being `"button"`, the text next to a `"checkbox"`, `"slider"`, `"dropdown"`, `"textbox"`, or `"textarea"`. _It is unused on `option.type = "link"`, see `option.label`_

# `actionParser`