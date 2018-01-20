Want to work on your own custom version of PHP Draft, or have an idea for a great feature? Here's how you can be up and running in a few short minutes (or perhaps a few long minutes, depending on your internet speed).

# Tools Required
+ **Yarn** installed globally. Yarn does a fantastically speedy job of installing all frontend dependencies from the NPM package repository.
+ Install the [**Composer**](https://getcomposer.org) PHP package manager
+ A working webserver locally that is pointed to your local copy of the repository (XAMPP or IIS Express both work - that setup is beyond the scope of this document)
+ A working MySQL server locally that has an empty `phpdraft` database as well as a user account that can access it (again, setup is beyond the scope of this document)

## Optional (but helpful) Tools
A working (or stubbed out) local SMTP server to simulate sending mail. User registration may seem broken on the front end (because the API will not get a response from an SMTP server), but you can manually enable and make the user account an admin as you do in the README.md instructions. A Ruby gem called **Mailcatcher** was useful to me while developing ([Papercut](https://github.com/jaben/papercut) is a nice Windows-only helper, too), and you can install it with these steps:
+ Install **Ruby** : [Linux/Mac OSX](https://www.ruby-lang.org/en/documentation/installation/) or [Windows](http://rubyinstaller.org/)
+ Install [**RubyGems**](https://rubygems.org/pages/download)
+ Install **Mailcatcher**:
  ```shell
  gem install mailcatcher 
  ```
+ Run **Mailcatcher**:
  ```shell
  mailcatcher
  ```
+ Update `appsettings.php` to point to `localhost:1025` (`MAIL_SERVER` is `localhost`, `MAIL_PORT` is `1025`)
+ Then access the web interface running on http://localhost:1080 to see all emails sent by the API

# Running Locally
First, you should treat your local copy of the repository as an installation of PHP Draft - so first follow README.md 's Install section.

The repository purposefully does not track any code in the `/vendor`, `/node_modules` or `/bower_components` folders. Instead, the project relies on 3 separate package managers to manage third party libraries: **Composer**, **npm** and **Bower**. There's a multitude of reasons for why (these three folders combine for over **150MB** of disk space is a big one, but I digress), but each time you clone the repository or pull down major changes, you'll need to run these three following commands to keep the app running.

Use **Composer** to download all of the API's third party dependencies by opening a commandline/terminal window and navigating to the base directory of the PHP Draft repository and executing:
  ```shell
  composer install
  ```
  
Next, ask **yarn** to pull down all local third party dependencies related to the build process:
  ```shell
  yarn install
  ```
  
## Great! Now you're ready to use the Gulp toolchain to piece together everything on the front end!

At the base directory of the repository, invoke **Gulp** to build the project locally:

  ```shell
  gulp build
  ```
  
There are several flags that can be set that change how or what processes are run during the build:

  Gulp Build Flag                      | Notes
  ---------------------------      | -------------
  `--minify`             | `boolean` Run minification on all Coffeescript transpilation (greatly reduces filesize for better network performance)
  `--templates`    | `boolean` Compile HTML Angular templates into the Javascript for better network performance
  `--concat`             | `boolean` Concatenate similar Javascript files together into singular files like `vendor.js` and `app.js` (also for better network performance)
  `--env`             | `string` Specify the environment to build for, corresponds to the `/app/config/*.json` file for environment-specific settings. Defaults to `dev` and compiles into `js/config.js`
  `--sourceMaps`               | Include Javascript sourcemaps with the build (intended for dev only)

When a new PHP Draft release is made, this is the command I run (for reference):
```shell
gulp build --minify --templates --concat --env=dist
```
# Unit Tests
To run unit tests for the project, use this command at the base directory of the code:

```shell
vendor/bin/phpunit
```

Tests are located within the `/tests` folder.

Unit test coverage is anemic and well below where it should be - I just recently added them :) As I add new features or change existing ones, I will add test coverage as best I can.
