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
The `title` node value keyword is : `fb-animation`.
The `desc' node value is a JSON object with animation parameters :
   - `type` : (string) animation type (cf. animation types in the next paragraphs)
   - `params` : (JSON object) parameters. The properties of the `params` object depends on animation type

##Animation _fillcolor_##

   - `type` : `fillcolor`
   - `params` :
      - `variable` : (string) name of the Flashbox variable
      - `color0` : (string) color name (or #rrggbb value) to fill the shape when the variable value is 0
      - `color1` : (string) color name (or #rrggbb value) to fill the shape when the variable value is 1
      - `colorN` : (optional) (string) color name (or #rrggbb value) to fill the shape when the variable value is different from 0 and 1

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

