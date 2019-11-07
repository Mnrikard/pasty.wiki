## Cap

Capitalizes text, or lower-cases it, your choice.

Syntax: `pasty <cap|lower|upper>`

Cap will accept the -r switch to reverse your selection (`upper -r` will lower case your selection) , but honestly use the named one instead.

Example: 
```
echo abCd | pasty upper
>> ABCD
echo abCd | pasty cap
>> ABCD
echo abCd | pasty lower
>> abcd
```

## ColumnAlign

I don't know about you, but I work with tabular data a lot, and sometimes it's delimited with a pipe or a tab and I just want to see this column in an actual textual column:  

So `pasty columnAlign`

Syntax: `pasty columnAlign ["numberOfSpacesBetweenColumns"] ["delimiter"="\t"]`

It will by default use 2 spaces between columns, and delimit with a tab character, but you can pass those in.

Example: 
```
cat pipeDelimited.file | pasty align 2 "|"
>> name   column2          age
>> James  some other data  1234
```

## Dedup

Deduplicates a list.  This will by default split by new-line and remove any duplicates, but you can pass in
a separator if you wish.

Syntax: `pasty dedup ["separator"]`

Example:
```
echo '1,1,2,2,3,3' | pasty dedup ','
>> 1,2,3
```

## Count

Returns a count of either the number of lines or the number of bytes (not characters).

Syntax: `pasty count <lines>`

Example:
```
echo "abcd" | pasty count
>> 4 characters
echo "abcd\ndefg" | pasty count lines
>> 2 lines
```

## Encode

Encodes or decodes your text as base64, xml, or url

Syntax: `pasty <url|xml|base64<encode|decode>> [-r]`

The -r switch will reverse whatever selection you have made

Example: 
```
echo "this&that" | pasty urlencode
>> this%26that
echo "this&that" | pasty xmlencode
>> this&amp;that
echo "this&that" | pasty base64
>> dGhpcyZ0aGF0Cg==
echo "dGhpcyZ0aGF0Cg==" | pasty base64decode
>> this&that
```


## Grep

Grep will list all matches of the regular expression.  By default, it will separate matches with a newline, but if you wish to pass in a separator, do that instead.

Syntax: `pasty grep "pattern" [separator]`           
                                       
Example: 
```
echo "sw34t" | pasty grep "\d"
>> sw34t
echo "this and that" | pasty grep "t\w+" ","
>> this,that
```

You can also use the -mig flags to control the pattern, by default it will be insensitive and global.  You can also use the flag -L to make this not capture the entire line, so
```
echo "sw34t" | pasty grep "\d" -L
>> 3
>> 4
```

## Insert

Converts a newline separated list of cells into a SQL insert statement.  By default the columns will be separated with a tab, but you can pass in a separator instead.

Syntax: `pasty insert <tableName> [delimiter = \t]`

Example:
```
echo "Name, Age, Occupation\nMatthew, 120, Devloper\nSam, 12, Seamstress" | pasty insert myTablename ","
>> insert into [myTablename] (Name,  Age,  Occupation)
>> values
>>  ('Matthew',  120, ' Devloper')
>> ,('Sam',  12, ' Seamstress')
```

## Math

Performs simple match equations.  Do NOT use this for anything that matters, it is more of an experiment in how mathematical expressions are 
read and performed than anything else.  However, I have found it useful for things like determining how many Megabytes this byte number equates
to.

Syntax: `pasty math [answer]`

Example:
```
echo "1+2*12" | pasty math
>> 1+2*12=25
echo "1+2*12" | pasty math answer
>> 25
```

## NewId

Generates a new UUID.

Syntax: `pasty newid [v1|v4]`

Example:
```
echo abcd | pasty newid v4
>> f00a5cee-3cef-4707-af2f-1fdd08d0cc4b
```

## Rep

Syntax: `pasty rep "pattern" "replacement"`

Example: 
```
echo "sw33t" | pasty rep "\d" "e"
>> sweet
```

Rep is basically JavaScript's string.replace method inside of your console.  You can use the -mig switches to control the pattern match.

All parameters are needed to run this editor.

## SetText

Sets some text onto your clipboard (or if run via shell pipe, parrots what it received)

This command is useful in your pasty.json file for custom commands, so you can store boilerplate templates

Syntax: `pasty settext ["string to set"]`

For a useful example, see the page [Basic-Config-File](Basic-Config-File)

## Sort

Sorts a list.  This will sort by either number, date or string, and if you pass more than one data type, it will sort those by string.  Accepts the -r flag to reverse sort.

Syntax: `pasty sort ["separator"]`

Example: 
```
echo "1,3,2,4,6,5" | pasty sort ","
>> 1,2,3,4,5,6
```

## ToBase

Converts a number to/from decimal from/to a base.  For instance, it will convert from a base 10 number to an octal, or vice-versa.
Accepts the -r flag to reverse the conversion

Syntax: `pasty tobase [integer base]`

Example: 
```
echo "16" | pasty tobase 16
>> F
```

## XML

Pretty prints stuff that kind of looks like XML.  It tries it's best, as I'm sure you did when you wrote the pseudo-XML.  But hey, it will tab your XML even if it's not valid XML

So, go and copy
```
"<root>
<child1>
<child2>
</child1>
</root/>
extra text at the end"
```

and 'pasty xml' will turn it into the beautiful text:
```
<root>
	<child1>
		<child2>
		</child1>
	</root/>
	


	extra text at the end
```

