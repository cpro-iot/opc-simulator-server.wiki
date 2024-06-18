# JSON Schema Documentation

This documentation provides a detailed description of the JSON schema, including the structure, properties, and constraints.

## Root Object
The root object is a JSON object where each property name can be any string, and each property value must be an object conforming to a specific structure.

### Properties
| Property | Type   | Description                                      |
|----------|--------|--------------------------------------------------|
| ^.+$     | object | An object with the structure defined below.      |

## Nested Object (Pattern Property)
Each property in the root object must be an object with the following properties:

### Properties
| Property   | Type   | Description                                      |
|------------|--------|--------------------------------------------------|
| name       | string | A name for the object.                           |
| items      | array  | An array of item objects (described below).      |

### Example
```json
{
  "exampleObject": {
    "name": "Example",
    "items": [
      {
        "name": "Item1",
        "id": "ns=1;b=0123ABCDEF",
        "items": [
          {
            "id": "ns=2;b=0123",
            "name": "SubItem1",
            "value": 42,
            "valueMethods": ["get"],
            "simulation": {
              "type": "randomize",
              "interval": 10,
              "randomize": {
                "min": 0,
                "max": 100
              }
            }
          }
        ]
      }
    ]
  }
}
```

## Item Object
Each item in the `items` array must be an object with the following properties:

### Properties
| Property   | Type   | Description                                      |
|------------|--------|--------------------------------------------------|
| name       | string | The name of the item.                            |
| id         | string | The ID of the item, matching the pattern `^ns=\d+;b=[0-9A-F]+$`. |
| items      | array  | An array of sub-item objects (described below).  |

## Sub-Item Object
Each sub-item in the `items` array of an item must be an object with the following properties:

### Properties
| Property      | Type                    | Description                                          |
|---------------|-------------------------|------------------------------------------------------|
| id            | string                  | The ID of the sub-item, matching the pattern `^ns=\d+;b=[0-9A-F]`. |
| name          | string                  | The name of the sub-item.                            |
| value         | boolean or number       | The value of the sub-item.                           |
| simulation    | object                  | A simulation object (described below).               |
| valueMethods  | array of strings        | An array of methods (`get`, `set`).                  |

## Simulation Object
The `simulation` property must be an object with the following properties:

### Properties
| Property     | Type    | Description                                        |
|--------------|---------|----------------------------------------------------|
| type         | string  | The type of simulation (`randomize`, `sinus`).     |
| interval     | number  | The interval for the simulation.                   |
| randomize    | object  | A randomize object (required if type is `randomize`). |
| sinus        | object  | A sinus object (required if type is `sinus`).      |

## Randomize Object
The `randomize` property must be an object with the following properties:

### Properties
| Property | Type   | Description                  |
|----------|--------|------------------------------|
| min      | number | The minimum value for randomization. |
| max      | number | The maximum value for randomization. |

## Sinus Object
The `sinus` property must be an object with the following properties:

### Properties
| Property  | Type   | Description                |
|-----------|--------|----------------------------|
| amplitude | number | The amplitude of the sinus function. |
| offset    | number | The offset of the sinus function.    |

### Value Methods
The `valueMethods` property must be an array of strings with the following possible values:

| Value |
|-------|
| get   |
| set   |
