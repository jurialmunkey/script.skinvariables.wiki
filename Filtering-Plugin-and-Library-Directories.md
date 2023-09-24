# Content Path Filter

:bookmark: **v1.1.20+**  
SkinVariables provides a way to apply advanced filtering to plugin and library directories

#### Syntax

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

#### Combining Paths

Additional paths can be supplied with additional double-ampersands. The extra paths will be combined into one list. Use the optional `&amp;no_label_dupes=True` param to avoid having multiple items with the same label being added.

💡  Get all Action movies from library plus first page from TMDbHelper popular movies

```
plugin://script.skinvariables/?info=get_filter_dir&amp;library=video&amp;no_label_dupes=True
&amp;filter_key=genre&amp;filter_value=Action
&amp;&amp;videodb://movies/titles/
&amp;&amp;plugin://plugin.video.themoviedb.helper/?info=popular&amp;tmdb_type=movie
```


#### Library Param

Use the `&amp;library=video` param to specify whether content target is `video` or `music` so that the correct infolabels and properties are retrieved.


#### DBType Param

Some library dbtypes (e.g. "season" and "set") are returned as "unknown" by JSONRPC's Files.GetDirectory method. The unknown dbtype is converted by default to "video". 

The incorrect dbtype might affect the viewtypes available and how content behaves, so, to counteract this issue, the `&amp;dbtype=season` param can be used to specify a different fallback dbtype for unknown types.

## Exclusion and Filter Parameters

| Param | Description |
| :--- | :--- |
| `filter_key=KEY&amp;filter_value=VALUE` | Only include items where the specified key matches the specified value. |
| `exclude_key=KEY&amp;exclude_value=VALUE` | Exclude all items that have the specified key that matches the specified value. |

#### Filter Examples

| Examples | Description |
| :--- | :--- |
| `filter_key=genre&amp;filter_value=Action / Adventure` | Checking for multiple values is possible by using a `/`. For instance, this filter will include items that have Action or Adventure as a genre |
| `exclude_key=year&amp;exclude_value=2000&amp;exclude_operator=lt` | By default the standard comparison uses the IN operator to check if the specified VALUE is IN the KEY. The operator can be changed to any [standard python operator](https://docs.python.org/3/library/operator.html). For instance, this exclusion will exclude items where the year is LESS THAN (lt) 2000.  |


#### Additional Filters

Additional filters can be supplied by naming the filter with a double underscore `__`
```
filter_key__one=genre&amp;filter_value__one=Action&amp;filter_key__two=studio&amp;filter_value__two=HBO
```


## Restrictions

Some details are not currently available for performance reasons. In particular, cast members are not retrieved.

