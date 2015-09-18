## What is CSS?

CSS (Cascading Style Sheets) is a language used to set the styles of your page, or how it looks. It is capable of quite a bit, providing a method to create animations (keyframes), and handling user-triggered effects such as hovers, focuses, visited links, and more. It works by attaching rules to all elements that fall under a _selector_.

## Selectors

Selectors are a way for you to specify a target element (or elements) to apply your styles to. Selectors can get very specific when you need them to, even adopting some conditional rules to isolate your desired target from similar elements.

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