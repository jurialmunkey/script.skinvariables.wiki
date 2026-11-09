## Skin Settings Window

SkinVariables can build a skin settings window from a JSON definition file. The definition lists the categories, groups and settings. The skin supplies a template window that sets how each type of control looks. The script builds the window from the two, opens it, and handles focus, descriptions, value stepping and search.

```
RunScript(script.skinvariables,run_skinsettings=special://skin/shortcuts/skinsettings.json)
```

Replace the path with the location of your definition file. Any path Kodi can read (`special://skin/`, `special://profile/` etc) can be used.

💡 Example: Replace the native skin settings window

Make `SkinSettings.xml` close itself and open the scripted window in its place. Pressing back in the scripted window then returns to wherever the skin settings were opened from.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<window>
    <onload>Action(Back)</onload>
    <onload>RunScript(script.skinvariables,run_skinsettings=special://skin/shortcuts/skinsettings.json)</onload>
    <controls />
</window>
```

Each time the script runs it:

1. Reads the definition file.
2. Loads the template for each resolution folder listed in the skin's `addon.xml`.
3. Copies the matching template control for each category, group and setting, and fills in its label, visibility, actions and so on.
4. Writes the result to `special://profile/addon_data/script.skinvariables/skinsettings/resources/skins/SKIN_ID/FOLDER/script-skinvariables-skinsettings-generated.xml`
5. Opens that window. Back or PreviousMenu closes it.

📝 The window name is `script-skinvariables-skinsettings-generated.xml`. Use it in conditions such as `Window.IsVisible(script-skinvariables-skinsettings-generated.xml)`

The window is rebuilt every time it is opened, so changes to the definition or template show the next time the settings are opened.


## Definition File

The definition file is a JSON object with up to four sections.

```json
{
    "search": {
        "description": "Search all skin settings",
        "hinttext": "Type to search"
    },
    "categories": {
        "general": {
            "label": "General",
            "description": "General skin settings"
        }
    },
    "groups": {
        "general_home": {
            "label": "Home",
            "category": "general"
        }
    },
    "settings": {
        "home_clock": {
            "label": "Show clock",
            "control": "radiobutton",
            "group": "general_home",
            "description": "Show the clock in the top bar",
            "selected": "!Skin.HasSetting(DisableClock)",
            "onclick": [
                {"action": "Skin.ToggleSetting(DisableClock)"}
            ]
        }
    }
}
```

| Section | Description |
| :--- | :--- |
| `search` | Optional. Adds a search category as the first category. Leave it out to disable search. |
| `categories` | Required. The categories shown in the category list on the left. |
| `groups` | Required. Group headings in the settings list. Each group belongs to one category. |
| `settings` | Required. The settings controls. Each setting belongs to one group. |

Entries in each section are objects keyed by a unique name. The key is used to link groups to categories and settings to groups.

**Ordering**

Entries are shown in the order they are written in the file. Add `"index": NUMBER` to an entry to move it. Entries are sorted by index, and entries without an index use their position in the file as their index (counting from 0). Entries with the same index keep the order they are written in.

In the settings list, settings are shown under their group, and groups are shown in the order of their categories.

**Labels**

Any `label`, `label2` or `description` value can be:

| Value | Example |
| :--- | :--- |
| Plain text | `"Show clock"` |
| A localized string id | `"31060"` |
| An infolabel | `"$LOCALIZE[31060]"`, `"$INFO[Skin.String(Name)]"`, `"$VAR[Label_Name]"` |

📝 Search matches against the displayed text of these labels, so localized strings are searched in the user's language.


## Categories

```json
"categories": {
    "appearance": {
        "label": "$LOCALIZE[480]",
        "description": "Change how the skin looks"
    }
}
```

| Key | Description |
| :--- | :--- |
| `label` | The category label. |
| `description` | Shown in the description textbox when the category is focused. |
| `index` | Optional. Changes the position of the category. See Ordering above. |

As in Kodi's own settings windows, focusing a category shows its settings. There is no need to click.


## Groups

```json
"groups": {
    "appearance_colors": {
        "label": "Colours",
        "category": "appearance",
        "visible": "Skin.HasSetting(EnableColors)"
    }
}
```

| Key | Description |
| :--- | :--- |
| `label` | The group heading. |
| `category` | Required. The key of the category the group belongs to. |
| `visible` | Optional. A visibility condition for the group heading. |
| `index` | Optional. Changes the position of the group within its category. See Ordering above. |

❗ Important: A group's `visible` condition only hides the group heading. Add the same `visible` condition to each of its settings to hide them too.


## Settings

All settings take the following keys. `control` decides which type of control is used.

| Key | Description |
| :--- | :--- |
| `label` | The setting label. |
| `control` | Required. One of `button`, `radiobutton`, `spincontrol` or `slider`. |
| `group` | Required. The key of the group the setting belongs to. |
| `description` | Shown in the description textbox when the setting is focused. |
| `label2` | Optional. Text shown on the right side of the control. |
| `visible` | Optional. A visibility condition for the setting. |
| `enabled` | Optional. A condition for when the setting can be used. Written to the control's `<enable>` tag. |
| `index` | Optional. Changes the position of the setting within its group. See Ordering above. |


### Button

A button runs its onclick actions when clicked.

```json
"home_position": {
    "label": "Menu position",
    "control": "button",
    "group": "home_menu",
    "description": "Switch between a horizontal and vertical menu",
    "label2": "$VAR[Label_Setting_Sidemenu]",
    "onclick": [
        {"action": "Skin.ToggleSetting(HomeSwitcher.Vertical)"}
    ]
}
```

| Key | Description |
| :--- | :--- |
| `onclick` | A list of actions. Each action is an object with an `action` and an optional `condition`. Each becomes an `<onclick>` tag on the control. |

💡 Example: Open an addon, or install it if it is missing

```json
"onclick": [
    {"action": "RunScript(script.example)", "condition": "System.HasAddon(script.example)"},
    {"action": "InstallAddon(script.example)", "condition": "!System.HasAddon(script.example)"}
]
```


### Radiobutton

A radiobutton takes the same keys as a button, plus a condition for when it is selected.

```json
"spotlight_slide": {
    "label": "Slide animation",
    "control": "radiobutton",
    "group": "home_spotlight",
    "selected": "Skin.HasSetting(Spotlight.EnableSlide)",
    "onclick": [
        {"action": "Skin.ToggleSetting(Spotlight.EnableSlide)"}
    ]
}
```

| Key | Description |
| :--- | :--- |
| `selected` | A condition for when the radiobutton shows as selected. Written to the control's `<selected>` tag. |
| `onclick` | Same as for a button. |


### Spincontrol and Slider

Spincontrols and sliders store one value from a list in a `Skin.String()`. The script handles changing the value, so they do not take `onclick` actions.

```json
"widget_rows": {
    "label": "Widget rows",
    "control": "spincontrol",
    "group": "widgets_layout",
    "description": "Number of widget rows to show",
    "skinstring": "WidgetRows",
    "values": {
        "one": {"label": "One", "value": ""},
        "two": {"label": "Two", "value": "2"},
        "three": {"label": "Three", "value": "3"}
    }
}
```

| Key | Description |
| :--- | :--- |
| `skinstring` | Required. The name of the `Skin.String()` that stores the value. |
| `values` | Required. The values to choose from, keyed by name. Each value has a `label` to display and the `value` to store. Values can also take an `index` to change their order. |

| Control | Left / Right | Click |
| :--- | :--- | :--- |
| `spincontrol` | Previous / next value. Wraps around at either end. | Next value. |
| `slider` | Previous / next value. Stops at the first and last values. | Nothing. |

The value is saved as soon as it changes.

* A value of `""` resets the skin string with `Skin.Reset()` rather than setting it to an empty string.
* If the skin string does not match any value, the first value is shown. Nothing is saved until the user changes the value.
* The label of the current value is shown in `label2` unless the setting has its own `label2`.
* The template control's `<onleft>` and `<onright>` are set to `noop`, so left and right change the value instead of moving focus.

The current value is also set as window properties:

| Property | Description |
| :--- | :--- |
| `Window.Property(SkinVariables.SkinSettings.KEY.Label)` | The label of the current value. |
| `Window.Property(SkinVariables.SkinSettings.KEY.Value)` | The stored value. |

Replace `KEY` with the key of the setting, e.g. `SkinVariables.SkinSettings.widget_rows.Label`

📝 If the slider template is a `<control type="slider">`, the script moves the slider bar to match the current value. Kodi does not let scripts change `sliderex` or `spincontrolex` controls, so use a `button`, or a plain `slider`, for these templates and show the value in `label2`.


## Search

Adding a `search` section to the definition adds a search category as the first category. Its settings area shows a search box followed by the settings that match.

```json
"search": {
    "label": "$LOCALIZE[137]",
    "description": "Search all skin settings",
    "hinttext": "$LOCALIZE[16017]"
}
```

| Key | Description |
| :--- | :--- |
| `label` | Optional. The label of the search category and search box. Defaults to `$LOCALIZE[137]` (Search). |
| `description` | Optional. Shown when the search category or search box is focused. |
| `hinttext` | Optional. Text shown in the empty search box. |

Results update as the user types.

* A setting matches when every search word appears in its label, its group label or its description. Matching ignores case and partial words count.
* The group heading of each matching setting is shown with it.
* A setting's own `visible` condition still applies to search results.


## Template File

The skin supplies a template named `script-skinvariables-skinsettings.xml` in each resolution folder, e.g. `1080i/script-skinvariables-skinsettings.xml`. It is a normal window file with these control ids:

| ID | Type | Description |
| :--- | :--- | :--- |
| `3` | grouplist | Required. The category list. Category buttons are added to it. |
| `5` | grouplist | Required. The settings list. Group headings and settings are added to it. |
| `6` | textbox | Required. Shows the description of the focused item. |
| `10` | Any | Template for category buttons. Use a `togglebutton` to show the selected category. |
| `14` | Any | Template for group headings. Usually a label. |
| `7` | Any | Template for `button` settings. |
| `8` | Any | Template for `radiobutton` settings. |
| `9` | Any | Template for `spincontrol` settings. |
| `13` | Any | Template for `slider` settings. |
| `12` | edit | Template for the search box. Only needed when search is enabled. |

The template controls (ids 7 to 15) are removed from the generated window. A skin only needs templates for the control types its definition uses.

A template control can be a `<control>` with an `id` attribute, or an `<include>` that passes the id as a param. If the same id appears more than once, the first one in the file is used.

```xml
<control type="radiobutton" id="8">
    <width>800</width>
    <height>80</height>
    <description>Setting Radiobutton</description>
</control>

<include content="Settings_Button">
    <param name="id">7</param>
    <param name="control">button</param>
    <description>Setting Button</description>
</include>
```

The script replaces the id of each copy, and sets these tags on it:

| Tag | Set on | Value |
| :--- | :--- | :--- |
| `<label>` | All | The `label` of the entry. |
| `<visible>` | Groups, settings, search box | Shown when its category is selected or it matches the search, plus its own `visible` condition. |
| `<usealttexture>` | Categories | True while the category is selected. Only togglebuttons use this. |
| `<label2>` | Settings | The `label2` of the setting, or the current value label for spincontrols and sliders. |
| `<enable>` | Settings | The `enabled` condition of the setting. |
| `<selected>` | Radiobuttons | The `selected` condition of the setting. |
| `<onclick>` | Buttons, radiobuttons | The `onclick` actions of the setting. |
| `<onleft>` `<onright>` | Spincontrols, sliders | `noop` |
| `<hinttext>` | Search box | The `hinttext` of the search section. |

A tag that is set by the script replaces the same tag in the template. All other tags in the template are kept.

❗ Important: On an `<include>` template the tags are added as nested content, so the include definition needs a `<nested />` tag where they should go.

💡 Example: Show the selected category

The script sets `<usealttexture>` on the selected category. With a togglebutton category template, use the alt textures to style it.

```xml
<control type="togglebutton" id="10">
    <texturefocus>common/focus.png</texturefocus>
    <texturenofocus />
    <alttexturefocus>common/focus.png</alttexturefocus>
    <alttexturenofocus colordiffuse="66FFFFFF">common/white.png</alttexturenofocus>
    <description>Category Button</description>
</control>
```

📝 The selected category stays selected while focus is in the settings list, so `$INFO[System.CurrentControl]` does not give its label there. To show the selected category's label, store it in a window property from the template's `<onfocus>`, e.g. `<onfocus>SetProperty(CategoryLabel,$INFO[System.CurrentControl])</onfocus>`.

**Fallback to SettingsCategory.xml**

If a resolution folder has no `script-skinvariables-skinsettings.xml`, the script uses the skin's `SettingsCategory.xml` as the template. Kodi uses the same ids in that window, so most skins work without a template file.

In this case spincontrols and sliders use the button template `7`, because Kodi's own spincontrol and slider templates are `spincontrolex` and `sliderex` controls which scripts cannot change.


## Window Properties and Control IDs

| Property | Description |
| :--- | :--- |
| `Window.Property(SkinVariables.SkinSettings.Category)` | The key of the selected category. The search category key is `SkinVariables.Search` |
| `Window.Property(SkinVariables.SkinSettings.KEY.Label)` | The label of the current value of spincontrol or slider setting `KEY`. |
| `Window.Property(SkinVariables.SkinSettings.KEY.Value)` | The stored value of spincontrol or slider setting `KEY`. |

💡 Example: Show the selected category key in the header

```
$INFO[Window.Property(SkinVariables.SkinSettings.Category)]
```

The script assigns control ids from the position of each entry after sorting:

| Item | IDs |
| :--- | :--- |
| Categories | `-200`, `-199`, `-198` ... When search is enabled, the search category is `-200`. |
| Groups | `-100000`, `-99999` ... |
| Settings | `-200000`, `-199999` ... |
| Search box | `-300000` |

Category ids match the ids of Kodi's own settings category buttons, so actions such as `SetFocus(-200)` work as they do in Kodi's settings windows.

📝 Group and setting ids change when entries are added or moved. Use the category ids for focus, and avoid using the ids of groups or settings in the skin.
