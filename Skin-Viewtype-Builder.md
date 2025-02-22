## Skin Viewtype Builder

script.skinvariables also provides the ability to build viewtype rule expressions. These will allow you to lock viewtypes to specific rules in the library and in plugins.


## Definitions

Create a file **skinviewtypes.json** in folder **skin.name/shortcuts**

```json
{
    "prefix": "Exp_View",
    "viewtypes": {
        "50":  "List",
        "51":  "Banner",
        "52":  "Poster"
    },
    "rules": {
        "movies": {
            "rule": "Container.Content(movies)",
            "viewtypes": ["52"],
            "library": "52",
            "plugins": "50"
        },
        "tvshows": {
            "rule": "Container.Content(tvshows)",
            "viewtypes": ["51", "52"],
            "library": "51",
            "plugins": "50"
        },
        "other": {
            "rule": "!Container.Content(movies) + !Container.Content(tvshows)",
            "viewtypes": ["50"],
            "library": "50"
        }
    }
}
```

## Generating Expressions

```
<onload>RunScript(script.skinvariables,action=buildviews)</onload>
```

Generates a file in **skin.name/xml** or equivalent 1080i etc. folder.
```
script-skinviewtypes-includes.xml
```

Include the file in **Includes.xml**
```xml
<include file="script-skinviewtypes-includes.xml" />
```

The file will generate expressions for each defined viewtype ID in **"viewtypes": {}** with the name **{prefix}_{viewtype_id}**
```xml
<expression name="Exp_View_51">[Container.Content(tvshows)]</expression>
<expression name="Exp_View_52">[Container.Content(movies)]</expression>
```

Replace the **visible** conditions for each viewtype in your skin with the corresponding expression. The expression from skinviewtypes will now control the visibility of each of your viewtypes.
```xml
<!-- List View 51 -->
<control type="list" id="51">
    [...]
    <visible>$EXP[Exp_View_51]</visible>
</control>

<!-- List View 52-->
<control type="list" id="52">
    [...]
    <visible>$EXP[Exp_View_52]</visible>
</control>

[etc]
```

### Rules 

The **rules** section of the json file defines the rules for which content type conditions allow which viewtypes and which viewtype ID should be used by default. There are separate definitions for default viewtype IDs for plugins and library.
| Key | Meaning |
| :--- | :--- |
| "rule" | The visibility condition to be used |
| "viewtypes" | Which view IDs the user can select from for this rule |
| "library" | Which view ID is set as default for this rule |
| "plugins" | Optional. Sets a different default view for this rule if a plugin |

When the script runs it will generate the expressions based upon the rules.

## Changing Views

Allow the user to select a new viewtype ID by specifying a **contentid**
```xml
<!-- Example: Set a view for the "movies" rule set -->
<onclick>Runscript(script.skinvariables,action=buildviews,contentid=movies)</onclick>
```

Use a variable matching your rulesets to control which contentID is being set if the contentIDs don't directly map to **Container.Content** types.  
For instance, our example has contentIDs for "movies", "tvshows", and "other". The first two contentIDs match **Container.Content** types but the "other" condition will need special handling via a variable like so:
```xml
<variable name="Viewtype_ContentID">
    <value condition="!Container.Content(movies) + !Container.Content(tvshows)">other</value>
    <value>$INFO[Container.Content]</value>
</variable>

<onclick>Runscript(script.skinvariables,action=buildviews,contentid=$VAR[Viewtype_ContentID])</onclick>
```

### Per Plugin Views

Use the **pluginname** parameter if you wish to allow users to specify different viewtypes per plugin.

```xml

<!-- Set view for specific plugin and contentid -->
<onclick>Runscript(script.skinvariables,action=buildviews,contentid=movies,pluginname=plugin.video.themoviedb.helper)</onclick>

<!-- Set view for current plugin -->
<onclick>Runscript(script.skinvariables,action=buildviews,contentid=$VAR[Viewtype_ContentID],pluginname=$INFO[Container.PluginName])</onclick>

<!-- Set view for all other plugins not set individually -->
<onclick>Runscript(script.skinvariables,action=buildviews,contentid=$VAR[Viewtype_ContentID],pluginname=plugin)</onclick>

<!-- Set view for library (all below variants accepted) -->
<onclick>Runscript(script.skinvariables,action=buildviews,contentid=$VAR[Viewtype_ContentID],pluginname=library)</onclick>
<onclick>Runscript(script.skinvariables,action=buildviews,contentid=$VAR[Viewtype_ContentID],pluginname=)</onclick>
<onclick>Runscript(script.skinvariables,action=buildviews,contentid=$VAR[Viewtype_ContentID])</onclick>
```

## Configuration Dialog

You can present the user with a configuration dialog to configure all available contentids
```xml
<onclick>runscript(script.skinvariables,action=buildviews,configure)</onclick>
```

Specify **contentid** and/or **pluginname** params to configure only a specific subset of views.
```xml
<onclick>runscript(script.skinvariables,action=buildviews,contentid=movies,configure)</onclick>
<onclick>runscript(script.skinvariables,action=buildviews,pluginname=plugin,configure)</onclick>
<onclick>runscript(script.skinvariables,action=buildviews,pluginname=library,configure)</onclick>
<onclick>runscript(script.skinvariables,action=buildviews,pluginname=plugin.video.themoviedb.helper,configure)</onclick>
[etc]
```





