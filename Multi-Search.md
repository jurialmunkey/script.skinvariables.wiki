## Multi Search Window

SkinVariables can open a search window that searches many sources at once and combines the results. The sources are the items of a SkinVariables shortcuts menu, plus TMDbHelper discover sources for movies and TV shows. The skin supplies the window file. The script fills its lists, searches as the user types and handles the filter, sort and source buttons.

```
RunScript(script.skinvariables,run_multisearch)
```

Options are added as extra params, separated by commas. Options without a value are switched on by naming them.

```
RunScript(script.skinvariables,run_multisearch,menu=searchwidgets,tmdbhelper_container,progress_dialog)
```

Each time the script runs it:

1. Reads the sources from the shortcuts menu.
2. Loads `script-skinvariables-multisearch.xml` from each resolution folder listed in the skin's `addon.xml`.
3. Adds visibility conditions to the results containers when the skin defines a container for each widget style (see Results Containers below).
4. Writes the result to `special://profile/addon_data/script.skinvariables/multisearch/resources/skins/SKIN_ID/FOLDER/script-skinvariables-multisearch-generated.xml`
5. Opens that window and fills in the search text from the last search.

📝 The window name is `script-skinvariables-multisearch-generated.xml`. Use it in conditions such as `Window.IsVisible(script-skinvariables-multisearch-generated.xml)`

Results update as the user types. Each source is searched on its own, and its results are shown as soon as it finishes, so fast sources do not wait for slow ones.


## Params

| Param | Description |
| :--- | :--- |
| `menu=NAME` | Optional. The shortcuts menu that lists the sources. Defaults to `searchwidgets`. |
| `skin=SKIN_ID` | Optional. The shortcuts folder to read the menu from. Defaults to the current skin, followed by `-USER` when `Skin.String(SkinVariables.SkinUser)` is set, as for other shortcuts menus. |
| `paths=FILE` | Optional. The search paths file. Defaults to `special://skin/shortcuts/skinvariables-multisearch-paths.json`. See Search Paths below. |
| `containers=FILE` | Optional. The results containers file. Defaults to `special://skin/shortcuts/skinvariables-multisearch-containers.json`. See Results Containers below. |
| `styles=FILE` | Optional. The content type styles file. Defaults to `special://skin/shortcuts/skinvariables-multisearch-styles.json`. See Content Type Styles below. |
| `limit=NUMBER` | Optional. The most results shown in each list. Defaults to `100`. |
| `query=TEXT` | Optional. The search text the window opens with. Without this param, the window opens with the last search made with the same `menu` in this Kodi session. Use `query=` to open with an empty search. |
| `no_discover` | Optional. Leaves out the TMDbHelper discover sources. See Discover Sources below. |
| `discover_style=STYLE` | Optional. The widget style of the discover sources' results. |
| `source_buttons=TYPE` | Optional. Which buttons the source list (id `200`) shows: `both`, `sources` or `content`. Defaults to `both`. See Source List below. |
| `mediatype_lists` | Optional. Fills a list for each content type (ids `501` to `510`) instead of using the source list. See Content Type Lists below. |
| `no_all_list` | Optional. With `mediatype_lists`, leaves the list of all results empty. See Content Type Lists below. |
| `tmdbhelper_container` | Optional. Sets `TMDbHelper.WidgetContainer` to the container of the top list. See TMDbHelper Widget Container below. |
| `progress_dialog` | Optional. Shows a background progress dialog while the sources are searched. See Progress Dialog below. |

💡 Example: Open the search from a home menu item

```xml
<onclick>RunScript(script.skinvariables,run_multisearch,tmdbhelper_container,progress_dialog,mediatype_lists,no_all_list)</onclick>
```


## Sources

The sources are the items of the shortcuts menu set by `menu`, in the order of the menu. Users can add, remove and order them in the same way as other SkinVariables shortcuts menus. Menu items without a `path` are skipped.

Each source uses these keys of its menu item:

| Key | Description |
| :--- | :--- |
| `label` | The source label, shown in the source list and sources dialog. Can be a localized string id or `$LOCALIZE[]`. |
| `icon` | The source icon. |
| `path` | Required. The name of a search path from the search paths file, or a full path. See Search Paths below. |
| `target` | Optional. The window that opens folder results, e.g. `videos` or `music`. Defaults to `music` for `musicdb://` and `plugin.audio.*` paths, and `videos` for everything else. |
| `widget_style` | Optional. The widget style of the source's results. Decides the results container. See Results Containers below. |

Only sources with search text are searched, so an empty search shows no results unless a discover source is enabled.

**Search Paths**

The search paths file gives names to search paths, so that menu items can use the name in `path` instead of the full path.

