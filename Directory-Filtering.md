## Content Path Filter

:bookmark: **v1.1.20+**  
SkinVariables provides a way to apply advanced filtering to plugin and library directories

**Syntax**

```
plugin://script.skinvariables/?info=get_filter_dir&amp;library=video
&amp;filter_key=KEY&amp;filter_value=VALUE&amp;filter_operator=OPERATOR
&amp;exclude_key=KEY&amp;exclude_value=VALUE&amp;exclude_operator=OPERATOR
&amp;&amp;PROTOCOL://DIRECTORY/URL
```

❗ The `plugin://URI` examples in this wiki are split onto multiple lines for readability. When used in skin content tags, the URI should be written on a single line.

## Path to Filter

Supply the path to be filtered at the end of the URL with a double-ampersand `&amp;&amp;`.

💡  Get all items in `videodb://movies/titles` that have `Action` in `ListItem.Genre`  
```
plugin://script.skinvariables/?info=get_filter_dir&amp;library=video
&amp;filter_key=genre&amp;filter_value=Action
&amp;&amp;videodb://movies/titles/
```

**Combining Paths**

Additional paths can be supplied with additional double-ampersands. The extra paths will be combined into one list. Use the optional `&amp;no_label_dupes=True` param to avoid having multiple items with the same label being added.

💡  Get all Action movies from library plus first page from TMDbHelper popular movies

```
plugin://script.skinvariables/?info=get_filter_dir&amp;library=video&amp;no_label_dupes=True
&amp;filter_key=genre&amp;filter_value=Action
&amp;&amp;videodb://movies/titles/
&amp;&amp;plugin://plugin.video.themoviedb.helper/?info=popular&amp;tmdb_type=movie
```


**Library Param**

Use the `&amp;library=video` param to specify whether content target is `video` or `music` so that the correct infolabels and properties are retrieved.


**DBType Param**

Some library dbtypes (e.g. "season" and "set") are returned as "unknown" by JSONRPC's Files.GetDirectory method. The unknown dbtype is converted by default to "video". 

The incorrect dbtype might affect the viewtypes available and how content behaves, so, to counteract this issue, the `&amp;dbtype=season` param can be used to specify a different fallback dbtype for unknown types.

## Exclusion and Filter Parameters

| Param | Description |
| :--- | :--- |
| `filter_key=KEY&amp;filter_value=VALUE` | Only include items where the specified key matches the specified value. |
| `exclude_key=KEY&amp;exclude_value=VALUE` | Exclude all items that have the specified key that matches the specified value. |

**Filter Examples**

| Examples | Description |
| :--- | :--- |
| `filter_key=genre&amp;filter_value=Action / Adventure` | Checking for multiple values is possible by using a `/`. For instance, this filter will include items that have Action or Adventure as a genre |
| `exclude_key=year&amp;exclude_value=2000&amp;exclude_operator=lt` | By default the standard comparison uses the IN operator to check if the specified VALUE is IN the KEY. The operator can be changed to any [standard python operator](https://docs.python.org/3/library/operator.html). For instance, this exclusion will exclude items where the year is LESS THAN (lt) 2000.  |

**Matching Empty Keys**
There are some scenarios where it is necessary treat empty/missing keys as matching the filter (rather than failing to match) 
e.g. playcount = 0 or empty. 

Specifying `filter_empty=true` will allow items with empty/missing keys to match.


**Additional Filters**

Additional filters can be supplied by naming the filter with a double underscore `__`
```
filter_key__one=genre&amp;filter_value__one=Action&amp;filter_key__two=studio&amp;filter_value__two=HBO
```

## Sorting Parameters

| Param | Description |
| :--- | :--- |
| `sort_by=year&amp;sort_how=desc` | Sort items according to the value of the specified key. By default will be sorted in ascending order. Specify the `sort_how=desc` param to reverse sort order. |


## Filter as a file
SkinVariables allows saving your filter params to a JSON formatted file which can be read later.
For example, save your params in `skin/extras/filters/myfilter.json` and retrieve using the content path:

```
plugin://script.skinvariables/?info=get_params_file&amp;&amp;special://skin/extras/filters/myfilter.json
```

Example: Combine movies and tvshows from library, filter by items with the genre Action and sort by title.

```
{
    "info": "get_filter_dir",
    "library": "video",
    "paths": [
        "library://video/movies/titles.xml/",
        "library://video/tvshows/titles.xml/"
    ],
    "sort_by": "title",
    "sort_how": "",
    "filter_key": "genre",
    "filter_value": "Action"
}
```


## Restrictions

Some details are not currently available for performance reasons. In particular, cast members are not retrieved.


## Path Statistics

:bookmark: **v2.1.21+**  

Additionally, it is possible to get statistics about the filtered path by applying statistics filters. These work the same as normal filters except that they have the prefix `stats_`

Example: Get the number of items in the list with genre Action
`&amp;stats_filter_key__action=genre&amp;stats_filter_value__action=Action`

The filter name after the `__` is affixed to the window property name so in the above example that would output to:
`Window.Property(Statistics.action)`

Further, several statistics from the same list can be chained together.

Example: Get the stats for tvshows with genre Action and the number of tvshows without Adventure genre and number of unwatched shows:

```
plugin://script.skinvariables/?info=get_filter_dir&amp;library=video
&amp;stats_filter_key__action=genre&amp;stats_filter_value__action=Action
&amp;stats_exclude_key__noadventure=genre&amp;stats_exclude_value__noadventure=Adventure
&amp;stats_filter_key__unwatched=watchedepisodes&amp;stats_filter_value__unwatched=0
&amp;&amp;videodb://tvshows/titles/
```

Outputs
```
Window.Property(Statistics.action) <!-- Number of tvshows in list with genre action -->
Window.Property(Statistics.noadventure) <!-- Number of tvshows in list without genre adventure -->
Window.Property(Statistics.unwatched) <!-- Number of unwatched tvshows -->
```

The `window_prop=` and `window_id=` params can be used to specify a different property prefix to replace "Statistics" and/or a specific window ID to output the properties to.


## Path Item InfoLabels and InfoProperties

:bookmark: **v2.1.34+**  

Additionally, it is possible to output specific infolabels of items to indexed window properties for the first 10 items in the list

Example: Get the title of each item in the list
```
&amp;infolabel=title
```

The indexed position and infolabel name will form the property name e.g.  
```
Window.Property(Statistics.0.title)  <!-- Title of first item -->
Window.Property(Statistics.1.title)  <!-- Title of second item -->
Window.Property(Statistics.2.title)  <!-- Title of third item -->
etc.
```

You can get multiple infolabels by chaining names together with a `+`  
```
&amp;infolabel=title+year
```
```
Window.Property(Statistics.0.title)  <!-- Title of first item -->
Window.Property(Statistics.0.year)  <!-- Year of first item -->
etc.
```

Use the `infoproperty` param for `ListItem.Property(name)` e.g.
```
&amp;infoproperty=totalepisodes
```

