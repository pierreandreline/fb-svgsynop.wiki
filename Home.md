Welcome to the fb-svgsynop wiki!

##Introduction##
An animation on a shape is configured with his `title` and `desc` nodes. Those nodes can be added manually in the SVG file but also directly with a SVG editor such as [Inkscape](https://inkscape.org/).
Example for an ellipse : 

```xml
<ellipse id="path20945" cx="221.88222" cy="840.00653" rx="42.782909" ry="45.381062">
	<title id="title21025">fb-animation</title>
	<desc id="desc21027">
		{
		'type': 'fillcolor',
		'params': {
			'variable': 'VARTEST2',
			'color0': 'grey',
			'color1': 'green'
			}
		}
	</desc>
</ellipse>
```
The id of the nodes is not important (not used for animations).

The `title` node value keyword is : `fb-animation`.
The `desc` node value is a JSON object with animation parameters :
   - `type` : [string] animation type (cf. animation types in the next paragraphs)
   - `params` : [JSON object] parameters. The properties of the `params` object depends on animation type

##Animation _fillcolor_##

This animation change the fill color of the shape.

The `desc` node value is :
   - `type` : `fillcolor`
   - `params` :
      - `variable` : [string] name of the Flashbox variable
      - `color0` : [string] fill color name (or #rrggbb value) when the variable value is 0
      - `color1` : [string] fill color name (or #rrggbb value) when the variable value is 1
      - `colorN` : [optional] [string] fill color name (or #rrggbb value) for other variable values

The color constant names are :
   - `red`: `#FF0000`;
   - `green`: `#00FF00`;
   - `blue`: `#0000FF`;
   - `yellow`: `#FFFF00`;
   - `orange`: `#FF8000`;
   - `black`: `#000000`;
   - `white`: `#FFFFFF`;
   - `grey`: `#808080`;
   - `lightgrey`: `#C0C0C0`;
   - `darkgrey`: `#404040`;

##Animation _textvalue_##
This animation replace special characters in a text object by the variables properties. The special characters are :
   - `%v` : will be replaced by the variable value
   - `%n` : will be replaced by the variable name
   - `%d` : will be replaced by the variable description
   - `%u` : will be replaced by the variable unit
   - `%r` : will be replaced by the variable reference
   - `%r1` : will be replaced by the variable ressource1
   - `%r2` : will be replaced by the variable ressource2
   - `%r3` : will be replaced by the variable ressource3
   - `%r4` : will be replaced by the variable ressource4

Example of a text object :
   - `temperature = %v %u` will become `temperature = 21.4 °C`

The `desc` node value is :
   - `type` : `textvalue`
   - `params` :
      - `variable` : [string] name of the Flashbox variable
      - `digits` : [number] number of fixed digits for the value (used if if property `values` not defined)
      - `values` : [optional] [Array] text for each value of the variable. Ex : `[{'value':0, 'text':'CLOSE'},  {'value':1, 'text':'OPEN'}]`

##Animation _visibility_##

This animation change the visibility of the shape.

The `desc` node value is :
   - `type` : `visibility`
   - `params` :
      - `variable` : [string] name of the Flashbox variable
      - `visibleValue` : [number] variable value to make the shape visible (otherwise it's hidden)
