## Search Term History (Script)

SkinVariables allows for storing a history of search terms in a Skin.String or Window.Property

**Add Search Term**

```
RunScript(script.skinvariables,add_skinstring_history=SKINSTRING,value=SEARCHTERM)
```

Replace SKINSTRING with the name of the `Skin.String(SKINSTRING)` to be used.  
Replace SEARCHTERM with the value to put into the search history.

If a term already exists in the history, it is moved to the first position.

**Optional Params**

| Param | Description |
| :--- | :--- |
| `use_window_prop` | Use a `Window.Property()` instead of a `Skin.String()`. <br />Useful if you do not want the search history to persist after closing Kodi. |
| `window_id=ID` | Specify the ID of the `Window(ID).Property()` when `use_window_prop` is enabled. <br />By default the current window will be used. |
| `toggle` | Remove the search term if it exists instead of moving to first position. <br />Useful to create menus where multiple terms are toggled. |
| `separator=' / '` | Specify the separator to be used for the search history. <br />By default a pipe `\|` character is used to avoid conflicts with Kodi's default `/` slash character |


📚  To retrieve the search history in a container list, see the string splitter method below.


## String Splitter (Container)

Splits a string into a list of ListItems where ListItem.Label contains the split term. The `infolabel=` can be any infolabel that would go inside `$INFO[]`

```
plugin://script.skinvariables/?info=get_split_string&amp;infolabel=Skin.String(SKINSTRING)
```


**Optional Params**

| Param | Description |
| :--- | :--- |
| `&amp;separator=' / '` | Specify a different separator than the default `\|` pipe symbol. <br />Useful if you want to split an infolabel from a listitem such as `ListItem.Genre` |
| `&amp;values=TEXT` | Alternative to `infolabel=` if you want to specify text directly. <br />Useful if you want to use `$VAR[]` instead of an infolabel. |

💡 Example: Split Genres into a List

```
plugin://script.skinvariables/?info=get_split_string&amp;infolabel=ListItem.Genre&amp;separator=' / '
```

📝  Use optional params `window_prop=` and `window_id=` to set output to `Window(WINDOW_ID).Property(WINDOW_PROP.X)`

