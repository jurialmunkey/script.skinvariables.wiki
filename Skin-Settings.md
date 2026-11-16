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

Entries can also have keys of your own. The script ignores them, but the template can use any text value with `$SUBSTITUTE[]`. See Substitutions under Template File below.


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
| `tags` | Optional. A list of tags. Every setting in the group gets these tags. See Tags below. |
| `index` | Optional. Changes the position of the group within its category. See Ordering above. |

❗ Important: A group's `visible` condition only hides the group heading. Add the same `visible` condition to each of its settings to hide them too.


## Settings

All settings take the following keys. `control` decides which type of control is used.

| Key | Description |
| :--- | :--- |
| `label` | The setting label. |
| `control` | Required. `button`, `radiobutton` or `slider`. |
| `group` | Required. The key of the group the setting belongs to. |
| `description` | Shown in the description textbox when the setting is focused. |
| `label2` | Optional. Text shown on the right side of the control. |
| `visible` | Optional. A visibility condition for the setting. |
| `enabled` | Optional. A condition for when the setting can be used. Written to the control's `<enable>` tag. |
| `tags` | Optional. A list of tags. The setting also gets the tags of its group. See Tags below. |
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


### Slider

A slider moves through a list of steps. Each step has its own label, a condition for when it is the current step, and its own actions. Moving the slider to a step runs that step's actions.

```json
"home_rows": {
    "label": "Widget rows",
    "control": "slider",
    "group": "home_widgets",
    "description": "Number of widget rows shown on the home screen",
    "steps": [
        {
            "label": "One",
            "selected": "String.IsEqual(Skin.String(WidgetRows),1)",
            "onclick": [{"action": "Skin.SetString(WidgetRows,1)"}]
        },
        {
            "label": "Two",
            "selected": "String.IsEqual(Skin.String(WidgetRows),2)",
            "onclick": [{"action": "Skin.SetString(WidgetRows,2)"}]
        },
        {
            "label": "Three",
            "selected": "String.IsEqual(Skin.String(WidgetRows),3)",
            "onclick": [{"action": "Skin.SetString(WidgetRows,3)"}]
        }
    ]
}
```

| Key | Description |
| :--- | :--- |
| `steps` | Required. A list of steps. The first step is the left end of the slider and the last step is the right end. |

Each step takes:

| Key | Description |
| :--- | :--- |
| `label` | The label of the step. Plain text, a localized string id or an infolabel, as for other labels. |
| `selected` | Optional. A condition for when this is the current step. |
| `onclick` | Optional. A list of actions run when the slider moves to this step. Each action is an object with an `action` and an optional `condition`. |

* When the window opens and each time focus moves, the slider is set to the first step whose `selected` condition is true. If no step is selected, it stays on the last step that was chosen, or the first step.
* The script runs the actions itself, one after the other, and waits for each one to finish. Each `condition` is checked just before its action runs, so it sees the changes made by the actions before it.
* The slider does not get `<onclick>` tags. The step actions are not written to the window.

The label of the current step is set as a window property. In the slider template use `$SUBSTITUTE[steplabel]`, which is replaced with `$INFO[Window.Property(SkinVariables.SkinSettings.KEY.Label)]` where `KEY` is the setting key.

💡 Example: Slider template with the label and current step

The slider template uses id `16` and Kodi's plain `slider` control. A slider has no label of its own, so put it in a group with labels. The script puts the setting's id on the first `slider` in the group.

```xml
<control type="group" id="16">
    <height>80</height>
    <control type="label">
        <label>$SUBSTITUTE[label]</label>
    </control>
    <control type="label">
        <align>right</align>
        <label>$SUBSTITUTE[steplabel]</label>
    </control>
    <control type="slider">
        <top>60</top>
        <height>16</height>
    </control>
    <description>Setting Slider</description>
</control>
```

📝 Kodi's `sliderex` (id `13` in `SettingsCategory.xml`) cannot be read by scripts, so sliders need their own template with id `16`. Skins using the `SettingsCategory.xml` fallback must add one there.