```json
{
    "DefaultSearch-Movies": "videodb://movies/titles/?xsp=...{query}...",
    "DefaultSearch-MovieActors": "plugin://script.skinvariables/?info=get_filter_dir&filter_key=title&filter_value={query}&&videodb://movies/actors",
    "TMDbHelper-Movies": "plugin://plugin.video.themoviedb.helper/?info=search&tmdb_type=movie&query={query}"
}
```

The search text is placed in the path with one of these placeholders:

| Placeholder | Value |
| :--- | :--- |
| `{query}` | The search text, URL encoded. |
| `{query_double}` | The search text, URL encoded twice. Use it inside a path that is itself URL encoded in another path. |
| `{query_raw}` | The search text as typed. |

* A `path` that is not a name in the file is used as a full path.
* A full path without a placeholder has the URL encoded search text added to the end, e.g. `plugin://plugin.example/?mode=search&query=`.
* Other braces in the path are kept as written. Only the three placeholders are replaced.
* Leading and trailing spaces are removed from the search text.

**Results**

Results that are the same item from the same plugin or library are only shown once. Two results are the same when they come from the same plugin (or library, e.g. `videodb`), have the same content type, title, show title, season and episode, and the same TMDb id. Results without a TMDb id are compared by IMDb id, and then by all their unique ids. Results without unique ids are never removed.

Each result has these listitem properties:

| Property | Description |
| :--- | :--- |
| `ListItem.Property(widget_style)` | The `widget_style` of the result's source. |
| `ListItem.Property(widget_target)` | The `target` of the result's source. |
| `ListItem.Property(widget_icon)` | The `icon` of the result's source. |
| `ListItem.Property(widget_rank)` | The position of the result in its source's results, starting at 1. |

Clicking a folder result opens it in its source's `target` window. Clicking any other result plays it. The info action opens the info dialog of the focused result. When the user returns from an opened result, focus goes back to the same result.

📝 Each source's results for a search are cached for a day in `special://profile/addon_data/script.skinvariables/multisearch/multisearch.db`, so repeating a search is quick. Empty results are not cached.


## Discover Sources

Unless the `no_discover` param is used, two TMDbHelper discover sources are listed before the shortcuts menu sources: Discover movies and Discover TV shows. They need TMDbHelper.

* They search TMDb for the search text, and also show results without search text, discovered from the filters and sort method alone. With a discover source enabled, opening the window with an empty search shows popular movies and TV shows.
* The genre, decade, hide unaired and sort options are passed to TMDb, so changing them looks up new results instead of only filtering the ones already found.
* While a discover source is enabled, the genre and decade dialogs list every genre and decade TMDb can discover, without result counts.
* A discover source is skipped when the chosen genre only exists for the other type.
* Their results use the widget style from the `discover_style` param.


## Window File

The skin supplies a window file named `script-skinvariables-multisearch.xml` in each resolution folder. It is a normal window file. The script uses these control ids.

| ID | Type | Description |
| :--- | :--- | :--- |
| `100` | edit | Required. The search box. Results update each time its text changes. |
| `101` | list | Required. An on screen keyboard. Filled with letter keys, a space key and a backspace key. Clicking a key changes the search text. Hide it if the skin does not want a keyboard. |
| `102` | button | Optional. Sources button. Opens a dialog to choose which sources are searched. |
| `103` | button | Optional. Sort button. Opens a dialog to choose the sort method. |
| `104` | button | Optional. Genre button. Opens a dialog to filter the results by genre. |
| `105` | button | Optional. Decade button. Opens a dialog to filter the results by decade. |
| `106` | button | Optional. Reset button. Clears the search text and filters and enables every source. |
| `107` | button | Optional. Content type button. Opens a dialog to filter the results by content type. |
| `108` | button | Optional. Hide unaired button. Switches hiding unaired results on and off. |
| `109` | button | Optional. Close button. Closes the window. See Closing the Window below. |
| `200` | list | Optional. Source list. See Source List below. |
| `50` | container | Required. The results container. Other ids can be added with the results containers file. See Results Containers below. |
| `501` to `510` | container | Content type lists. Required with the `mediatype_lists` param, otherwise unused. See Content Type Lists below. |

❗ Important: The script fills the required controls without checking for them, so the window cannot open while one is missing. Every container listed in the results containers file is required too.

Each item of the keyboard list (`101`) has a `ListItem.Property(key)`: the letter, `space` or `backspace`. Its label is the upper case letter, `_` or `<`.

**Closing the Window**

The window does not close on back. Kodi runs the skin's `<onback>` actions before the script sees the action, so the script cannot tell whether the skin already used back to move focus. Instead:

* PreviousMenu closes the window.
* Clicking the close button (`109`) closes the window. Send a click to it where back should close the window.

Closing through the script stores the search text for the next time the window opens, and stops the searches still running.

💡 Example: Close on back from the search box

