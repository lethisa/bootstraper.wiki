# Grid System
Bootstrap includes a powerful mobile-first flexbox grid system for building layouts of all shapes and sizes. It’s based on a 12 column layout and has multiple tiers, one for each media query range. You can use it with Sass mixins or our predefined classes.

## What is?
> In graphic design, a grid is a structure (usually two-dimensional) made up of a series of intersecting straight (vertical, horizontal) lines used to structure the content. It is widely used to design layout and content structure in print design. In web design, it is a very effective method to create a consistent layout rapidly and effectively using HTML and CSS. -- wikipedia

grids in web design organise and structure content, makes the websites easy to scan and reduces the cognitive load on users.

## How it works
Bootstrap’s grid system uses a series of containers, rows, and columns to layout and align content. It’s built with flexbox and is fully responsive.
* Containers provide a means to center your site’s contents. Use .container for fixed width or .container-fluid for full width.
* Rows are horizontal groups of columns that ensure your columns are lined up properly. We use the negative margin method on .row to ensure all your content is aligned properly down the left side.
* Content should be placed within columns, and only columns may be immediate children of rows.
* Thanks to flexbox, grid columns without a set width will automatically layout with equal widths. For example, four instances of .col-sm will each automatically be 25% wide for small breakpoints.
* Column classes indicate the number of columns you’d like to use out of the possible 12 per row. So, if you want three equal-width columns, you can use .col-sm-4.
* Column widths are set in percentages, so they’re always fluid and sized relative to their parent element.
* Columns have horizontal padding to create the gutters between individual columns, however, you can remove the margin from rows and padding from columns with .no-gutters on the .row.
* There are five grid tiers, one for each responsive breakpoint: all breakpoints (extra small), small, medium, large, and extra large.
* Grid tiers are based on minimum widths, meaning they apply to that one tier and all those above it (e.g., .col-sm-4 applies to small, medium, large, and extra large devices).
* You can use predefined grid classes or Sass mixins for more semantic markup.

## Media Queries
* Extra small <576px (col-xs- )
* Small ≥576px (.col-sm- )
* Medium ≥768px (.col-md-)
* Large ≥992px (.col-lg-)
* Extra large ≥1200px (.col-xl-)

## Auto Layout Coloumns
* Equal Width
* One Column Width
* Variable Width
* Equal Width Multi Row

## Responsive Classes
* All Breakpoints
* Stacked to horizontal
* Mix and Match

## Alignment
* Vertical Alignment
* Horizontal Alignment
