# How to Edit Wiki Pages

This wiki uses the [Markdown](http://daringfireball.net/projects/markdown/) syntax. The [MarkDownDemo tutorial](https://bitbucket.org/tutorials/markdowndemo) shows how various elements are rendered. The [Bitbucket documentation](https://confluence.atlassian.com/x/FA4zDQ) has more information about using a wiki.

The wiki itself is actually a git repository, which means you can clone it, edit it locally/offline, add images or any other file type, and push it back to us. It will be live immediately.

Wiki pages are normal files, with the .md extension. You can edit them locally, as well as creating new ones.

Covered on this page...

[TOC]

## Getting Started

* Watch [Markdown Crash Course](https://youtu.be/HUBNt18RFbo)

### Linking to another Wiki page

To link to another wiki page in the BitBucket wiki, use the Markdown wiki syntax where the text to be displayed is in square brackets and the name of the desired wiki page is in parenthesis.

e.g. `[Other Wiki Page](OtherWikiPage)`. 

If a wiki page named **OtherWikiPage** does not currently exist, click on the link after saving the current wiki page and BitBucket will ask you if you want to create a new wiki page with the given name ("OtherWikiPage" in this case). 

The convention is to make the title/name of each wiki page upper camel case without any spaces, e.g. `OtherWikiPage` rather than `Other Wiki Page`. The reason for this is that each the BitBucket wiki can be downloaded or cloned just like a git repo. When you do this, each wiki page will show up as a file and filenames with spaces in them are no fun to work with.


## Syntax highlighting


You can also highlight snippets of text (we use the excellent [Pygments][] library).

[Pygments]: http://pygments.org/


Here's an example of some Python code:

```
#!python

def wiki_rocks(text):
    formatter = lambda t: "funky"+t
    return formatter(text)
```


You can check out the source of this page to see how that's done, and make sure to bookmark [the vast library of Pygment lexers][lexers], we accept the 'short name' or the 'mimetype' of anything in there.
[lexers]: http://pygments.org/docs/lexers/


Have fun!

# Basics of Using Markdown

Markdown is a way of styling text on the web. It is designed to be easiest to read. It allows many functions that the user can implement which are further explained below.

### Making Lists

Markdown gives the ability to create lists of many forms. For example,

1. I can
2. make a list
3. of numbers

or
 
- I can
- make a list
- of bullets

### Code Snippets

This is Python:
```
#!python

for i in range(2):
   print("I can use markdown :)")
```

This is Java:
```
#!java

int x = 0
while(x <= 2)
{
   print("I can use markdown :)")
   x++
}
```