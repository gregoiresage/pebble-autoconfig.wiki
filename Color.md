Integer is a whole number value. We support values according to [int32\_t](http://pubs.opengroup.org/onlinepubs/9699919799/basedefs/stdint.h.html#tag_13_47_03_02). Integer values will be represented by a text field and a slider in the HTML.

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
	"type": "integer",
	"default": "0x00FF00"
},
```

