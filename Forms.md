## What?
Bootstrap makes it easy with the simple HTML markup and extended classes for different styles of forms. In this chapter we will study how to create forms with ease using Bootstrap.

## Form Layout
Bootstrap provides you with following types of form layouts:
* Vertical (default) form
* Inline form
* Horizontal form
Since Bootstrap applies display: block and width: 100% to almost all our form controls, forms will by default stack vertically. Additional classes can be used to vary this layout on a per-form basis.

## Form groups
The `.form-group` class is the easiest way to add some structure to forms. Its only purpose is to provide margin-bottom around a label and control pairing. As a bonus, since it’s a class you can use it with `<fieldset>`s, `<div>`s, or nearly any other element.

## Vertical or Basic Form
The basic form structure comes with Bootstrap; individual form controls automatically receive some global styling. To create a basic form do the following:
* Add a role form to the parent `<form>` element.
* Wrap labels and controls in a `<div>` with class .form-group. This is needed for optimum spacing.
* Add a class of `.form-control` to all textual `<input>`, `<textarea>`, and `<select>` elements.

## Inline Form
To create a form where all of the elements are inline, left aligned and labels are alongside, add the class `.form-inline `to the `<form>` tag.

## Form controls
Bootstrap’s form controls expand on our Rebooted form styles with classes. Use these classes to opt into their customized displays for a more consistent rendering across browsers and devices. The example form below demonstrates common HTML form elements that receive updated styles from Bootstrap with additional classes.
* Remember, since Bootstrap utilizes the HTML5 doctype, all inputs must have a type attribute.

## Textual Inputs
`.form-control` applied to each textual HTML5 `<input>` type

## Horizontal Form
Horizontal forms stands apart from the others not only in the amount of markup, but also in the presentation of the form. To create a form that uses the horizontal layout, do the following:
* Add a class of .form-horizontal to the parent `<form>` element.
* Wrap labels and controls in a `<div>` with class .form-group.
* Add a class of `.control-label` to the labels.

## Using the Grid
For more structured form layouts that are also responsive, you can utilize Bootstrap’s predefined grid classes or mixins to create horizontal forms. Add the .row class to form groups and use the `.col-*-*` classes to specify the width of your labels and controls.

Be sure to add `.col-form-label` to your `<label>`s as well so they’re vertically centered with their associated form controls. For `<legend>` elements, you can use `.col-form-legend` to make them appear similar to regular `<label>` elements.

## Checkboxes and radios
Default checkboxes and radios are improved upon with the help of `.form-check`, a single class for both input types that improves the layout and behavior of their HTML elements. Checkboxes are for selecting one or several options in a list, while radios are for selecting one option from many.

Disabled checkboxes and radios are supported, but to provide a not-allowed cursor on hover of the parent `<label>`, you’ll need to add the `.disabled` class to the parent `.form-check`. The disabled class will also lighten the text color to help indicate the input’s state.

## Default (stacked)
By default, any number of checkboxes and radios that are immediate sibling will be vertically stacked and appropriately spaced with `.form-check`.

## Inline
Group checkboxes or radios on the same horizontal row by adding `.form-check-inline` to any `.form-check`.

## Without labels
Should you have no text within the `<label>`, the input is positioned as you’d expect. Currently only works on non-inline checkboxes and radios. Remember to still provide some form of label for assistive technologies (for instance, using aria-label).

## Static controls
When you need to place plain text next to a form label within a form, use the `.form-control-static` class on an element of your choice.

## Disabled states
Add the disabled boolean attribute on an input to prevent user interactions. Disabled inputs appear lighter and add a not-allowed cursor.

## Readonly inputs
Add the readonly boolean attribute on an input to prevent modification of the input’s value. Read-only inputs appear lighter (just like disabled inputs), but retain the standard cursor.

## Control sizing
Set heights using classes like `.form-control-lg`, and set widths using grid column classes like `.col-lg-*.`

## Column sizing
Wrap inputs in grid columns, or any custom parent element, to easily enforce desired widths.

## Help text
Block-level help text in forms can be created using `.form-text` (previously known as .help-block in v3). Inline help text can be flexibly implemented using any inline HTML element and utility classes like `.text-muted`.

## Block level
Block help text—for below inputs or for longer lines of help text—can be easily achieved with `.form-text`. This class includes display: block and adds some top margin for easy spacing from the inputs above.

# Validation
Bootstrap includes validation styles for danger, warning, and success states on most form controls.

How it works
Here’s a rundown of how they work:
* To use, add `.has-warning`, `.has-danger`, or `.has-success` to the parent element. Any `.col-form-label`, `.form-control`, or custom form element will receive the validation styles.
* Contextual validation text, in addition to your usual form field help text, can be added with the use of `.form-control-feedback`. This text will adapt to the parent `.has-*` class. By default it only includes a bit of margin for spacing and a modified color for each state.
``Validation icons are url()s configured via Sass variables that are applied to background-image declarations for each state.
* You may use your own base64 PNGs or SVGs by updating the Sass variables and recompiling.
* Icons can also be disabled entirely by setting the variables to none or commenting out the source Sass.

## Defining states
Generally speaking, you’ll want to use a particular state for specific types of feedback:
* Danger is great for when there’s a blocking or required field. A user must fill in this field properly to submit the form.
* Warning works well for input values that are in progress, like password strength, or soft validation before a user attempts to submit a form.
* And lastly, success is ideal for situations when you have per-field validation throughout a form and want to encourage a user through the rest of the fields.

# Custom forms
For even more customization and cross browser consistency, use our completely custom form elements to replace the browser defaults. They’re built on top of semantic and accessible markup, so they’re solid replacements for any default form control.

## Checkboxes and radios
Each checkbox and radio is wrapped in a <label> for three reasons:
* It provides a larger hit areas for checking the control.
* It provides a helpful and semantic wrapper to help us replace the default `<input>`s.
* It triggers the state of the `<input>` automatically, meaning no JavaScript is required.
We hide the default `<input>` with opacity and use the `.custom-control-indicator` to build a new custom form indicator in its place. Unfortunately we can’t build a custom one from just the `<input>` because CSS’s content doesn’t work on that element.

We use the sibling selector (~) for all our <input> states—like :checked—to properly style our custom form indicator. When combined with the `.custom-control-description` class, we can also style the text for each item based on the `<input>`’s state.

In the checked states, we use base64 embedded SVG icons from Open Iconic. This provides us the best control for styling and positioning across browsers and devices.
