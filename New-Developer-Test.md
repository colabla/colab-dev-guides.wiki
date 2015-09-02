## The Test:

Create a responsive web app that has a landing page with info about you and a working TODO list on a separate view.

### Requirements:

* Must be a SPA (single page app). After initial load, no page refreshes to move between splash page and TODO list!

* Must follow the layout indicated in the provided wire-frames (dimensions do not have to be _exact_, use your judgment in what widths/heights should be a static 'px' value and what should be a '%' value. Remember: the goal is RESPONSIVE!).

* Must be responsive for mobile phones as well as desktop (we will consider device width < 768px as mobile and device width >= 768px as desktop).

* Transition between splash page <--> TODO list must be handled by front-end routing (in the case of using ReactJS we will allow React state management as an alternative to a router). No `$('.splash').hide(); $('.todo').show();` or similar direct DOM manipulation to handle view changes.

* TODO list must be able to:
  * Fetch items from a back-end database
  * Add new items and persist them to a database
  * Update an item's completion status and/or content, and persist the changes to a database
  * Remove an item and delete it from the database
  * Filter items in the view by whether or not they are complete
  * Re-order items in the view based on when they were created

* TODO list item must include the following in the model definition / schema:
  * `complete: Boolean // whether or not the item is completed, false upon creation`
  * `content: String // a short textual description of the item to do`
  * `createdAt: Date // when the item was created, for purposes of determining view order`

* At least 1 "swoosh" effect to demonstrate your love of animations to engage users.

### Goal:

Create a non-trivial (but at the same time not overly-complicated) full-stack web development test to gauge experience and aptitude of new developers.

### Skills/Knowledge Tested:

* CRUD (create, read, update, delete) behavior with Models
* SPA (single page app) building through a front-end framework
* JSON API back-end development
* HTML structure
* CSS structure (use of SASS)
* Responsiveness (mobile-friendly, use of Twitter Bootstrap grid-layout encouraged)