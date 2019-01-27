# v2.3.0
### January 26, 2019
**Official Release**

**RENAMED**: Despite my severe lack of creativity since the beginning of this project, I have officially decided to rename it from PHP Draft to **Hoot Draft**, complete with a new logo. Namespacing, repo name, domain name, etc. will all be gradually migrated over in a non-breaking sort of way. Hope you like it, it's much less of a mouthful than before! 😸 

**ADDED**: #49 Invite new users feature! For now, open to all commissioners, but in the future if this is abused in any way I'll pull it back for admin-only access, but if you want to invite a pal of yours this gives them a speedy track to getting started

**ADDED**: Commish Action shortcuts. Seems like the navigation is less than intuitive, and putting the actions available to the commissioner right on the main draft page makes sense. Hopefully this makes it easier to use, but I am always open for better suggestions (hit me up on Gitter or Twitter!)

**ADDED**: Pro Player Sports scraper (get it [here](https://github.com/mattheworres/hootdraft-scraper)). Realized when I went to update the NHL and NBA CSV data (sorry guys!) that it was an incredibly dull and time consuming process I no longer wanted to do by hand. In the past I failed to use GUI-based tools, so this time I just decided to write my own with Node and related tools. So go clone that repo and you, too can scrape your own updated player data as needed!

**FIXED**: Vegas Golden Knights exist, and they should've been in the app last year. Whoops.

**FIXED**: Replaced Angular Datatables in favor of Smart-Table, complete with working sorting/filtering for the draft data columns. Because of this, the entire "Leagues by Commissioner" page is gone - you can do the same thing in a much easier way on the home page!

**FIXED**: #45 Replace mcrypt with OpenSSL. This one was silly and honestly I should've had mcrypt removed as a dependency a long time ago. Despite my initial (erroneous) thinking, this will not result in a breaking change for users and should upgrade without a hitch or any user intervention.

**FIXED**: #46 Library dependency upgrades (Deployer, Phinx, PHPUnit, Silex, Angular, etc.) as well as migrating as many Bower dependencies as possible over to NPM.


# v2.2.1
### January 5, 2019
**Fixes Release** (if I'm being honest I may have botched the semver here, but almost all of this is code refactor and a paying down of technical debt, so it doesn't feel like a minor update, but a patch as far as the user is concerned)

**REMOVED**: Coffeescript. Thanks to the [Decaffeinate](https://github.com/decaffeinate/decaffeinate) tool, I was able to convert it all into ES6 syntax, which is what I work with at my day job.

**UPDATED** A lot of the Angular code to be more consistent and use Angular 1.5 Components, as well as re-ordering of the project file structure to make it less split and more grouped at a feature level.

**UPDATED** A good chunk of the draft data access strategy in Angular was reworked as well, to be more explicit about what was responsible for getting data, and also having a clean way for multiple components to ask for it without making duplicate server requests. Also got rid of most `$scope` usages, instead most or all data is put on the controllers.

**REMOVED** Bower and NPM as tools, replacing them with Yarn.

**ADDED** A Vagrant configuration for local development. Given that you have Vagrant and VirtualBox installed on your machine (as well as your favorite code editor), you can have a fully fledged LEMP stack that has Gulp, Yarn, Composer, Phinx and Deployer already installed and ready to go. Head over to the [Developing wiki page](https://github.com/mattheworres/phpdraft/wiki/Developing) for step-by-step instructions on how to do that.

**FIXED** A few bugs that I found in the client side as I was refactoring the Angular code. Nothing huge, but things like the dropdowns on the Add Trade screen weren't quite working, etc.

# v2.2.0
### January 20, 2018
**Official Release**

**ADDED**: Deployer automated deployments with settings wizard and settings export/import. This should make installing a release (downloaded from the Github Releases page) super easy and repeatable with less human error. Follow the settings wizard once, and then allow it to back up your settings in a secure folder locally so that you can import them each time you download a new release. Maintain settings for multiple instances to easily keep them up to date. I also added a packaging task with Deployer to make building the release ZIP files for Github more repeatable and with less human error. Because I error. A lot.

**ADDED**: Phinx database migrations! No more hand-coded SQL files. Phinx is totally integrated with the automated deploys, and in most instances you shouldn't be touching much (if any) SQL. Provided a 2.1-to-2.2 SQL migration file to prepare 2.1 installs for the 2.2 code, but this should make adding columns/features pretty straightforward

**ADDED**: Support and tooling to better help CI and deployment servers to support PHPDraft installs. I have a personal copy of Atlassian Bamboo that I now use to push builds to production, and so can you. Special .ci files that have replacement tokens for secret values that servers like Bamboo and Jenkins easily replace.

**FIXED** Issues #38 and #41 - I was lazy with this bug previously by switching the MySQL mode (bad developer!) but should have fixed the queries related to the draft statistics for good now. Huzzah.

**FIXED** Issue #37 - Updated this document! My gosh. I've been sitting on these changes for like 8 months. Crazy year in terms of time spent (and not much was spent developing, good and bad) - but hopefully I can more regularly get changes out with the deployment/database dev ops support I've added.

**FIXED** Updated PHPMailer dependency to skirt a security issue (thanks to Scrutinizer!)

# v2.1.0
### August 13, 2016
**Official Release**

**ADDED**: Depth chart view. Something I've wanted to implement for years (literally). Specify which positions your league drafts for, then managers can use a drag-and-drop (desktop only - I'd like to get a mobile friendly view eventually) to setup their depth charts.

**ADDED**: Draft order randomizer - now there's no need to open a new tab to [Random.org](http://www.random.org) and manually input your teams. PHP Draft can randomize your draft order, because, well because it's 2016 and random number generators are a thing! Added some flair to make it a fun presentation, so make sure your league gathers around your screen to see who gets to draft where.

**ADDED**: The concept of historical teams. Since the Rams moved from St. Louis to Los Angeles this year, I thought this was a great time to add in some "historical compatability" as I also fixed #16. So now, drafts from previous years will still show the "St. Louis Rams", but drafts from 2016 on will only have "Los Angeles Rams" as an option.

**FIXED** Issues #17 (user management was broken). ALSO, for anyone running an instance of the app that upgraded from 1.x to 2.0, you need to change the column type of the "enabled" column on the "users" table from `BIT` to `TINYINT`. New installs won't have this issue as `initialize.sql` correctly set the column to `TINYINT`.

**FIXED** Trade bugs were squashed, and I removed unnecessary validation that each manager needed to get an asset in return (unbalanced trades are a thing now, Jason from [@drinkfive](http://www.twitter.com/drinkfive)) !)

**UPDATED** 2016 NFL player CSV data for the soon-to-be-here season.

# v2.0.3
### April 14, 2016
**Hotfix Release**

Fixed issue with missing MLB player data (sorry Joey Votto, Anthony Rizzo, Josh Harrison et. al.)

Fixed issues #12 and #13

Fixed a few random issues related to Extended NFL leagues. Saved myself entering a Github issue :)

Also updated frontend and backend dependencies, including the libraries to use JSON web tokens with Silex.

# v2.0.2
### March 15, 2016
**Hotfix Release**

Fixed issue #9 with UTC dates not displaying in local timezones properly.

Updated 2016 MLB player CSV data for the soon-to-be-here season.

# v2.0.1
### February 2, 2016
**Hotfix Release**

Fixed a minor version where admins couldn't see completed password-protected drafts.

Also reworked the project a little in order to allow for MySQL 5.5 to be used (in order to allow OpenShift deployments).

Rather than including appsettings.php in the directory above, it now stays in the base directory.

CSV data wasn't updated, but included in this release still. Will update MLB data in about a month (more free agent signings to go still)

# v2.0.0
### January 16, 2016
**Official Release**

**COMPLETE PROJECT REWRITE**

Everything you loved about version 1.3.0 and then some.

SaaS-friendly user registration/authentication/management.
Angular front end utilizing Twitter Bootstrap 3 for responsive layouts (read: works great on smartphones!)
Streamlined clean user interface designed from the bottom up to be a quick and easy experience

Project development is now considerably more complicated for beginners. Please see [DEVELOPER.md](DEVELOPER.md) for details.

Also, thanks to @JustinPyvis for the Super Rugby sports player data, and @YamieSquirrel for additional QA help!

# v1.3.0
### January 18, 2016
**Official Release**

**ADDED**: PHP autoloading to the entire app. This should help speed the app up in most instances - previously every file was being loaded on every request, but now autoloading allows us to lazy-load files as they're required.

**ADDED**: Pick timers feature. Ensure your managers are making picks in a timely manner. Specify pick times for the entire draft, or on a per-round basis. Play funny/insulting sounds when the timer runs out (works on Chromecast, too!)

**ADDED**: Add "already drafted" check to add pick calls to ensure one player isn't drafted twice.

**UPDATED**: MLB 2015 rosters CSV.

# v1.2.0
### January 10, 2016
**Official Release**

**FIXED**: REWROTE PUBLIC DRAFT BOARD. Finally, a solution I am happy with. I also re-did the styling of the board and am fairly happy with how it looks. While the board still does polling (checks every X seconds to see if there's been another pick), it only downloads data from the server that it needs. Using a counter, it's able to grab any updated picks and new ones. Before, if you edited a pick you'd have to wait until you added a new one before it showed up, but now it will show up on everyone's draft board as soon as possible.

**FIXED**: There was an issue with MLB drafts in particular where certain player positions didn't have colors. It was a CSS issue - the position was the class name, and "1B" or "2B" are invalid CSS classes by default. Added a work-around for these instances.

**UPDATED**: Add jQuery CDN lookup, but fall back to load local copy. Also updated jQuery/jQuery UI to latest versions

**UPDATED**: Updated a few portions of the site that do simple data updates to just use AJAX, like Manager edits and the "status change button"

**UPDATED**: Refactored code to use a "service" pattern. Models were pretty hefty so moving them into a separate service layer should help. Also tried to do some better error handling in the code rather than relying on return values.


# v1.1.1
### January 10, 2016
**Critical Fixes Release**

**FIXED**: Autocomplete issue - did not properly use ! (PHP Not operator) when checking the UseComplete flag

**UPDATED**: NFL 2012 CSV rosters. Control Panel - Update Pro Players and upload the new 2012 CSV files (found inside /Resources folder)

**ADDED**: Flag to use extended NFL rosters (that includes defensive players). By default its false (most fantasy leagues only track offensive players), but you can enable it. If using defensive players, it's suggest to also upload the "extended" pro players CSV file for the NFL, as this includes all defensive players as well (and offensive linemen, etc.)

# v1.1.0
**Official Release**

**ADDED**: Trades feature

**ADDED**: Autocomplete pick entry feature

**ADDED**: Customizable autocomplete tables

**FIXED**: "Undefined index" errors on high error level reporting settings

**FIXED**: Updated jQuery from 1.6.2 to 1.7.1

**FIXED**: NBA position marked as "SH" instead of "SG"

**REQUIRED**: DB Migration from previous versions (new tables, updated values): use /sql/1.0_to_1.1_migration.sql if coming from 1.0.0 - 1.0.4

# v1.0.4

**Critical Fixes Release**

**FIXED**: Minor defects related to commissioner pick entry

**FIXED**: Move several (not all) class includes to includes/global_setup.php

# v1.0.3

**Critical Fixes Release**

**FIXED**: Several minor to severe fixes.

# v1.0.2

**Critical Fixes Release**

**ADDED**: PDO replaces MySQL driver

**FIXED**: Several critical fixes

# v1.0.1

**Critical Fixes Release**

**FIXED**: Includes a few minor to severe fixes.

# v1.0.0
**Official Release**

**ADDED**: New Javascript-driven add managers UI

**ADDED**: New streamlined pick entry screen

**FIXED**: Re-write of entire codebase into MVP code pattern, OOP

# v0.9.0
**Beta Release**

**ADDED**: Everything (initial public release!)
