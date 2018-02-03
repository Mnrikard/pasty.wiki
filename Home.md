# Pasty

### The clipboard editor

## Installation

You can either download the repo to your local directory and run
`npm install -g`

or you can refer the [official npm package](https://www.npmjs.com/package/pasty-clipboard-editor) `npm install pasty-clipboard-editor -g`

The global flag is preferred because this is a console application that is most useful when available globally.

## Why pasty

Most developers have a need to transform their strings into and out of different formats.  There are many online encoders (base64/xml/url/etc.) and other such things that will take your text and transform it into something else.  This involves several steps: 1. copy the string, 2. open the browser, 3. paste your string into that browser (I hope they're not collecting my information), 4. hitting whatever series of buttons I need to hit to make the thing happen, 5. on and on and on.

Pasty is here to minimize those steps.  Since the aforementioned process involves copy/paste/copy/paste, we can just edit the text that's already on the clipboard.  Your steps become 1. copy the string, 2. run pasty commands, 3. paste back into your application with the updated values.

Pasty's strength is in it's user-defined-functions.  If you are constantly replacing s/foo/bar/g with some process that you routinely go through, create a function named something like `foothebar` and then you can run `pasty foothebar`.  Check out the example [pasty.json](https://github.com/Mnrikard/pasty/blob/master/pasty.json) file for ideas on what you can do with user defined functions.

## How to pasty

Install pasty globally.  If you are on Windows, you can just Win+R and type in that run box.  If you run Linux, you can `Alt+F2`. If you only have a terminal, you can use that.  Pasty utilizes xclip for Linux, pbcopy/paste for Mac and clip for Windows, so you should be able to access your specific clipboard.

Pasty will also accept piped input and if so given will return piped output.  So you can `cat myfile | pasty xml > myfile` and it will pretty-print your file for you and copy it back into that file.

If you use a text editor that understands piped input/output for its buffer, you can run that from there.
For example: in VIM, just type `:%!pasty columnAlign` to align your buffer up by column.

There are many editors available by default, each accepting zero or more arguments passed in through the terminal.  If you are looking for help, type `pasty help`.  If you are looking for specific help on a function type `pasty help functionName` where `functionName` is the name of the function you want to get help on.

Several of the editors take switches to redirect how they do what they do.  If you are working on grep, rep, or any other editor that accepts a regular expression, you can use the following switches to control the pattern:

| switch | meaning                                                         |
|--------|-----------------------------------------------------------------|
| -m     | Multi-line regex matching                                       |
| -i     | Ignore case when matching (on by default)                       |
| -g     | Globally find matches (on by default)                           |
| -I     | Do NOT ignore case when matching                                |
| -G     | Do NOT globally find matches                                    |
| -r     | Do the function in reverse                                      |
| -L     | Special for GREP, match just the matches and not the whole line |

Some editors provide a "reverse" option which is the switch `-r`, but usually it's more understandable to write the opposite word (use `xmldecode` instead of `xmlencode -r`).

Switches can be combined together like `pasty [function] -grim` which will match **g**lobal/**i**nsensitive/**m**ultiline and do the **r**everse of whatever function you were running.

## Pasty in action

Pasty will work on your clipboard, so its macros work for any text editor.

![Pasty running in xed](img/AnyEditor.gif)

## Special Notes

Since typing quotation marks and tabs in the console is difficult (for me at least), pasty provides the ability to pass in `\q` for quotation marks, `\t` for tabs and `\p` for pipes.
