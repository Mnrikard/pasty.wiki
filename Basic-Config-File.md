Here's a sensible basic configuration file.  This file should be stored in your home directory as pasty.json.

```JSON
{
	"tabString": "\t",
	"pluginsDirectory": "c:\\users\\putyournamehere\\pastyPlugins -or- ~/pastyPlugins -or- ~/I/Like/To/Be/Different",
	"savedCommands": [
		{ "name": "numlist", "description": "List of numbers with parenthesis around it",
			"commands": [
				{ "name": "grep", "args": [ "\\-?\\d+(\\.\\d+)?", ",", "-L" ], "description": "greps all matches and separates with comma" },
				{ "name": "rep", "args": [ "(.|\n)+", "($&)" ], "description": "put parenthesis around everything" },
				{ "name": "rep", "args": [ "(.{80,90},)", "$1\n" ], "description": "keep the line length sensible" }
			]
		},
		{ "name": "smash", "description": "smashes empty lines",
			"commands": [ { "name": "rep", "args": [ "\n\\s*", "\n" ] } ]
		},
		{ "name": "hulkSmash", "description": "smash it down to one line",
			"commands": [
				{ "name": "smash", "args": [] },
				{ "name": "rep", "args": [ "\\s*\n\\s*", "" ] }
			]
		},
		{ "name": "sqlSafe", "description": "replaces apostrophes with two apostrophes",
			"commands": [ { "name": "rep", "args": [ "'", "''" ] } ]
		},
		{ "name": "sqlUnsafe", "description": "replaces two apostrophes with one apostrophe",
			"commands": [ { "name": "rep", "args": [ "''", "'" ] } ]
		},
		{ "name": "strList", "description": "Same as \"list\" but adds apostrophes around the list items",
			"commands": [
				{ "name": "smash", "args": [] },
				{ "name": "rep", "args": [ "'", "''" ], "description": "convert singe apos to escaped" },
				{ "name": "rep", "args": [ "\n", "','" ], "description": "each line is a string" },
				{ "name": "rep", "args": [ "[\\d\\D]+", "('$&')" ], "description": "put parens around everything" },
				{ "name": "rep", "args": [ ".{80,140},", "$&\n" ], "description": "keep the line length sensible" }
			]
		},
		{ "name": "trimEnds", "description": "Removes whitespace at the end of the line",
			"commands": [ { "name": "rep", "args": [ "[ \t]+$", "", "-mig" ] } ]
		},
		{ "name": "trimLines", "description": "Removes whitespace at both ends of the line",
			"commands": [ { "name": "rep", "args": [ "^[ \t]*(.+?)[ \t]*$", "$1", "-mig" ] } ]
		},
		{ "name": "GuidList", "description": "Gets a list of Guid's separated by commas, enclosed in apostrophes",
			"commands": [
				{ "name": "grep", "args": [ "[\\da-f]{8}-[\\da-f]{4}-[\\da-f]{4}-[\\da-f]{4}-[\\da-f]{12}", "','", "-L" ] },
				{ "name": "dedup", "args": [ "','" ] },
				{ "name": "rep", "args": [ "^((.|\n)+)$", "('$1')" ] },
				{ "name": "rep", "args": [ "[\\da-f\\-',]{194},", "$&\n" ] }
			]
		},
		{ "name": "sprocMe", "description": "turn query into stored procedure",
			"commands": [
				{ "name": "rep", "args": [ "((.|\n)+)", "USE [{{Database}}]\nGO\n\nIF  EXISTS (SELECT * FROM sys.objects WHERE object_id = OBJECT_ID(N'[dbo].[{{Stored Procedure Name}}]') AND type in (N'P', N'PC'))\nDROP PROCEDURE [dbo].[{{Stored Procedure Name}}]\nGO\n\nUSE [{{Database}}]\nGO\n\nSET QUOTED_IDENTIFIER ON\nGO\n\nCREATE PROCEDURE [dbo].[{{Stored Procedure Name}}]\n@VARS\nAS\nBEGIN\n\n$1\n\nEND\nGO\n" ] }
			],
			"parameters": [
				{ "name": "Database", "defaultValue": null },
				{ "name": "Stored Procedure Name", "defaultValue": null }
			]
		},
		{ "name": "xslt", "description": "boilerplate xslt 1.0",
			"commands": [
				{ "name": "settext", "args": [ "<?xml version=\"1.0\" encoding=\"utf-8\"?>\n<xsl:stylesheet version=\"1.0\" xmlns:xsl=\"http://www.w3.org/1999/XSL/Transform\">\n\t<xsl:output indent=\"yes\" method=\"xml\" version=\"1.0\" encoding=\"UTF-8\"/>\n\t<xsl:template match=\"@* | node()\">\n\t\t<xsl:copy>\n\t\t\t<xsl:apply-templates select=\"@* | node()\"/>\n\t\t</xsl:copy>\n\t</xsl:template>\n</xsl:stylesheet>\n" ] }
			]
		},
		{ "name": "deadcode", "description": "The dead code GUID",
			"commands": [ { "name": "settext", "args": [ "00000000-DEAD-C0DE-0000-000000000000" ] } ]
		},
		{ "name": "sqlStringParse", "description": "Provides a way to parse an SQL string looking for certain words",
			"commands": [
				{ "name": "settext", "args": [ "case when {{Data Column}} like '%{{Left Boundary}}%' then substring({{Data Column}}, patindex('%{{Left Boundary}}%', {{Data Column}})+len('{{Left Boundary}}'), CharIndex('{{Right Boundary}}',{{Data Column}},patindex('%{{Left Boundary}}%', {{Data Column}})+len('{{Left Boundary}}'))-(patindex('%{{Left Boundary}}%', {{Data Column}})+len('{{Left Boundary}}'))) else '' end" ] }
			],
			"parameters": [
				{ "name": "Data Column", "defaultValue": null },
				{ "name": "Left Boundary", "defaultValue": null },
				{ "name": "Right Boundary", "defaultValue": null }
			]
		},
		{ "name": "byteToGig", "description": "bytes to GigaBytes",
			"commands": [
				{ "name": "rep", "args": [ "\\D*(\\d+)\\D*", "$1/1073741824.0" ] },
				{ "name": "math", "args": [ "answer" ] }
			]
		},
		{ "name": "byteToMeg", "description": "bytes to MegaBytes",
			"commands": [
				{ "name": "rep", "args": [ "\\D*(\\d+)\\D*", "$1/1048576.0" ] },
				{ "name": "math", "args": [ "answer" ] }
			]
		},
		{ "name": "megToByte", "description": "MegaBytes to bytes",
			"commands": [
				{ "name": "rep", "args": [ "\\D*(\\d+)\\D*", "$1 * 1048576" ] },
				{ "name": "math", "args": [ "answer" ] }
			]
		},
		{ "name": "byteToKilo", "description": "bytes to KiloBytes",
			"commands": [
				{ "name": "rep", "args": [ "\\D*(\\d+)\\D*", "$1/1024.0" ] },
				{ "name": "math", "args": [ "answer" ] }
			]
		},
		{ "name": "plugin", "description": "Generate a pasty plugin",
			"commands": [
				{ "name": "settext", "args": [ "{\"name\":\"xxx\",\"description\":\"xxx\",\"commands\":[\n{\"name\":\"command\",\"args\":[\"string\",\"args\"]}\n],\"parameters\":[\n{\"name\":\"parm1name\",\"defaultValue\":null}]}" ] }
			]
		},
		{ "name": "toCdata", "description": "Converts encoded XML to a CDATA section",
			"commands": [
				{ "name": "xmldecode", "args": [ "" ] },
				{ "name": "rep", "args": [ "((.|\n)+)", "<![CDATA[$0]]>" ] }
			]
		},
		{ "name":"noop", "description":"removes any special formatting",
			"commands":[ { "name":"rep", "args": [ "525dbd75-e8ed-4167-a1c4-6a8c64b39504", "525dbd75-e8ed-4167-a1c4-6a8c64b39504" ] } ]
		},
		{ "name":"html", "description":"boilerplate HTML",
			"commands":[
				{"name":"settext","args":["<html>\n\t<head>\n\t\t<title>{{title}}</title>\n\t</head>\n\t<body>\n\n\n\t</body>\n</html>"]}
			],
			"parameters":[
				{"name":"title", "defaultValue":"P L A C E  T I T L E  T E X T  H E R E"}
			]
		}
	]
}

```