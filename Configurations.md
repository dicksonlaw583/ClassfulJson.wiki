## Configurations

These configurations can be changed in the script named `__CLASSFUL_JSON_CONFIGS__`.

### The Class Field

You can change the default **class field** by modifying the `CLASSFUL_JSON_DEFAULT_CLASSFIELD` macro.

Example:

```gml
#macro CLASSFUL_JSON_DEFAULT_CLASSFIELD "_"
```

### Seeding Statics

The static struct for a constructor only exists after it has been used with `new` at least once. This can be a problem when `json_load_classful` or `json_parse_classful` is used before the constructor is used with `new` for the first time, such as when loading a save file straight from the startup menu. You can force the static struct to exist ahead of time by using them with `new` here.

Example:

```gml
var CLASSFUL_JSON_STATIC_INITS = [
    new Vector2(0, 0),
];
```