📝  Use optional param `run_script=` to run a [Scripting Engine](Scripting-Engine#running-a-script-from-a-helper) script with the item values when complete.

## Get List of Container ListItem Infolabels (Container)

Gets all unique values for the specified container IDs as a List of ListItems. Multiple container IDs can be specified by separating with a `+`

```
plugin://script.skinvariables/?info=get_container_labels&amp;containers=CONTAINERID&amp;infolabel=INFOLABEL&amp;numitems=$INFO[Container(ID).NumItems]
```

💡 Example: List all studios for all items in containers 5001 and 5002

```
plugin://script.skinvariables/?info=get_container_labels&amp;containers=5001+5002&amp;infolabel=Studio&amp;numitems=$INFO[Container(5001).NumItems]+$INFO[Container(5002).NumItems]
```

❗ Important: The "numitems=" param is not used internally but must be supplied to trick Kodi into refreshing the container by changing the content path when the parent container changes. The value can be anything which will change when you need the container to update.

📚 Use RunPlugin if onclick is preferred
```
<onclick>RunPlugin(plugin://script.skinvariables/?info=get_container_labels&amp;containers=5001+5002&amp;infolabel=Studio&amp;window_property=MyStudios&amp;window_id=Home)</onclick>
```

| Param | Description |
| :--- | :--- |
| `containers=ID` | Required. The parent `Container(ID)` to retrieve the labels from. Multiple container IDs separated with `+` |
| `infolabel=INFOLABEL` | Required. The `Container(ID).Listitem.INFOLABEL` to retrieve from the parent containers. Multiple infolabels separated with `+` |
| `label2=INFOLABEL` | Optional. The`Container(ID).Listitem.INFOLABEL` is added to `ListItem.Label2`. |
| `thumb=INFOLABEL` | Optional. The `Container(ID).Listitem.INFOLABEL` artwork is added to `ListItem.Icon` and `ListItem.Art(thumb)` |
| `window_prop=PROPERTY&amp;window_id=ID` | Optional. Each infolabel is output to `Window(ID).Property(PROPERTY.X)` properties. Additionally, the full list separated by slashes `/` will be outputted to `Window(ID).Property(PROPERTY)` |
| `contextmenu=LABEL;BUILTIN;;LABEL;BUILTIN` | Optional. Generates a context menu for each item. Use `{label}` `{thumb}` `{label2}` to add those labels to the context menu label and builtins. For example `contextmenu=Image for {label};Notification({label},{thumb})` will provide a context menu with the option "Image for X" that pops up a notification with the label and thumb for that item. |

📝  Optionally the container can also be filtered using [filter_value and exclude_value params](https://github.com/jurialmunkey/script.skinvariables/wiki/Filtering-Plugin-and-Library-Directories#exclusion-and-filter-parameters). Useful if you want to provide an edit control to narrow down results.


## Get Padded Panel Splitting Items (Container)

🔖 v2.2.8+

Split a list on a break point and pad with blank items to the specified length for use in a panel control e.g. an episodes ratings heatmap where each new season should start on a new row/column.


```
plugin://script.skinvariables/?info=get_panel_labels&amp;containers=CONTAINERID&amp;infolabel=INFOLABEL&amp;length=8&amp;infoproperties=INFOLABEL;PROPERTYKEY;;INFOLABEL;PROPERTYKEY&amp;reload=$INFO[Container(ID).NumItems]
```

💡 Example: A panel 8 items wide split on seasons for all items in containers 5001 and 5002 and mapping ListItem.Rating to ListItem.Property(rating) and Episode to ListItem.Property(Episode)

```
plugin://script.skinvariables/?info=get_panel_labels&amp;containers=5001+5002&amp;infolabel=Season&amp;length=8&amp;infoproperties=Rating;Rating;;Episode;Episode&amp;reload=$INFO[Container(5001).NumItems]+$INFO[Container(5002).NumItems]
```

❗ Important: The "reload=" param is not used internally but must be supplied to trick Kodi into refreshing the container by changing the content path when the parent container changes. The value can be anything which will change when you need the container to update.

| Param | Description |
| :--- | :--- |
| `containers=ID` | Required. The parent `Container(ID)` to retrieve the labels from. Multiple container IDs separated with `+` |
| `infolabel=INFOLABEL` | Required. The `Container(ID).Listitem.INFOLABEL` to determine where to split rows|
| `length=VALUE` | Optional. How long the rows are to determine padding. Will default to 7 |
| `infoproperties=INFOLABEL;KEY;;INFOLABEL;KEY` | Optional. Retrieves the specified infolabel and maps it to ListItem.Property(KEY) |


## Get Quick Stats (Container)

🔖 v2.2.9+

Groups the items of the specified containers by the value of an infolabel and returns one ListItem per group with the number of items and the percentage of the total. Multiple container IDs can be specified by separating with a `+`

Multi-value labels separated by ` / ` (e.g. Genre) are split so that an item is counted once in each of its groups. Numeric labels (e.g. Year) can be grouped into ranges with the `divisor` param.

```
plugin://script.skinvariables/?info=get_quick_stats&amp;containers=CONTAINERID&amp;infolabel=INFOLABEL&amp;reload=$INFO[Container(ID).NumItems]
```

💡 Example: The top 5 genres for all items in containers 5001 and 5002

```
plugin://script.skinvariables/?info=get_quick_stats&amp;containers=5001+5002&amp;infolabel=Genre&amp;limit=5&amp;reload=$INFO[Container(5001).NumItems]+$INFO[Container(5002).NumItems]
```

💡 Example: Items in container 5001 grouped by decade

```
plugin://script.skinvariables/?info=get_quick_stats&amp;containers=5001&amp;infolabel=Year&amp;divisor=10&amp;reload=$INFO[Container(5001).NumItems]
```

❗ Important: The "reload=" param is not used internally but must be supplied to trick Kodi into refreshing the container by changing the content path when the parent container changes. The value can be anything which will change when you need the container to update.

| Param | Description |
| :--- | :--- |
| `containers=ID` | Required. The parent `Container(ID)` to retrieve the labels from. Multiple container IDs separated with `+` |
| `infolabel=INFOLABEL` | Required. The `Container(ID).Listitem.INFOLABEL` to group items by |
| `divisor=VALUE` | Optional. Groups numeric labels into ranges of this size, e.g. `divisor=10` groups years into decades. The group label is the start of the range (e.g. `1990` for 1990 to 1999). Labels that are not whole numbers are treated as unknown |
| `limit=VALUE` | Optional. Only return the VALUE groups with the most items, ordered from most to fewest. Without a limit, groups are ordered by label |
| `remove_unknown=false` | Optional. Include a group for items with an empty label. Empty labels are removed by default |

| ListItem | Description |
| :--- | :--- |
| `ListItem.Label` | The group value (or the start of the range when using `divisor`) |
| `ListItem.Label2` | The percentage of the total formatted as `X%` |
| `ListItem.Year` | The number of items in the group. Useful for sorting the container by count |
| `ListItem.Property(count)` | The number of items in the group |
| `ListItem.Property(total)` | The number of unique items across all returned groups |
| `ListItem.Property(percent)` | The group count as a percentage of the total, rounded down. Groups can add up to more than 100 when items belong to several groups |
| `ListItem.Property(range_start)` | 🔖 v2.3.4+ Only with `divisor`. The first value in the range, e.g. `1990` |
| `ListItem.Property(range_end)` | 🔖 v2.3.4+ Only with `divisor`. The last value in the range, e.g. `1999` |


## Get Stacked Bar Stats (Container)

🔖 v2.2.9+

Groups items the same way as [Get Quick Stats](#get-quick-stats-container) but returns exactly 100 ListItems (or none when the total is 0) so that the groups can be drawn as a single stacked bar. Each group is repeated once per percent of the bar that it fills, so a group with 25% of the items is returned as 25 consecutive ListItems. Use a list with 100 items fitting the width of the bar so that each ListItem draws 1% of it.

Items in more than one group are shared out so that the groups still fill exactly 100 ListItems.

```
plugin://script.skinvariables/?info=get_stacked_bar_stats&amp;containers=CONTAINERID&amp;infolabel=INFOLABEL&amp;reload=$INFO[Container(ID).NumItems]
```

💡 Example: A bar of the top 5 genres for container 5001 with the remaining genres combined into an "other" segment

```
plugin://script.skinvariables/?info=get_stacked_bar_stats&amp;containers=5001&amp;infolabel=Genre&amp;limit=5&amp;reload=$INFO[Container(5001).NumItems]
```

💡 Example: A bar of decades for container 5001, ordered by decade and weighted by playcount

```
plugin://script.skinvariables/?info=get_stacked_bar_stats&amp;containers=5001&amp;infolabel=Year&amp;divisor=10&amp;sort_by=Year&amp;infovalue=PlayCount&amp;reload=$INFO[Container(5001).NumItems]
```

❗ Important: The "reload=" param is not used internally but must be supplied to trick Kodi into refreshing the container by changing the content path when the parent container changes. The value can be anything which will change when you need the container to update.

All the params of [Get Quick Stats](#get-quick-stats-container) can be used with the following additional params

| Param | Description |
| :--- | :--- |
| `infovalue=INFOLABEL` | Optional. Weights each item by the numeric value of `Container(ID).Listitem.INFOLABEL` instead of counting it as 1 (e.g. `PlayCount`). Values that are empty, not numeric, or negative count as 0 |
| `min=VALUE` | Optional. Removes groups with less than VALUE percent of the total |
| `other=false` | Optional. Do not combine the groups removed by `limit` and `min` into a group labelled `other`. By default they are combined so that the bar still represents every item |
| `sort_by=INFOLABEL` | Optional. Orders the groups by the value of `Container(ID).Listitem.INFOLABEL` of the first item in each group. Values are compared as text. By default groups are ordered from largest to smallest |

Each ListItem has the same labels and properties as [Get Quick Stats](#get-quick-stats-container) for its group, with `count` and `total` summing the `infovalue` weights when that param is used. The following properties are also added

| ListItem | Description |
| :--- | :--- |
| `ListItem.Property(rank)` | The rank of the group by size, where 1 is the largest |
| `ListItem.Property(sort_by)` | The `sort_by` value of the group |
| `ListItem.Property(segment_start)` | Only set on the first ListItem of a group. The position of the group in the bar, starting from 1 |
| `ListItem.Property(segment_center)` | Only set on the middle ListItem of a group. The position of the group in the bar. Useful for placing a single label in the middle of each segment |
| `ListItem.Property(segment_end)` | Only set on the last ListItem of a group. The position of the group in the bar |



## Set Player Subtitle/Audio Stream (Script)

Sets the audio or subtitle stream for the currently playing video to `X` where X is the number of the stream.

```
Runscript(set_player_subtitle=X)
Runscript(set_player_audiostream=X)
```



## Get Player Subtitle/Audio Streams (Container)

Gets a list of subtitles or audio streams for the currently playing video.

```
plugin://script.skinvariables/?info=get_player_streams&amp;stream_type=subtitle
plugin://script.skinvariables/?info=get_player_streams&amp;stream_type=audio
```



## Get JSON RPC (Container)

Run a JSON RPC command and output the return values to a listitem. Optionally can output to window properties. 

See JSON RPC documentation: https://kodi.wiki/view/JSON-RPC_API/v12

```
plugin://script.skinvariables/?info=get_jsonrpc&amp;method=method&amp;param=value

```

💡 Example: Call the [Settings.GetSettingValue](https://kodi.wiki/view/JSON-RPC_API/v12#Settings.GetSettingValue) method and retrieve the setting for myvideos.selectaction. The setting value will be output to `ListItem.Property(value)`

```
plugin://script.skinvariables/?info=get_jsonrpc&amp;method=Settings.GetSettingValue&amp;setting=myvideos.selectaction
```

📚 Use RunPlugin if onclick is preferred. In this example the setting value will be output to `Window(Home).Property(KodiSetting.DefaultSelectAction.Value)`

```
<onclick>RunPlugin(plugin://script.skinvariables/?info=get_jsonrpc&amp;method=Settings.GetSettingValue&amp;setting=myvideos.selectaction&amp;window_prop=KodiSetting.DefaultSelectAction&amp;window_id=Home)</onclick>
```

📝  Use optional param `run_script=` to run a [Scripting Engine](Scripting-Engine#running-a-script-from-a-helper) script with the item values when complete.

## Set Edit Control (Script)

Inputs the TEXT into the edit control at EDITID and then returns focus to RETURNID after the specified wait. The setfocus params are optional and can be removed if you want focus to stay on the edit control.

```
RunScript(script.skinvariables,set_editcontrol=EDITID,text=TEXT,setfocus=RETURNID,setfocus_wait=00:00)
```


## Set Tag to DBID (Script)

```
RunScript(script.skinvariables,set_dbid_tag=TAGNAME,dbtype=DBTYPE,dbid=DBID)
```

Create a tag called TAGNAME for the library item of the specified DBID and DBTYPE. Only works for `dbtype=movie` and `dbtype=tvshow`


## Get Number Sum (Container)

Adds the specified numbers together and outputs to ListItem.Label  

```
plugin://script.skinvariables/?info=get_number_sum&amp;expression=5+12+7
```

💡 Example: Sum of `Container(5001).NumItems` and `Container(5002).NumItems`
```
plugin://script.skinvariables/?info=get_number_sum&amp;expression=0$INFO[Container(5001).NumItems,+,]$INFO[Container(5002).NumItems,+,]
```

📚 To subtract numbers use `+-` to add a negative number.  
💡 Example: Subtract `Container(5002).NumItems` from `Container(5001).NumItems`
```
plugin://script.skinvariables/?info=get_number_sum&amp;expression=0$INFO[Container(5001).NumItems,+,]$INFO[Container(5002).NumItems,+-,]
```

📝  Use optional params `window_prop=` and `window_id=` to set output to window property.

📝  Use optional param `run_script=` to run a [Scripting Engine](Scripting-Engine#running-a-script-from-a-helper) script with the item values when complete.


## Get Encoded String (Container)

Encodes the string using urlquote_plus routine and optionally saves to window property.

```
<content>plugin://script.skinvariables/?info=get_encoded_string&amp;unencoded_paths=true&amp;window_prop=MyEncodedString&amp;window_id=Home&amp;&amp;Umläuts,‡†Special Characters</content>
```

📝  The params `window_prop` and `window_id` are optional.

📝  Use optional param `run_script=` to run a [Scripting Engine](Scripting-Engine#running-a-script-from-a-helper) script with the item values when complete.

📚 Multiple strings can be specified using double ampersand `&amp;&amp;` with each string added to its own listitem and window property:
```
$INFO[Container(ID).ListItemAbsolute(0).Label]
$INFO[Container(ID).ListItemAbsolute(1).Label]
$INFO[Window(WINDOW_ID).Property(WINDOW_PROP.0)]
$INFO[Window(WINDOW_ID).Property(WINDOW_PROP.1)]
```

🔖 2.1.18+ Use the `unencoded_paths=true` param to avoid the strings being passed from being decoded first. Use this param if the original string is not percent encoded and is likely to contain `+` or `%` characters (e.g. a studio string such as "Apple TV+").

📚 Use RunPlugin if onclick is preferred
```
<onclick>RunPlugin("plugin://script.skinvariables/?info=get_encoded_string&amp;window_prop=MyEncodedString&amp;window_id=Home&amp;&amp;Umläuts,‡†Special Characters")</onclick>
```


## Check File Exists (Container)

Checks if file exists and optionally saves path to window property if it does.

```
<content>plugin://script.skinvariables/?info=get_file_exists&amp;window_prop=MyFile&amp;window_id=Home&amp;&amp;special://skin/LICENSE.txt</content>
```

📝  The params `window_prop` and `window_id` are optional.

📝  Use optional param `run_script=` to run a [Scripting Engine](Scripting-Engine#running-a-script-from-a-helper) script with the item values when complete.

📚 Multiple paths can be specified using double ampersand `&amp;&amp;` with each path added to its own listitem and property. The listitem folderpath and window property are filled if the path exists; otherwise they are cleared.

```
$INFO[Container(ID).ListItemAbsolute(0).FolderPath]
$INFO[Container(ID).ListItemAbsolute(1).FolderPath]
$INFO[Window(WINDOW_ID).Property(WINDOW_PROP.0)]
$INFO[Window(WINDOW_ID).Property(WINDOW_PROP.1)]
```

📚 Use RunPlugin if onclick is preferred
```
<onclick>RunPlugin("plugin://script.skinvariables/?info=get_file_exists&amp;window_prop=MyFile&amp;window_id=Home&amp;&amp;special://skin/LICENSE.txt")</onclick>
```




## Check File Size (Container)

Checks the file size and saves the formatted size to a listitem property. Optionally also saves to a window property.

```
<content>plugin://script.skinvariables/?info=get_file_size&amp;window_prop=MyFileSize&amp;window_id=Home&amp;&amp;$INFO[ListItem.FileNameAndPath]</content>
```

📝  The params `window_prop` and `window_id` are optional.

📝  Use optional param `run_script=` to run a [Scripting Engine](Scripting-Engine#running-a-script-from-a-helper) script with the item values when complete.

📚 Multiple paths can be specified using double ampersand &amp;&amp; with each file size added to its own listitem and window properties. The listitem property 'FileSize.UNIT' where UNIT can be B, KB, MB or GB and window property are filled if the path exists; otherwise they are cleared.

```
$INFO[Container(ID).ListItemAbsolute(0).Property(FileSize.GB)]
$INFO[Container(ID).ListItemAbsolute(0).Property(FileSize.MB)]
$INFO[Container(ID).ListItemAbsolute(0).Property(FileSize.KB)]
$INFO[Container(ID).ListItemAbsolute(0).Property(FileSize.B)]
$INFO[Container(ID).ListItemAbsolute(1).Property(FileSize.GB)]
$INFO[Container(ID).ListItemAbsolute(1).Property(FileSize.MB)]
$INFO[Container(ID).ListItemAbsolute(1).Property(FileSize.KB)]
$INFO[Container(ID).ListItemAbsolute(1).Property(FileSize.B)]
$INFO[Window(WINDOW_ID).Property(WINDOW_PROP.0.GB)]
$INFO[Window(WINDOW_ID).Property(WINDOW_PROP.0.MB)]
$INFO[Window(WINDOW_ID).Property(WINDOW_PROP.0.KB)]
$INFO[Window(WINDOW_ID).Property(WINDOW_PROP.0.B)]
$INFO[Window(WINDOW_ID).Property(WINDOW_PROP.1.GB)]
$INFO[Window(WINDOW_ID).Property(WINDOW_PROP.1.MB)]
$INFO[Window(WINDOW_ID).Property(WINDOW_PROP.1.KB)]
$INFO[Window(WINDOW_ID).Property(WINDOW_PROP.1.B)]
```

📚 Use RunPlugin if onclick is preferred
```
<onclick>RunPlugin("plugin://script.skinvariables/?info=get_file_size&amp;window_prop=MyFileSize&amp;window_id=Home&amp;&amp;$INFO[ListItem.FileNameAndPath]")</onclick>
```