```xml
<control type="edit" id="100">
    <onback>SendClick(109)</onback>
</control>
<control type="button" id="109">
    <visible>false</visible>
</control>
```

**Buttons**

| Button | Behaviour |
| :--- | :--- |
| Sources (`102`) | A multi select dialog of the sources. Choosing none keeps the sources already enabled. With `mediatype_lists`, a select dialog of All and each source instead, so either every source or one source is searched. |
| Sort (`103`) | A select dialog of the sort methods. The first, used when the window opens, keeps each source's own order and takes the first result of each source, then the second result of each source and so on. The others sort by title, year, premiered date or rating. Year, premiered and rating sort newest or highest first. The sort method is kept by the reset button. |
| Genre (`104`), Decade (`105`), Content type (`107`) | A select dialog of the values found in the results of every source, with the number of results for each, after `Any`, which clears the filter. The counts follow the other filters but not the selected source. |
| Hide unaired (`108`) | Switched on when the window opens. Hides movies, TV shows, seasons and episodes whose premiered date is after today, or that have no premiered date. Other results are always shown. |
| Reset (`106`) | Clears the search text, returns the filters to their defaults (hide unaired on) and enables every source. |

* Filters are applied to each source's results before they are combined and limited, so filtering never leaves fewer results than the limit when more matching results exist.
* Results with several genres count for each genre. Decades are listed newest first, e.g. `1980s`.
* Content types are movie, set, TV show, season, episode, music video, artist, album, song and Other. Other holds results without a known `ListItem.DBType`.
* Changing the sources, sort method or filters searches again. Results already found are reused, so only newly enabled sources and discover sources are looked up.


## Source List

Add a list with id `200` to the window to let users pick whose results are shown. The script fills it with an item for each set of results:

1. All, the results of every enabled source.
2. An item for each content type with results, e.g. Movies, TV shows, Episodes.
3. An item for each source with results.

The `source_buttons` param decides which items are listed after All: `both` (the default) lists content types and sources, `content` lists only content types and `sources` lists only sources.

* Focusing the list or moving its selection shows the results of the selected item in the results container.
* Clicking an item opens a select dialog of the items, with the number of results for each.
* Items without results are left out. When one item has the same results as All, e.g. when only one source has results or every result is a movie, All is left out and that item is shown instead.
* When the selected item is left out after a search, the first item is selected.

Each item has:

| Infolabel | Description |
| :--- | :--- |
| `ListItem.Label` | The item label. |
| `ListItem.Icon` | The source icon. Empty for All and content types. |
| `ListItem.Property(target)` | The source `target`. Empty for All and content types. |
| `ListItem.Property(widget_style)` | The source `widget_style`. Empty for All and content types. |

📝 The script only fills the source list when every resolution folder's window file has a control (or an `<include>` with an `id` param) with id `200`. Without it, the results container always shows all results. The source list is not used with the `mediatype_lists` param.

The window properties below can be used to show buttons for each set of results without the source list.


## Results Containers

All the results shown are added to one results container. Without a containers file, they are always added to the container with id `50`.

To use a different container for each widget style, list the styles in the containers file with the id of their container.

```json
{
    "Landscape": 50,
    "Poster": 51,
    "Square": 52
}
```

* The results are added to the container for the most common `widget_style` of the results. On a tie, the style of the first result wins. Styles not in the file use container `50`.
* The script adds a `<visible>` condition to each of these containers, and to `50`, in the generated window, so only the container in use is shown. The window property `SkinVariables.MultiSearch.Container` holds its id.
* The containers stay in the window file where the skin placed them. The script only adds the condition.

❗ Important: A container in the file must be in the window file with the same id. Use the same layout for every container except the item size and artwork.

**Content Type Styles**

The styles file sets a widget style for each content type. Results then count towards the style of their content type instead of the style of their source, and the results of a content type button or content type list always use the style of their type.

```json
{
    "movie": "Poster",
    "set": "Poster",
    "tvshow": "Poster",
    "season": "Poster",
    "episode": "Landscape",
    "musicvideo": "Landscape",
    "artist": "Square",
    "album": "Square",
    "song": "Square",
    "other": "Landscape"
}
```

Content types left out of the file use the `widget_style` of the result's source.


## Content Type Lists

With the `mediatype_lists` param, the window shows a list for each content type alongside the list of all results. Use it for a layout with a row for each content type instead of the source list.

| ID | Content type |
| :--- | :--- |
| `501` | Movies |
| `502` | Sets |
| `503` | TV shows |
| `504` | Seasons |
| `505` | Episodes |
| `506` | Music videos |
| `507` | Artists |
| `508` | Albums |
| `509` | Songs |
| `510` | Other |

