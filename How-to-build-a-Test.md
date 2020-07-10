# Page Object pattern

BDDStack follows the Page Object pattern, the Page Object Pattern gives us a common sense way to model content in a reusable and maintainable way. 

`Within your web app’s UI there are areas that your tests interact with. A Page Object simply models these as objects within the test code. This reduces the amount of duplicated code and means that if the UI changes, the fix need only be applied in one place.`

**Page Objects** can be thought of as facing in two directions simultaneously. Facing towards the developer of a test, they represent the services offered by a particular page. Facing away from the developer, they should be the only thing that has a deep knowledge of the structure of the HTML of a page (or part of a page) It’s simplest to think of the methods on a Page Object as offering the "services" that a page offers rather than exposing the details and mechanics of the page. As an example, think of the inbox of any web-based email system. 

The Page Object Pattern is an important technique, and Geb provides that support via its page and module constructs.
