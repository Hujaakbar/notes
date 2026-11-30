# HTML & CSS Tips

## Best tip

- [ ] First, define WHAT you want, then search for HOW to do it.

## HTML Tips

- [ ] refer to [devsheets.io](https://devsheets.io/sheets/html)
- [ ] for simple websites that do not use frameworks, use jinja templates to generate pages
- [ ] now html is very powerful thanks to new elements and attributes. Try to achieve the desired style/format in html first, before trying to do it using CSS

---

Use lazy loading for as many elements and especially external libraries

Since the mismatch of the trailing slash causes redirects which means wasted extra time and recourse
Make sure that all the urls are the same and use the same pattern either always ends with slash or never ends with slash

## CSS Tips

- [ ] use mobile-first approach
- [ ] target both new and old mobile phones. For example, iphone 8 as an old smartphone target.
- [ ] refer to [devsheets.io](https://devsheets.io/technology/css)

---

When popover (html property) and anchor (both htlm and css property) become fully supported. Use them to have popups, instead of manipulating things manually using JavaScript. Let the browser do it

use css subgrid

css light dark: https://youtube.com/shorts/gPuxwFCNiHI?feature=shared

cute font face: 'Sniglet', cursive

## General Tips

https://devsheets.io

In httml, css and JavaScript file names use versioning
Such as app.v1.js
Because caching works with urls, so if the contents of the file change but not the filename, browser doesn't know to update it, so it is better to version numbering them

Don't just use toggles to change the state
Like a=!a
Because when a user opens the same page in two different tabs and clicks on the same button, let's say expand button on the both pages, the server might get confused.
At least check what is the case

use https://codewiki.google/ to generate temporary docs