## `json_load_classful`

Load the given JSON file, restoring types of constructor-built structs using the given field indicating class type.

### Syntax

```
json_load_classful(filename, [classField])
```

| Argument | Type | Description |
| :-- | :-- | :-- |
| `filename` | `String` | The JSON file to load from. |
| `classField` | `String` | *Optional: The key to indicate the class type with. Default: The value set for `CLASSFUL_JSON_DEFAULT_CLASSFIELD`* |

### Return Value

Any JSON-supported type or constructor-built struct.

### Example

This loads the information stored in the file `save.json`.

```gml
global.savedata = json_load_classful(working_directory + "save.json");
```

## `json_parse_classful`

Decode the given JSON string, restoring types of constructor-built structs using the given field indicating class type.

### Syntax

```
json_parse_classful(str, [classField])
```

| Argument | Type | Description |
| :-- | :-- | :-- |
| `str` | `String` | The JSON string to decode. |
| `classField` | `String` | *Optional: The key to indicate the class type with. Default: The value set for `CLASSFUL_JSON_DEFAULT_CLASSFIELD`* |

### Return Value

Any JSON-supported type or constructor-built struct.

### Example

This parses the Classful JSON string in `jsonStr` back into a live `Vector2` struct.

```gml
var jsonStr = @'{ "x": 3, "y": 4.0, "_class_": "Vector2" }';
var parsedVector2 = json_parse_classful(jsonStr);
```

## `json_save_classful`

Save the given value as a JSON file, marking constructor-built structs using the given field to indicate its class type.

### Syntax

```
json_save_classful(filename, value, [prettify], [classField])
```

| Argument | Type | Description |
| :-- | :-- | :-- |
| `filename` | `String` | The JSON file to save into. |
| `value` | Any | The value to encode into JSON. |
| `prettify` | `Bool` | *Optional: Whether the resulting JSON file should be prettified. Default: false* |
| `classField` | `String` | *Optional: The key to indicate the class type with. Default: The value set for `CLASSFUL_JSON_DEFAULT_CLASSFIELD`* |

### Return Value

N/A

### Example

This saves a `Vector2` struct into the JSON file `save.json`.

```gml
var saveVector2 = new Vector2(3, 4);
json_save_classful(working_directory + "save.json", saveVector2);
```

## `json_stringify_classful`

Encode the given value as JSON, marking constructor-built structs using the given field to indicate its class type.

### Syntax

```
json_stringify_classful(value, [prettify], [classField])
```

| Argument | Type | Description |
| :-- | :-- | :-- |
| `value` | Any | The value to encode into JSON. |
| `prettify` | `Bool` | *Optional: Whether the resulting JSON string should be prettified. Default: false* |
| `classField` | `String` | *Optional: The key to indicate the class type with. Default: The value set for `CLASSFUL_JSON_DEFAULT_CLASSFIELD`* |

### Return Value

N/A

### Example

This encodes a `Vector2` struct into its Classful JSON equivalent.

```gml
var myVector2 = new Vector2(3, 4);
var myVector2Json = json_stringify_classful(saveVector2);
```