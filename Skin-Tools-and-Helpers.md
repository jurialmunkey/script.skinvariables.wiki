## Search Term History (Script)

SkinVariables allows for storing a history of search terms in a Skin.String or Window.Property

### Add Search Term

```
RunScript(script.skinvariables,add_skinstring_history=SKINSTRING,value=SEARCHTERM)
```

Replace SKINSTRING with the name of the `Skin.String(SKINSTRING)` to be used.  
Replace SEARCHTERM with the value to put into the search history.

If a term already exists in the history, it is moved to the first position.

#### Optional Params

| Param | Description |
| :--- | :--- |
| `use_window_prop` | Use a `Window.Property()` instead of a `Skin.String()`. <br />Useful if you do not want the search history to persist after closing Kodi. |
| `window_id=ID` | Specify the ID of the `Window(ID).Property()` when `use_window_prop` is enabled. <br />By default the current window will be used. |
| `toggle` | Remove the search term if it exists instead of moving to first position. <br />Useful to create menus where multiple terms are toggled. |
| `separator=' / '` | Specify the separator to be used for the search history. <br />By default a pipe `\|` character is used to avoid conflicts with Kodi's default `/` slash character |


📚  To retrieve the search history in a container list, see the string splitter method below.


## String Splitter (Container)

```
plugin://script.skinvariables/?info=get_split_string&amp;infolabel=Skin.String(SKINSTRING)
```

Splits a string into a list of ListItems where ListItem.Label contains the split term. The `infolabel=` can be any infolabel that would go inside `$INFO[]`

#### Optional Params

| Param | Description |
| :--- | :--- |
| `&amp;separator=' / '` | Specify a different separator than the default `\|` pipe symbol. <br />Useful if you want to split an infolabel from a listitem such as `ListItem.Genre` |
| `&amp;values=TEXT` | Alternative to `infolabel=` if you want to specify text directly. <br />Useful if you want to use `$VAR[]` instead of an infolabel. |

💡 Example: Split Genres into a List

```
plugin://script.skinvariables/?info=get_split_string&amp;infolabel=ListItem.Genre&amp;separator=' / '
```


## Get Container Labels (Container)

```
plugin://script.skinvariables/?info=get_container_labels&amp;containers=CONTAINERID&amp;infolabel=INFOLABEL
```

Gets all unique values for the specified container IDs as a List of ListItems. Multiple container IDs can be specified by separating with a `+`



💡 Example: List all studios for all items in containers 5001 and 5002

```
plugin://script.skinvariables/?info=get_container_labels&amp;containers=5001+5002&amp;infolabel=ListItem.Studio
```

📚 Optionally the container can also be filtered using [filter_value and exclude_value params](https://github.com/jurialmunkey/script.skinvariables/wiki/Filtering-Plugin-and-Library-Directories#exclusion-and-filter-parameters). Useful if you want to provide an edit control to narrow down results.


## Set Player Subtitle/Audio Stream (Script)

```
Runscript(set_player_subtitle=X)
Runscript(set_player_audiostream=X)
```

Sets the audio or subtitle stream for the currently playing video to `X` where X is the number of the stream.

## Get Player Subtitle/Audio Streams (Container)

```
plugin://script.skinvariables/?info=get_player_streams&amp;stream_type=subtitle
plugin://script.skinvariables/?info=get_player_streams&amp;stream_type=audio
```

Gets a list of subtitles or audio streams for the currently playing video.

## Set Edit Control (Script)

```
RunScript(script.skinvariables,set_editcontrol=EDITID,text=TEXT,setfocus=RETURNID,setfocus_wait=00:00)
```

Inputs the TEXT into the edit control at EDITID and then returns focus to RETURNID after the specified wait. The setfocus params are optional and can be removed if you want focus to stay on the edit control.

## Set Tag to DBID (Script)

```
RunScript(script.skinvariables,set_dbid_tag=TAGNAME,dbtype=DBTYPE,dbid=DBID)
```

Create a tag called TAGNAME for the library item of the specified DBID and DBTYPE. Only works for `dbtype=movie` and `dbtype=tvshow`


## Get Number Sum (Container)

```
plugin://script.skinvariables/?info=get_number_sum&amp;expression=5+12+7
```

Adds the specified numbers together and outputs to ListItem.Label  

💡 Example: Sum of `Container(5001).NumItems` and `Container(5002).NumItems`
```
plugin://script.skinvariables/?info=get_number_sum&amp;expression=0$INFO[Container(5001).NumItems,+,]$INFO[Container(5002).NumItems,+,]
```

📚 To subtract numbers use `+-` to add a negative number.  
💡 Example: Subtract `Container(5002).NumItems` from `Container(5001).NumItems`
```
plugin://script.skinvariables/?info=get_number_sum&amp;expression=0$INFO[Container(5001).NumItems,+,]$INFO[Container(5002).NumItems,+-,]
```
