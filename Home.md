Welcome to the fb-svgsynop wiki!

##Introduction##
An animation on a shape is configured with his `title` and `desc` nodes.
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
   - `type` : (string) animation type (cf. animation type in the next paragraphs)
   - `params` : (JSON object) parameters. The properties of the `params` object depends on animation type

