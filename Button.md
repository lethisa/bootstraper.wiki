# What?
Bootstrap button with examples. Anything that is given a class of .btn will inherit the default look of a gray button with
rounded corners. However, Bootstrap provides some options to style buttons

## Button tags
The .btn classes are designed to be used with the <button> element. However, you can also use these classes on `<a>` or `<input>` elements (though some browsers may apply a slightly different rendering).

When using button classes on `<a>` elements that are used to trigger in-page functionality (like collapsing content), rather than linking to new pages or sections within the current page, these links should be given a role="button" to appropriately convey their purpose to assistive technologies such as screen readers.

## Outline buttons
In need of a button, but not the hefty background colors they bring? Replace the default modifier classes with the `.btn-outline-*` ones to remove all background images and colors on any button.

## Sizes
Fancy larger or smaller buttons? Add `.btn-lg` or `.btn-sm` for additional sizes.

## Active state
Buttons will appear pressed (with a darker background, darker border, and inset shadow) when active. There’s no need to add a class to `<button>`s as they use a pseudo-class. However, you can still force the same active appearance with `.active` (and include the aria-pressed="true" attribute) should you need to replicate the state programmatically.

## Disabled state
Make buttons look inactive by adding the disabled boolean attribute to any `<button>` element.

### Disabled buttons using the <a> element behave a bit different:
`<a>`s don’t support the disabled attribute, so you must add the `.disabled` class to make it visually appear disabled.
Some future-friendly styles are included to disable all pointer-events on anchor buttons. In browsers which support that property, you won’t see the disabled cursor at all.

Disabled buttons should include the aria-disabled="true" attribute to indicate the state of the element to assistive technologies.

## Button plugin
Do more with buttons. Control button states or create groups of buttons for more components like toolbars.

## Toggle states
Add data-toggle="button" to toggle a button’s active state. If you’re pre-toggling a button, you must manually add the `.active` class and aria-pressed="true" to the <button>.

# Button group
Group a series of buttons together on a single line with the button group. Add on optional JavaScript radio and checkbox style behavior with our buttons plugin.

## Button toolbar
Combine sets of button groups into button toolbars for more complex components. Use utility classes as needed to space out groups, buttons, and more.

## Sizing
Instead of applying button sizing classes to every button in a group, just add `.btn-group-*` to each `.btn-group`, including each one when nesting multiple groups.

## Nesting
Place a .btn-group within another `.btn-group` when you want dropdown menus mixed with a series of buttons.