❗ Important: Only the slider gets the setting's id. Visibility, `<enable>` and the other tags the script sets go on the template control itself, which is the group in the example above. When the template is an `<include>`, the include decides which control gets the `id` param.


## Tags

Tags let users filter the settings by subject, e.g. all settings about colours across every category.

```json
"groups": {
    "home_widgets": {
        "label": "Widgets",
        "category": "home",
        "tags": ["Widgets"]
    }
},
"settings": {
    "home_widget_labels": {
        "label": "Show widget labels",
        "control": "radiobutton",
        "group": "home_widgets",
        "tags": ["Text", "$LOCALIZE[31045]"],
        "selected": "Skin.HasSetting(WidgetLabels)",
        "onclick": [{"action": "Skin.ToggleSetting(WidgetLabels)"}]
    }
}
```

* Groups and settings take a `tags` list. A setting has its own tags plus the tags of its group.
* A tag can be plain text, a localized string id or an infolabel. Tags are matched as written, and shown by their displayed text.
* Search words also match the displayed text of a setting's tags.

To let users pick a tag, add `tags` to the `search` section. The skin places a tags button with id `17` in the template. Clicking it opens a list of tags to choose from. See Tags button under Search below.



## Search

Add a `search` section to the definition to let users search the settings. `mode` sets where the search box goes and which settings it searches.

```json
"search": {
    "mode": "local",
    "description": "Search the settings in this category",
    "hinttext": "$LOCALIZE[16017]"
}
```

| Key | Description |
| :--- | :--- |
| `mode` | Optional. `category`, `local`, `global` or `mixed`. Defaults to `category`. See the table below. |
| `label` | Optional. The label of the search box. Defaults to `$LOCALIZE[137]` (Search). |
| `description` | Optional. Shown when the search box is focused. |
| `hinttext` | Optional. Text shown in the empty search box. |
| `tags` | Optional. An object that adds a tags button. See Tags button below. |
| `category` | Optional. `mixed` mode only. An object with the `label` and `description` of the search category. See Mixed search below. |
| `scope` | Optional. `mixed` mode only. An object that adds a scope button. See Mixed search below. |

| Mode | Search box | Results |
| :--- | :--- | :--- |
| `category` | The first entry in the category list. | Matching settings from all categories, shown while the search box is the selected category. |
| `local` | At the top of the settings list in every category. | Hides the settings in the selected category that do not match. |
| `global` | Where the skin placed the edit control with id `12` in the template. | Replaces the selected category's settings with the matching settings from all categories. |
| `mixed` | Where the skin placed the edit control with id `12` in the template. | Shown in a search category added first in the category list. Can be switched to filter the selected category instead. |

Results update as the user types.

* A setting matches when every search word appears in its label, its group label, its description or its tags. Matching ignores case and partial words count.
* When a tag is selected with the tags button, only settings with that tag match, and the search words then filter those.
* The group heading of each matching setting is shown with it.
* A setting's own `visible` condition still applies to search results.
* The search box uses the edit template (id `12`) in every mode. Keys of the `search` section can be used in the template with `$SUBSTITUTE[]`. See Substitutions under Template File below.

**Category search**

* The search box is added to the category list as the first category, so it uses the category id `-200` and the category key `SkinVariables.Search`. Focusing it selects it like any other category.
* The search text is kept when switching to other categories and back.

**Local search**

* While the search box is empty, the selected category shows all its settings as normal.
* Selecting a different category clears the search. Moving focus back to the category that is already selected keeps it.
* The script does not set `<visible>` on the search box, so it shows in every category unless the template hides it.

**Global search**

* The script does not copy the edit template. It fills in the edit control with id `12` where the skin placed it, and the control keeps id `12`. Place it somewhere in the window outside the settings list, such as the header.
* While the search box is empty, the selected category shows all its settings as normal. Once the user types, the matching settings from all categories are shown, whichever category is selected.
* Selecting a category clears the search, including moving focus back to the category that is already selected.

