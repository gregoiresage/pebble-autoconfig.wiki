Permits to choose a color from the Pebble's palette

## Overview
| **Property** | **Required** | **Type** | **Description** |
|:-------------|:-------------|:---------|:----------------|
| **name**     | yes          | string   | Must be same name as an appKey |
| **title**    | yes          | string   | Title displayed in configuration page |
| **description** | no           | string   | Description displayed in configuration page |
| **type**     | yes          | string   | Set to color  |
| **default**  | yes          | integer  | Default color in hexadecimal format  |

## Example
```
{
	"name": "mycolor",
	"title": "Color",
	"description": "The background color",
	"type": "color",
	"default": "0x00FF00"
},
```

