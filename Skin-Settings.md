## Skin Settings Window

SkinVariables can build a skin settings window from a JSON definition file. The definition lists the categories, groups and settings. The skin supplies a template window that sets how each type of control looks. The script builds the window from the two, opens it, and handles focus, descriptions and search.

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
| `search` | Optional. Adds a search box. Leave it out to disable search. See Search below. |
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
| `control` | Required. `button` or `radiobutton`. |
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


## Search

Add a `search` section to the definition to let users search the settings. `mode` sets where the search box goes.

```json
"search": {
    "mode": "inline",
    "level": "global",
    "description": "Search all skin settings",
    "hinttext": "$LOCALIZE[16017]"
}
```

| Key | Description |
| :--- | :--- |
| `mode` | Optional. `category` or `inline`. Defaults to `category`. See the table below. |
| `level` | Optional. Only used by `inline` mode. `local` or `global`. Defaults to `local`. |
| `label` | Optional. The label of the search box, and of the search category in `category` mode. Defaults to `$LOCALIZE[137]` (Search). |
| `description` | Optional. Shown when the search box or search category is focused. |
| `hinttext` | Optional. Text shown in the empty search box. |

| Mode | Search box | Results |
| :--- | :--- | :--- |
| `category` | In a search category added as the first category. | Matching settings from all categories, shown in the search category. |
| `inline` + `local` | At the top of the settings list in every category. | Hides the settings in the selected category that do not match. |
| `inline` + `global` | At the top of the settings list in every category. | Replaces the selected category's settings with the matching settings from all categories. |

Results update as the user types.

* A setting matches when every search word appears in its label, its group label or its description. Matching ignores case and partial words count.
* The group heading of each matching setting is shown with it.
* A setting's own `visible` condition still applies to search results.

**Inline search**

* While the search box is empty, the selected category shows all its settings as normal.
* Selecting a different category clears the search. Moving focus back to the category that is already selected keeps it.
* The script does not set `<visible>` on an inline search box, so it shows in every category unless the template hides it.

**Category search**

* The search text is kept when switching to other categories and back.
* The search box is only shown while the search category is selected.

The current search is set as a window property:

| Property | Description |
| :--- | :--- |
| `Window.Property(SkinVariables.SkinSettings.Search.Query)` | The search words in lowercase, separated by single spaces. Empty when there is no search. |

💡 Example: Show the search in the header

```
$INFO[Window.Property(SkinVariables.SkinSettings.Search.Query),Search: ]
```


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
| `12` | edit | Template for the search box. Only needed when search is enabled. |

The template controls, and any other controls with ids 7 to 15, are removed from the generated window. A skin only needs templates for the control types its definition uses.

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
| `<visible>` | Groups, settings | Combines the selected category, the search results (see Search above) and its own `visible` condition. |
| `<visible>` | Search box | `category` search mode only. Shown while the search category is selected. |
| `<usealttexture>` | Categories | True while the category is selected. Only togglebuttons use this. |
| `<label2>` | Settings | The `label2` of the setting. |
| `<enable>` | Settings | The `enabled` condition of the setting. |
| `<selected>` | Radiobuttons | The `selected` condition of the setting. |
| `<onclick>` | Buttons, radiobuttons | The `onclick` actions of the setting. |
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


## Window Properties and Control IDs

| Property | Description |
| :--- | :--- |
| `Window.Property(SkinVariables.SkinSettings.Category)` | The key of the selected category. The search category key is `SkinVariables.Search` |
| `Window.Property(SkinVariables.SkinSettings.Search.Query)` | The current search words. See Search above. |

💡 Example: Show the selected category key in the header

```
$INFO[Window.Property(SkinVariables.SkinSettings.Category)]
```

The script assigns control ids from the position of each entry after sorting:

| Item | IDs |
| :--- | :--- |
| Categories | `-200`, `-199`, `-198` ... With `category` search mode, the search category is `-200`. |
| Groups | `-100000`, `-99999` ... |
| Settings | `-200000`, `-199999` ... |
| Search box | `-300000` |

Category ids match the ids of Kodi's own settings category buttons, so actions such as `SetFocus(-200)` work as they do in Kodi's settings windows.

📝 Group and setting ids change when entries are added or moved. Use the category ids for focus, and avoid using the ids of groups or settings in the skin.
