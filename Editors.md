## Rep

Syntax: `pasty rep "pattern" "replacement"`

Example: 
```
echo "sw33t" | pasty rep "\d" "e"
>> sweet
```

Rep is basically JavaScript's string.replace method inside of your console.  You can use the -mig switches to control the pattern match.

All parameters are needed to run this editor.

## Grep

Grep will list all matches of the regular expression.  By default, it will separate matches with a newline, but if you wish to pass in a separator, do that instead.

Syntax: `pasty grep "pattern" [separator]`           
                                       
Example: 
```
echo "sw34t" | pasty grep "\d"
>> 3                                   
>> 4
echo "this and that" | pasty grep "t\w+" ","
>> this,that
```

## Cap

Capitalizes text, or lower-cases it, your choice.

Syntax: `pasty <cap|lower|upper>`

Cap will accept the -r switch to reverse your selection.

Example: 
```
echo abcd | pasty cap
>> ABCD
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
