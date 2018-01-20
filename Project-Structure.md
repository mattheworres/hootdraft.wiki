If you intend on submitting code to the project, it would be helpful for you to have a basic understanding of how things are structured on both the backend (Silex/PHP) and the front end (Angular/Coffeescript). PHP Draft is no longer written in "your father's PHP", and was intentionally done this way to vastly improve its maintainability and increase the ease to introduce new features.

# Back end (API)
Using the [Silex](http://silex.sensiolabs.org/) microframework, the API is the "brain center" of the entire application. It handles security, and coordinates all data access in conjunction with said security. It does this as a mostly [REST](https://en.wikipedia.org/wiki/Representational_state_transfer)ful API.

Starting with each request made, the API is kickstarted through `/api/bootstrap.php`, which just pulls in all necessary **Silex** setup files contained in `/api/config/`. For brevity we will assume  "it just works" is a good enough explanation for this section - requests in the form of `/api/resource/id` are properly routed to **Controllers**, and we're OK with that black box abstraction :)

**Controllers** are classes that are responsible for taking a web request, invoking whatever other classes are necessary to complete the request, and then formulate a response. Like in many **MVC** patterns, PHP Draft controllers should be *very lightweight* (which means **no business logic should reside in a controller**).

**Domain** (folder) is a catch-all area used to denote "business logic lives here". It's over-arching and doesn't perfectly fit in some cases, but most of the time works. 

**Entities** are classes that are 1-to-1 representations of database tables. They contain **absolutely no** logic and are intentionally kept barebones. They define a class structure that **DBAL** (Doctrine Database Access Layer, a wrapper around **PDO** - which is PHP Data Objects) can use to automatically map data from `SELECT` queries into.

**Migrations** (folder) just contains all database operations in **SQL** to allow sites to migrate to new versions.

**Models** are classes that provide a go-between for business logic code and the database. This data only exists in memory.

**Services** are (for a lack of a better term) classes that provide a public interface to other classes for performing actions that require more than the most basic amount of business logic. Most of the time a Controller will invoke a Service in order to fulfill a request.

**Validators** are classes that perform data validation to ensure all data sent to the API is valid. Defining maximum field lengths or that only valid values are present on particular fields are all handled within validators.

**Repositories** are classes that act as an abstraction to the database. Needing to read or write to the database should always occur in a Repository, but should be kept relatively straight forward in terms of just in/out database operations. 99-100% of the API's **SQL** should live in these files.

# Front end (Angular)
The front end of the app utilizes the [AngularJS](http://www.angularjs.org) framework, which means it's a [single page app](https://en.wikipedia.org/wiki/Single-page_application) (one data-heavy network load up front for speedier, more user-friendly data-only API requests for the rest of the time). `index.html` loads **once**, and then from then on the front end app asks the API to dynamically update the page from there.

The app also uses [Twitter Bootstrap](http://getbootstrap.com/) in order to provide a nicer more standardized user interface that leverages some really nice interface components. Bootstrap is known for allowing dead-simple responsive layouts - a single HTML file can describe where everything needs to be on-screen for both a smartphone screen (600 pixels wide) or a ultra high-end desktop monitor (2,800+ pixels wide) - and update dynamically as the screen size changes.

The app's Javascript is actually not written in Javascript - its source is written in [Coffeescript](http://coffeescript.org/) and then is transpiled into Javascript that browsers understand.

Additionally, the CSS for the app is written in [LESS](http://lesscss.org/) and then processed into browser-readable CSS.

`/coffee/app.coffee` is the definition of the main `app` module, and it defines all third party module dependencies that other classes may invoke (Angular leverages dependency injection)

`/coffee/router.coffee` defines all "page" routes within the Angular single page app. This ties a URL route (in the browser's address bar) to a Controller file, and marries both of them to an HTML Template file. So going to `/draft/3` means that `DraftIndexController` is handed a `draft_id` parameter value of `3`, and `/templates/draft/index.html` is the template the user is rendered. Simple, right? :)

`/coffee/config/` contains files that configure the app once, so it includes putting the JWT auth token (if present) on every request.

`/coffee/constants/` contains values that will not change, but are defined to help skirt the [magic string](https://en.wikipedia.org/wiki/Magic_string) anti-pattern

`/coffee/controllers/` are classes that are responsible for handling user requests to load a new "page" of the application. They contain interaction logic that includes making calls to the API for data that views (**templates** in the Angular world) will need

`/coffee/directives/` are Angular-specific classes that encapsulate both a specific piece of front end HTML as well as a lightweight piece of Javascript backend to handle user interaction code. In most instances you can consider a custom directive a *cookie cutter* of HTML and Javascript goodness :)

`/coffee/listeners/` are containers of logic within Angular's `run` block that contain an event listener using Angular's built-in [pub-sub](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern) architecture. One event per file at most, this is code that will occur asynchronously.

`/coffee/services/` are classes that encapsulate business logic that Controllers shouldn't need to know