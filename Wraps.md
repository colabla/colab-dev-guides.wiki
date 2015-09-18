# Preorder app (Angular, Sinatra)

### Sinatra

- [Sinatra and Stripe] (https://stripe.com/docs/checkout/guides/sinatra) play VERY nicely together. The back-end that processes payments on pre-orders is one file strong.

I tweaked the tutorial above slightly so that we have more control over what payment amount gets sent to the back-end. Similar projects of the Single-Page-App quick checkout-type can use this stack.
- Sinatra back-end has only one route for processing payments. The rest of this app mostly uses AngularJS.
- We are going to need to come up with a way to move all of the customers we receive through preorders into Cratejoy.




# Cratejoy
If you have experience with Shopify, then Cratejoy will appear very similar. A lot of design changes are handled through the GUI editor. But, for more fine-grained control, you will need to dive into the code. For the most part it is plain HTML, CSS, JavaScript. Furthermore, many Cratejoy themes are enhanced with Bootstrap. You will notice some curly brackets as well. This curly bracket notation is called Jinja.

### Helpful Links
- [Cratejoy explanation](http://docs.cratejoy.com/docs/introduction-to-jinja) - this is good for finding Cratejoy-specific helpers that you can use in the template language. Things like "store" and "page" can provide useful information when debugging design-related problems. At one point I had to conditionally display an image depending on which page we were on. I was able to figure it out by outputting the evaluated expression to the html page and then using that info to figure out how to structure the conditional statement.
- [Jinja documentation](http://jinja.pocoo.org/docs/dev/templates/) - This is more Jinja-specific and explains the syntax a little bit better. In the Cratejoy text editor you should be able to write {{ 1+2 }} in an HTML file and view "3" on the page. Conditional statements use the words "and" and "or" instead of && or || like in Ruby/JavaScript.

### Other
- Use Google Chrome inspector (right-click --> inspect element) to debug CSS-related issues. Some themes have very specifically targeted CSS.
- There are plans to develop our own internal theme using the API.