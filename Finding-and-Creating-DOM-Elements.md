Ut2l has a simple way of grabbing/creating HTML elements.

## Finding elements
```javascript
// "_" is an alias for "util". They are interchangeable.
// function parameters: util(searchQuery, index/callback, secondaryCallback)

_(".foo") // same as document.querySelector
_(".foo", 2) // gets the third element with the class "foo" and util-mods it.
_(".foo", (element, index) => {}) // runs the callback function for every element and util-mods each one.
_(".foo", 2, (element) => {}) // runs the callback function once, for the third element with the class "foo" and util-mods it.
_("#bar") // gets element by id and util-mods it.
_("p") // grabs the first <p> tag in the DOM and util-mods it.
_(existing_html_element) // returns the util-modded element.
```

## Creating elements
Create an HTML element using `_.create(...)`:
```javascript
// function parameters: util.create(type).set...

const bar = _.create("div")
  .setInnerHTML("innerhtml") // sets the InnerHTML
  .setClassList(["a", "b"]) // sets the FULL classlist
  .addClass("c") // adds a class to the classlist
  .addAttribute("property", "value") // adds an attribute
  .setId("foo") // sets the id
  .render(); // renders the element

document.body.append(bar); // append the element to the body
```

Util-Mod: Modify an element and add simple properties that make it easier to modify. (See UNDER-CONSTRUCTION)