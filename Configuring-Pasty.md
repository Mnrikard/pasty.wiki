Pasty uses your pasty.json file to get its settings.

## Tab string

Tabs should always be a single character (ASCII 9).  However, if you are a practitioner of evil and want it to be a certain number of spaces, you can set that value here

```
	"tabString":"      ",
```

## Plugins

Want to write your own editor for pasty? Just enter your location for plugins here

```
	"pluginsDirectory":"~/pastyPlugins",
```

and you can write as many editors as you want.  Here's a small example of an editor to pretty-print some JSON for you.

```JavaScript
exports.calledName = "";
exports.names=["jsonformat"];

exports.parms=[];

exports.helpText = "jsonformat - formats json as a pretty string\r\n"+
	"(Must be valid JSON)\r\n"+
	"Syntax: pasty jsonformat\r\n";
exports.oneLiner = "formats json as a pretty string";

exports.edit=function(input, switches){
	var obj = JSON.parse(input);
	return JSON.stringify(obj, null, '\t');
};
```

and one to return a list of values found at the XPath

```JavaScript
exports.calledName = "";
exports.names=["xpath"];

exports.parms=[
	{"name":"xpath","value":null,"defaultValue":null},
	{"name":"separator","value":null,"defaultValue":"\n"}
];

exports.helpText = "xpath - returns the values from an xpath expression\r\n"+
	"Syntax: pasty xpath <xpath>\r\n";
exports.oneLiner = "returns the values from an xpath expression";

exports.edit=function(input, switches){
	var DOMParser = require("./node_modules/xmldom").DOMParser;
	var query = require('./node_modules/xpath');

	var doc = (new DOMParser()).parseFromString(input,"text/xml");
	var xpath = exports.parms[0].value;
	var sep = exports.parms[1].value;

	var output = query.select(xpath, doc);

	if(switches.indexOf('L') === -1){
		for(var i=0;i<output.length;i++){
			if(output[i].value){
				output[i] = output[i].value;
			} else {
				output[i] = output[i].firstChild.data;
			}
		}
	}

	return output.join(sep);
};
```

## User-Defined Functions

And of course you can still write user-defined functions inside of your pasty.json file.  You can even include the new plugin functions that you just wrote in there as well.

User defined functions belong in the top level variable: `savedCommands`

Here's the example:
```JSON
{
	"tabString": "\t",
	"pluginsDirectory": "~/pastyPlugins",
	"savedCommands": [
		{
			"name": "hamburger",
			"description": "hungry?",
			"commands": [
				{
					"name": "settext",
					"args": [
						"🍔"
					]
				}
			]
		}
	]
}
```

And then you could run "pasty hamburger" and come back with a tasty meal.