❗ Important: Global search needs the template to place a visible edit control with id `12`. In Kodi's `SettingsCategory.xml`, id `12` is usually a hidden template control, so global search needs a `script-skinvariables-skinsettings.xml` template.

Because the search box is outside the settings list, the script sets the first and last settings that can be focused in the current view as window properties. Use them to move focus between the search box and the settings list.

| Property | Description |
| :--- | :--- |
| `Window.Property(SkinVariables.SkinSettings.TopControlID)` | The control id of the first setting that is visible and enabled. Empty when no setting can be focused. |
| `Window.Property(SkinVariables.SkinSettings.BottomControlID)` | The control id of the last setting that is visible and enabled. Empty when no setting can be focused. |

📝 These properties are only set in `global` and `mixed` modes. They are updated when focus moves, when a control is clicked and when the category changes. Group headings are not included.

💡 Example: Move between the search box and the settings list

```xml
<control type="edit" id="12">
    <ondown condition="!String.IsEmpty(Window.Property(SkinVariables.SkinSettings.TopControlID))">SetFocus($INFO[Window.Property(SkinVariables.SkinSettings.TopControlID)])</ondown>
    <onup condition="!String.IsEmpty(Window.Property(SkinVariables.SkinSettings.BottomControlID))">SetFocus($INFO[Window.Property(SkinVariables.SkinSettings.BottomControlID)])</onup>
</control>
```

**Mixed search**

Mixed search combines a search category with a search box placed by the skin, like `global` mode.

```json
"search": {
    "mode": "mixed",
    "hinttext": "$LOCALIZE[16017]",
    "category": {
        "label": "All settings",
        "description": "Show and search the settings of every category"
    },
    "scope": {
        "label": "Search all categories",
        "description": "Search every category or only the selected category"
    },
    "tags": {}
}
```

* A search category is added as the first category, with the category id `-200` and the category key `SkinVariables.Search`. Its `label` defaults to `$LOCALIZE[137]` (Search).
* While there is no search, the search category shows the settings of every category, and other categories show their own settings.
* As in `global` mode, the script fills in the edit control with id `12` where the skin placed it, and sets the `TopControlID` and `BottomControlID` properties.
* By default, typing a search or choosing a tag selects the search category, which then shows the matching settings from all categories.
* The search category keeps the search when focus moves away and back. Selecting any other category clears the search.

Add `scope` to let users switch to searching only the selected category. The skin places a radiobutton with id `18` in the template. The script sets its `<selected>` to true while the search covers every category, and clicking it switches the scope.

| Scope | Search box results |
| :--- | :--- |
| All categories (selected) | Selects the search category and shows the matching settings from all categories. |
| Selected category | Hides the settings in the selected category that do not match. In the search category it still searches every category. |

The `scope` object takes a `label` and `description` like other entries. Its keys can be used in the template with `$SUBSTITUTE[]`.

**Tags button**

Add `tags` to the `search` section to add a tags button. It works in every search mode. The skin places a button with id `17` in the template. Clicking it opens a list of tags, and choosing a tag shows only the settings with that tag.

```json
"tags": {
    "label": "Filter by tag",
    "description": "Show only the settings with a tag"
}
```

| Key | Description |
| :--- | :--- |
| `label` | Optional. The label of the button and the heading of the tag list. Defaults to `$LOCALIZE[20459]` (Tags). |
| `description` | Optional. Shown when the button is focused. |

Use `"tags": {}` to add the button with its default label.

* The tags are sorted by their displayed text. While a tag is selected, the list starts with a `$LOCALIZE[231]` (None) entry that clears it.
* The list holds the tags of all settings until the user types search words, then only the tags of the settings that are shown.
* In `category` mode, clicking the button selects the search category first. In `mixed` mode with the selected category scope, the list only holds tags of the selected category, unless it is the search category.
* The selected tag counts as a search, so it is cleared along with the search words, e.g. when the category changes in `local` mode.

