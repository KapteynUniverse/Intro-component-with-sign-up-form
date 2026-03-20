# Frontend Mentor - Intro component with sign-up form

This is a solution to the [Intro component with sign-up form on Frontend Mentor](https://www.frontendmentor.io/challenges/intro-component-with-signup-form-5cf91bd49edda32581d28fd1). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Accessibility & No-JS Implementation](#accessibility--no-js-implementation)
  - [Useful resources](#useful-resources)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the interface depending on their device's screen size
- See hover and focus states for all interactive elements on the page
- Receive an error message when the form is submitted if:
  - Any input field is empty
  - The email address is not formatted correctly
  - The password is not between 8–16 characters

### Screenshot

| Desktop View                  | Mobile View                  |
| ----------------------------- | ---------------------------- |
| ![](./screenshot/desktop.png) | ![](./screenshot/mobile.png) |

| Valid Inputs                       | Invalid Inputs                       |
| ---------------------------------- | ------------------------------------ |
| ![](./screenshot/valid-inputs.png) | ![](./screenshot/invalid-inputs.png) |

### Links

[Live Site URL](https://kapteynuniverse.github.io/Intro-component-with-sign-up-form/)

[Solution URL](https://www.frontendmentor.io/solutions/fifth-challenge-sign-up-form-3ONCu4Zw-M)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Mobile-first workflow
- Flexbox
- Pure CSS form validation (no JavaScript)

### What I learned

While building this project, I improved my understanding of:

- `<fieldset>` & `<legend>` for grouping form fields
- `autocomplete` for better user experience
- `required`, `minlength`, and `maxlength` for form validation
- `placeholder` and `:placeholder-shown` pseudo-class
- `aria-describedby` for accessible form hints
- CSS-only visual feedback for valid/invalid inputs

### Accessibility & No-JS Implementation

- All inputs have associated `<label>` elements, visually hidden using `.sr-only`
- Error hints are accessible to screen readers via `aria-describedby`
- Form validation and error UI are handled entirely with HTML5 attributes and CSS — no JavaScript required
- Buttons and links are keyboard accessible
- Color contrast for error messages and interactive elements follows accessibility best practices

### Useful resources

- [The Field Set element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/fieldset) : Used to group related form fields together, improving both semantics and accessibility.

- [The Field Set Legend element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/legend) : Provides a caption or title for the fieldset, helping screen readers understand the purpose of the grouped fields.

- [autocomplete](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/autocomplete) : Allows browsers to suggest and fill in previously entered values, improving user experience and form completion speed.

- [required](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/required) : Ensures that the input cannot be left empty, enabling native HTML form validation.

- [minlength](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/minlength) : Sets the minimum number of characters a user must enter in an input field, useful for passwords or text validation.

- [maxlength](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/maxlength) : Sets the maximum number of characters allowed in an input field to prevent excessive input.

- [placeholder](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/placeholder) : Provides a hint inside the input field to guide users on what to enter.

- [aria-describedby](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby) : Associates additional descriptive text (like hints or error messages) with a form element, improving accessibility for screen readers.

- [Very small CSS tweaks for better forms](https://youtu.be/awNYtIAu6pI?si=zWH7G6aoJgamuTSF) : A helpful video showing CSS techniques to enhance form validation, layout, and user feedback without JavaScript.

## Author

- Frontend Mentor - [Asilcan Toper](https://www.frontendmentor.io/profile/KapteynUniverse)
