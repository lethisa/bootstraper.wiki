## HTML DOCTYPE
Bootstrap makes use of certain HTML elements and CSS properties that require the use of the HTML5 doctype. Hence, include the below piece of code for HTML5 doctype at the beginning of all your projects using Bootstrap.

## Mobile First
Mobile first styles can be found throughout the entire library instead of them in separate files. You need to add the viewport meta tag to the `<head>` element, to ensure proper rendering and touch zooming on mobile devices.
`<meta name="viewport" content="width=device-width, initial-scale=1">`
* width property controls the width of the device. Setting it to devicewidth will make sure that it is rendered across various devices (mobiles, desktops, tablets...) properly.
* initial-scale=1.0 ensures that when loaded, your web page will be rendered at a 1:1 scale, and no zooming will be applied out of the box.

## Responsive Images
Images in Bootstrap are made responsive with .img-fluid. max-width: 100%; and height: auto; are applied to the image so that it scales with the parent element.
`<img src="..." class="img-fluid" alt="Responsive image">`
* Image thumbnails
In addition to our border-radius utilities, you can use .img-thumbnail to give an image a rounded 1px border appearance.
`<img src="..." alt="..." class="img-thumbnail">`
* Aligning images
Align images with the helper float classes or text alignment classes. block-level images can be centered using the .mx-auto margin utility class.
`<img src="..." class="rounded float-left" alt="...">
`<img src="..." class="rounded float-right" alt="...">`
`<img src="..." class="rounded mx-auto d-block" alt="...">`

## Typography and Links
Bootstrap sets a basic global display (background), typography, and link styles:
* Basic Global display: Sets background-color: #fff; on the `<body>` element.
* Typography: Uses the @font-family-base, @font-size-base, and @lineheight-base attributes as the typographic base.
* Link styles: Sets the global link color via attribute @link-color and apply link underlines only on:hover.

If you intend to use LESS code, you may find all these within scaffolding.less.

## Normalize
Bootstrap uses Normalize to establish cross browser consistency. Normalize.css is a modern, HTML5-ready alternative to CSS resets. It is a small CSS file that provides better cross-browser consistency in the default styling of HTML elements.

## Containers
Use class .container to wrap a page's content and easily center the content's as shown below.