❗ Important: The template needs a control with id `17` when `tags` is set, and a control with id `18` when `scope` is set. Both stay where the skin placed them, in the same way as the `global` search box. Neither is part of Kodi's `SettingsCategory.xml`.

The current search is set as window properties:

| Property | Description |
| :--- | :--- |
| `Window.Property(SkinVariables.SkinSettings.Search.Query)` | The search words in lowercase, separated by single spaces. Empty when there is no search. |
| `Window.Property(SkinVariables.SkinSettings.Search.Tag)` | The displayed text of the selected tag. Empty when no tag is selected. |
| `Window.Property(SkinVariables.SkinSettings.Search.Local)` | `mixed` mode only. `true` while the scope is the selected category. Empty while it is all categories. |

💡 Example: Show the search in the header

```
$INFO[Window.Property(SkinVariables.SkinSettings.Search.Query),Search: ]$INFO[Window.Property(SkinVariables.SkinSettings.Search.Tag), - ]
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
| `12` | edit | Template for the search box. Only needed when search is enabled. In `global` and `mixed` search modes this is the search box itself, so place it where it should show. |
| `16` | slider, or a group holding one | Template for `slider` settings. See Slider above. |
| `17` | Any | The tags button. Only needed when the `search` section has `tags`. Place it where it should show. |
| `18` | radiobutton | The scope button. Only needed in `mixed` mode when the `search` section has `scope`. Place it where it should show. |

The template controls, and any other controls with ids 7 to 18, are removed from the generated window. The exceptions are id `12` in `global` and `mixed` search modes, id `17` when the tags button is used and id `18` when the scope button is used. These stay where the skin placed them and keep their ids. A skin only needs templates for the control types its definition uses.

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

The script replaces the id of each copy, fills in any `$SUBSTITUTE[]` tags (see Substitutions below), and then sets these tags on it:

| Tag | Set on | Value |
| :--- | :--- | :--- |
| `<visible>` | Groups, settings | Combines the selected category, the search results (see Search above) and its own `visible` condition. |
| `<usealttexture>` | Categories | True while the category is selected. Only togglebuttons use this. |
| `<enable>` | Settings | The `enabled` condition of the setting. |
| `<selected>` | Radiobuttons, scope button | The `selected` condition of the setting. On the scope button, true while the search covers every category. |
| `<onclick>` | Buttons, radiobuttons | The `onclick` actions of the setting. |

A tag that is set by the script replaces the same tag in the template. All other tags in the template are kept.

The script also adds these tags, but only when the template does not already have them:

| Tag | Added to | Value |
| :--- | :--- | :--- |
| `<label>` | All | The `label` of the entry. |
| `<label2>` | Any entry with a `label2` | The `label2` of the entry. |
| `<hinttext>` | Any entry with a `hinttext` | The `hinttext` of the entry, e.g. the search section. |

A template that has its own `<label>`, `<label2>` or `<hinttext>` keeps it. Use `$SUBSTITUTE[]` in the template's tag to place the entry's value in it.

❗ Important: On an `<include>` template the tags are added as nested content, so the include definition needs a `<nested />` tag where they should go.

**Substitutions**

`$SUBSTITUTE[name]` in the text of a template control is replaced with the value of `name` from the definition entry the copy is made for. Use it to put an entry's values anywhere in the control, not just in the tags the script sets.

```xml
<control type="button" id="7">
    <label>[B]$SUBSTITUTE[label][/B]</label>
    <description>Setting Button</description>
