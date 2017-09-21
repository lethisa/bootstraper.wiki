## What?
Bootstrap uses Helvetica Neue, Helvetica, Arial, and sans-serif in its default font stack. Using typography feature of Bootstrap you can create headings, paragraphs, lists and other inline elements. Let see learn each one of these in
the following sections.

## Global settings
Bootstrap sets basic global display, typography, and link styles. Specifically, we:
* Use a native font stack that selects the best font-family for each OS and device.
* For a more inclusive and accessible type scale, we assume the browser default root font-size (typically 16px) so visitors can customize their browser defaults as needed.
* Use the $font-family-base, $font-size-base, and $line-height-base attributes as our typographic base applied to the `<body>`.
* Set the global link color via $link-color and apply link underlines only on :hover.
* Use $body-bg to set a background-color on the <body> (#fff by default).

These styles can be found within _reboot.scss, and the global variables are defined in _variables.scss.



## Headings
All HTML headings (h1 to h6) are styled in Bootstrap

## Inline Subheadings
To add an inline subheading to any of the headings, simply add `<small>` around any of the elements or add .small class and you will get smaller text in a lighter color.

## Display headings
Traditional heading elements are designed to work best in the meat of your page content. When you need a heading to stand out, consider using a display heading—a larger, slightly more opinionated heading style.

## Lead
Make a paragraph stand out by adding `.lead.`, to add some emphasis to a paragraph, add class="lead". This will give you a
larger font size, lighter weight, and a taller line height

## Emphasis
HTML's default emphasis tags such as <small>, sets text at 85% the size of the parent, `<strong>` emphasizes a text with heavier font-weight, and `<em>` emphasizes a text in italics. Bootstrap offers a few classes that can be used to provide emphasis on texts 

## Inline text elements
Styling for common inline HTML5 elements.

## Text Style
Easily realign text to components with text alignment classes.
* text alignment (justify, left, rifht, center, card block) 
* text transform
* font weight and italics

## Abbreviations
Stylized implementation of HTML’s `<abbr>` element for abbreviations and acronyms to show the expanded version on hover. Abbreviations have a default underline from Normalize.css and gain a help cursor to provide additional context on hover and to users of assistive technologies.
Add `.initialism` to an abbreviation for a slightly smaller font-size.

## Blockquotes
For quoting blocks of content from another source within your document. Wrap `<blockquote class="blockquote">` around any HTML as the quote.

## Addresses
Using `<address>` tag you can display the contact information on your web page. Since the `<address>` defaults to display: block; you’ll need to use tags to add line breaks to the enclosed address text.

