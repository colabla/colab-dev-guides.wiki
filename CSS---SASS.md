## What is CSS?

CSS (Cascading Style Sheets) is a language used to set the styles of your page, or how it looks. It is capable of quite a bit, providing a method to create animations (keyframes), and handling user-triggered effects such as hovers, focuses, visited links, and more. It works by attaching rules to all elements that fall under a _selector_.

## Selectors

Selectors are a way for you to specify a target element (or elements) to apply your styles to. Selectors can get very specific when you need them to, even adopting some conditional rules to isolate your desired target from similar elements. At a very basic level, common selectors you would see are:
* element (`span, div, p, section, html, body, input`)
* class (`.header, .content, .photo-gallery`)
* id (`#section-top, #step1, #checkout-wrapper`)

Selectors can also be combined for extra specificity when a rule may apply to more than the element(s) you want to match.
* `section.full-width` would apply to all elements `section` that also have class `full-width`, where as
* `section .full-width` (note the space) would apply to all elements that have class `full-width` and are children (any level deep) of element `section`

Beyond the basic element, class, and id level selectors and their combinations, CSS also has a number of supported selectors that are state based and sibling/child logic based.

The logic selectors can get you very very precise results without requiring you to create ad-hoc HTML classes, or create a separate handling in whatever you use to render HTML.

Example:  
Suppose you have a list (`<ul>` wrapped around `<li>`'s) and you want to make the third list item have a different background:
```css
ul li:nth-child(3) {
  background: red;
}
```
**NOTE**: nth-child selectors are NOT 0 indexed

More meaningful example:  
Suppose now we have the same list of items, but instead of just the 3rd item having a background, we want every 3rd (multiple of 3) item to have that background. CSS allows us to use a formula in the form of `xn` where `x` is a cycle size to specify repeating patterns:
```css
ul li:nth-child(3n) {
  background: red;
}
```
**NOTE**: the full formula is actually `xn+y` where `x` is cycle size and `y` is an offset, so using `nth-child(2n)` will match every other element, BUT starting from the second element, while `nth-child(2n+1)` will offset that behavior by 1, giving you every other element starting from the first. The value of `y` can be + or -.

State based selectors can come in very handy as well for creating some very basic transitions and animations. Often, people will use JavaScript and create event listeners for hover events over an element, only to change the color of the element or modify something that could be handled via CSS. There are a lot of myths out there about CSS vs. JavaScript animations, and I'll try to dispel some of them for you:
* CSS is not a clear winner, and can be very tedious to use for complex chained sequences of animations
* CSS is great for simple things like changes based on hovering or focusing, or 3d transforms because they are simple to type with your styles and creates a separation of concerns between your JavaScript and your styling
* The reason a lot of people hate on JavaScript animations as slow or clunky is because of the heavy use of jQuery's animate library, and the deal with jQuery is ease of use at the huge cost of performance (there are now some really great, efficient, and easy to use JS animation libraries out there such as GSAP and VelocityJS)

My suggestion: use CSS animations for the simple stuff that you're going to be putting in every project (link color transitions on hover, pop-ups bouncing on enter, invalidated inputs shaking), and JavaScript for complex animations (different pieces which are dependent on time or completion of a chain of previous animations, logic driven animations)

## How to debug your CSS on mobile
### Option 1:
- With latest version of Google Chrome, open Chrome developer tools (right click on the page --> Inspect Element)
- You should see a small icon in top-left corner that looks like a phone (next to magnifying glass). Click it.
- Your browser window should change and you can select a device to "spoof" (iPhone, iPad, Samsung Galaxy S4, etc). Refresh the page for optimal results.
- Edit your SCSS/CSS

### Option 2:
- Connect both your phone and your computer to the same wi-fi network.
- Are you running a server via localhost? Great. You will need to know which port you are using on localhost (often this will be port 3000).
- Find out your wi-fi IP Address. On a Macbook you can do this by going to System Preferences --> Network --> Wi-Fi.
- You should see a message that says something like, "Wi-Fi is connected to [network] and has the IP address xx.xx.xx.xx."
- Navigate to that IP address (whatever it says in place of "xx.xx.xx.xx") and the port you're using (so the format is something like "xx.xx.xx.xx:3000") on your phone's browser and you will hopefully see your app on your phone.

## External Resources
* http://www.w3.org/TR/css3-selectors/#selectors - this is my go-to cheat sheet for selectors. I've rarely needed anything else (and don't remember using any other reference) to figure out the best CSS only way to target an element/group of elements
* https://daneden.github.io/animate.css/ - very well written library that gives you simple CSS class driven animations for your DOM