</control>
```

* Any key of the entry with a text value can be used, including keys you add yourself, e.g. `"icon": "special://skin/extras/icons/clock.png"` is used as `$SUBSTITUTE[icon]`. Keys with numbers, lists or objects as values (such as `onclick`) cannot be used.
* `$SUBSTITUTE[label]` can always be used. It is empty when the entry has no `label`. The search box uses the search `label` and its default, `$LOCALIZE[137]`. The `mixed` search category and the tags button use their own `label` and defaults.
* `$SUBSTITUTE[steplabel]` can always be used on slider settings. See Slider above.
* A localized string id in `label`, `label2`, `hinttext` or `description` is given as `$LOCALIZE[id]`, so it still shows as text when mixed with other text. All other values are given exactly as written.
* Names can only use letters, numbers and underscores. A key such as `my.icon` or `my-icon` cannot be used.
* Tags are only replaced in the text between tags, including in nested controls and in include params written as `<param name="x">$SUBSTITUTE[label]</param>`. Attributes, such as `<param name="x" value="..." />`, are not changed.

❗ Important: Every name used in a template must exist on every entry copied from that template. For example, a button template with `<label2>$SUBSTITUTE[label2]</label2>` needs a `label2` on every `button` setting. If a name is missing, the window cannot be built.

📝 The tags the script sets (`<visible>`, `<usealttexture>`, `<enable>`, `<selected>`, `<onclick>`) replace the template's tags of the same name, so `$SUBSTITUTE[]` in those template tags is lost. Use `$SUBSTITUTE[]` in other tags.

💡 Example: Add an icon to each setting

Add your own `icon` key to each setting in the definition.

```json
"home_clock": {
    "label": "Show clock",
    "control": "radiobutton",
    "group": "general_home",
    "icon": "special://skin/extras/icons/clock.png",
    "selected": "!Skin.HasSetting(DisableClock)",
    "onclick": [
        {"action": "Skin.ToggleSetting(DisableClock)"}
    ]
}
```

Then use it in the template. Here the icon goes in an include, so the radiobutton and its icon are copied together.

```xml
<include content="Settings_Radiobutton_Icon">
    <param name="id">8</param>
    <param name="icon">$SUBSTITUTE[icon]</param>
</include>
```

💡 Example: Show the selected category

The script sets `<usealttexture>` on the selected category. With a togglebutton category template, use the alt textures to style it. A togglebutton shows its `<altlabel>` while selected, so set it to `$SUBSTITUTE[label]` to keep the same label in both states.

```xml
<control type="togglebutton" id="10">
    <altlabel>$SUBSTITUTE[label]</altlabel>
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
| `Window.Property(SkinVariables.SkinSettings.Category)` | The key of the selected category. In `category` and `mixed` search modes, the key of the search category is `SkinVariables.Search`. |
| `Window.Property(SkinVariables.SkinSettings.Search.Query)` | The current search words. See Search above. |
| `Window.Property(SkinVariables.SkinSettings.Search.Tag)` | The displayed text of the selected tag. See Tags button above. |
| `Window.Property(SkinVariables.SkinSettings.Search.Local)` | `mixed` search mode only. `true` while the search only covers the selected category. See Mixed search above. |
| `Window.Property(SkinVariables.SkinSettings.TopControlID)` | `global` and `mixed` search modes only. The id of the first setting that can be focused. See Global search above. |
| `Window.Property(SkinVariables.SkinSettings.BottomControlID)` | `global` and `mixed` search modes only. The id of the last setting that can be focused. See Global search above. |
| `Window.Property(SkinVariables.SkinSettings.KEY.Label)` | The label of the current step of the slider setting with the key `KEY`. See Slider above. |

💡 Example: Show the selected category key in the header

```
$INFO[Window.Property(SkinVariables.SkinSettings.Category)]
```

The script assigns control ids from the position of each entry after sorting:

| Item | IDs |
| :--- | :--- |
| Categories | `-200`, `-199`, `-198` ... With `category` and `mixed` search modes, the search category is the first category, `-200`. |
| Groups | `-100000`, `-99999` ... |
| Settings | `-200000`, `-199999` ... |
| Search box | `-200` in `category` mode, `-300000` in `local` mode, `12` in `global` and `mixed` modes. |
| Tags button | `17` |
| Scope button | `18` |

Category ids match the ids of Kodi's own settings category buttons, so actions such as `SetFocus(-200)` work as they do in Kodi's settings windows.

📝 Group and setting ids change when entries are added or moved. Use the category ids for focus, and avoid using the ids of groups or settings in the skin.