* The list of all results uses the results containers as usual. The skin sets the style of each content type list.
* While a search updates, only the list of all results is shown and the content type lists are empty. They are filled once every source has finished.
* A content type list with the same results as the list of all results is left empty. The property `SkinVariables.MultiSearch.Source.All.Label` then holds the label of that content type, so the skin can label the list of all results after it. Otherwise it holds All.
* The sources button chooses between searching every source and searching one source.

Add the `no_all_list` param to leave out the list of all results. Its container stays empty, no content type list is left empty for repeating it, and each content type list updates as each source finishes.

💡 Example: Content type row with a heading

```xml
<control type="group">
    <visible>!String.IsEmpty(Window.Property(SkinVariables.MultiSearch.Source.DBType.movie.HasResults))</visible>
    <control type="label">
        <label>$LOCALIZE[342]</label>
    </control>
    <control type="panel" id="501">
        ...
    </control>
</control>
```


## TMDbHelper Widget Container

With the `tmdbhelper_container` param, the script sets the window property `TMDbHelper.WidgetContainer` to the id of the container of the shown list with the lowest id. TMDbHelper reads it from the window when the skin enables `TMDbHelper.UseLocalWidgetContainer`, so its widget infolabels follow the results.

It is updated each time the lists are filled. When no list has results, it is the container of the list of all results.


## Progress Dialog

With the `progress_dialog` param, a background progress dialog shows while sources are searched. Its heading names the search text and its message names the source being waited on.

* The dialog only opens once a search has run for 0.4 seconds, so quick searches show no dialog.
* It closes 0.2 seconds after every source has finished. Typing more within that time keeps the same dialog.

Without the param, use `SkinVariables.MultiSearch.Busy` to show that a search is running.


## Window Properties

The script sets these properties on the window.

| Property | Description |
| :--- | :--- |
| `Window.Property(SkinVariables.MultiSearch.Busy)` | `true` while the current search is running. Empty once every source has finished. |
| `Window.Property(SkinVariables.MultiSearch.Container)` | The id of the results container in use. |
| `Window.Property(SkinVariables.MultiSearch.Count)` | The number of results in the results container. |
| `Window.Property(SkinVariables.MultiSearch.Source)` | The label of the selected source list item, e.g. All. |
| `Window.Property(SkinVariables.MultiSearch.Source.All.IsShown)` | `true` while the All item is shown. With `mediatype_lists`, `true` while the list of all results has results. |
| `Window.Property(SkinVariables.MultiSearch.Source.All.Label)` | `mediatype_lists` only. All, or the label of the content type when every result has it. |
| `Window.Property(SkinVariables.MultiSearch.Source.DBType.TYPE.HasResults)` | `true` while the content type has results, e.g. `Source.DBType.movie.HasResults`. With `mediatype_lists`, `true` while its content type list has results. `TYPE` is `movie`, `set`, `tvshow`, `season`, `episode`, `musicvideo`, `artist`, `album`, `song` or `other`. |
| `Window.Property(SkinVariables.MultiSearch.Source.N.HasResults)` | `true` while the source at position `N` has results. Counts from `0` in source order, with the discover sources first. |
| `Window.Property(SkinVariables.MultiSearch.Sources.Enabled)` | The number of enabled sources. |
| `Window.Property(SkinVariables.MultiSearch.Sources.Total)` | The number of sources. |
| `Window.Property(SkinVariables.MultiSearch.Sources.Label)` | All while every source is enabled, otherwise the labels of the enabled sources, separated by commas. |
| `Window.Property(SkinVariables.MultiSearch.SortBy)` | The label of the sort method. |
| `Window.Property(SkinVariables.MultiSearch.DBType)` | The chosen content type, e.g. `movie`. Empty for Any. |
| `Window.Property(SkinVariables.MultiSearch.Genre)` | The chosen genre. Empty for Any. |
| `Window.Property(SkinVariables.MultiSearch.Decade)` | The chosen decade, e.g. `1980s`. Empty for Any. |
| `Window.Property(SkinVariables.MultiSearch.HideUnaired)` | `true` while unaired results are hidden. |

The last search text is stored on the Home window for the rest of the Kodi session:

| Property | Description |
| :--- | :--- |
| `Window(Home).Property(SkinVariables.MultiSearch.MENU.Query)` | The search text when the window last closed, where `MENU` is the `menu` param, e.g. `SkinVariables.MultiSearch.searchwidgets.Query`. |

💡 Example: Label the buttons

```xml
<control type="button" id="102">
    <label>Sources: $INFO[Window.Property(SkinVariables.MultiSearch.Sources.Label)]</label>
</control>
<control type="button" id="103">
    <label>Sort: $INFO[Window.Property(SkinVariables.MultiSearch.SortBy)]</label>
</control>
<control type="radiobutton" id="108">
    <label>Hide unaired</label>
    <selected>!String.IsEmpty(Window.Property(SkinVariables.MultiSearch.HideUnaired))</selected>
</control>
```
