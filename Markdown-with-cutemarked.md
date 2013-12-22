The basic rules where still noted in the introduction. The elements for a fast and successful start into the world of markdown are explained in the following chapter. Beyond that, CuteMarkED offers some extensions, allowing more complex HTML results. These enhancements are not part of the *basic vocabulary* by [Gruber][a], but they are supported by other markdown editors more or less too.

> First, the options are described, examples follow at the end of each section.

[a]: http://daringfireball.net/projects/markdown/ "Project Page of John Gruber"

### Paragraph Structures

This means all elements pointing to everything between start and end of a paragraph. A paragraph usually is identified by a blank line in markdown notation. But this is not mandatory. In technical view key <kbd>&#9166;</kbd> ("Enter-key") generates the code for *end of paragraph*. Examine a text from begin to end all paragraphs are separated by <kbd>&#9166;</kbd>, except beginning of the first and ending of the last.

#### Headings

There are six level, marked by one `#` to `######` hash symbols at the beginning of a line. CuteMarkEd enlarges text in those paragraphs as a support, while writing. This visual structure support is not stored in the document. The document is always stored as plain text.

> Surtcuts <kbd>ALT</kbd> <kbd>&larr;</kbd> or <kbd>ALT</kbd> <kbd>&rarr;</kbd> increase or decrease a paragraph level.


#### Quotes

A  `>` ("larger") symbol at start of line is marking the beginning of quotes. Depending to the style set used, quotes are differently displayed. You may switch them with <kbd>STRG</kbd> <kbd>1</kbd>...<kbd>7</kbd> or select one from the menu (*Extra &rarr; Styles*).

> CuteMarkEd HTML code will enclose quotes with the corresponding `<blockquote>` command.

#### Lists 

The <kbd>Tab</kbd> key will indent the following described list options. This creates levels. A missing list symbol after <kbd>Tab</kbd> indents to the preceding list level. You may freely mix list marks. The notation of present hierarchy is defined with the first entry.


##### Bulleted Lists

Place a `-` or `+` at the beginning of a line to label a bullet list entry.

##### Ordered Lists

Beginning with a number `1` (or any other) together with a period an a space generates a numbered list. Correct numbering is done by CuteMarkEd, you may simply repeat *1* (or any other) in each line of the ordered list.

> CuteMarkEd does support alphabetical lists as-well. This is not part of the standard and has to be activated with *Extras &rarr; Markdown Enhancements &rarr; Alphabetical Lists*. Usage is same as described for numbered lists, there is no distinction between upper or lower case letters.
	
   
##### Definition Lists
  
Lists with a leading heading and following description. CuteMarkEd recognizes them by a colon at the beginning of a line or paragraph. The description may follow directly in the following line or separated by one (or more) blank line. You may create more than one indented paragraphs as a description for a definition, but only the first paragraph must have the leading colon.

Blank line(s) between definition and text element can control whether the text element is enclosed with HTML paragraph marks (`<P> ... </ P>`) or not.

> Definition Lists are not part of the standard and not supported in every theme, CuteMarkEd offers for display. The generated HTML code will always contain suitable code translations for addressing it with some additional style sheet options.

#### Table

The basic vocabulary does not support tables. CuteMarkEd supports a notation made popular by [PHP-Markdown-Extra][c]. Columns are seperated by a *pipe* symbol `|`. The symbol is optional at the start or end of line, but you can not vary leaving or using it.

[c]: http://michelf.ca/projects/php-markdown/extra/ "Zur Beschreibung von PHP Markdown Extra"

Tables are recognized by their title line followed by  a formatting description. The title line defines the interpretation fo the *pipe* symbol (start/end of line). The formatting description defines the alignment of the columns. CuteMarkED corrects missing pipe-symbols *at the end of a line* during export to html.

> Columns connecting cells are currently not supported. 

#### Code Samples

A *code sample area* can be notified by three or more spaces **at the beginning** of each line. Using this option may be a little bit exhausting for longer code samples. Because of this, starting a line with three or more *tilde* symbols (`~~~`) starts and ends an area, that is displayed *as typed* in the resulting HTML document. For secure recognition a leading and trailing blank line is suitable. This is known as **Fenced Codeblock**. If *Extra &rarr; Code highlighting* is activated, the code block (HTML, Javascript, PHP, …) will be nicely formatted. 

> Code samples are surrounded by `<pre><code>` in resulting HTML. 

#### Horizontal Lines

Separating lines will be generated with three or more asterix `***` in a line. 



#### Samples

Because of GitHub markdown limitations, it is not possible to display the markdown translations of CuteMarkEd correctly. To give you a complete impression of the above descriptions, copy the following code into the edit window of CuteMarkEd and step through the different themes (<kbd>STRG</kbd><kbd>1</kbd> … <kbd>STRG</kbd><kbd>6</kbd>) or *Extra &rarr; Styles &rarr; …* .

~~~
# Heading 1
to
###### Heading 6

> This is a comment,...

>> and that is a comment in a comment

1. Ordered List
  7. With Hirarchy
  1. numbered
     7. indented
     1. still counting
Some more text indented to the preceeding hirachy.   
Forced by some blanks in the first (numbered) line. Details below.
1. the higher hirarchy aswell
   - with an unordered list
   + simply as that
   * you may mix symbols
9. The leading number does not matter, only remind number, period and space for introduction. 

The definition
: belonging description

  Another descritpion

  : This is an indented element with lower hirarchy.

    And a following paragraph in it.

    3rd level description

    : with some more details in it.

| Column 1 | Column 2 | Column 3 | Column 4 |
| :-: | :- | -: | - |
| Centered | Left aligned | flush right | Standard |
|multiple columns are currently not supported||||


     Sample Code

***

~~~

