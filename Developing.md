*I will eventually be phasing this page out, as the workflow will be slightly changing for a couple of different reasons. I will eventually replace this page with the new version, but the gist will be mostly the same.* -Matt, August 2018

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
The repository purposefully does not track any code in the `/vendor`, `/node_modules` or `/bower_components` folders. Instead, the project relies on 3 separate package managers to manage third party libraries: **Composer**, **npm** and **Bower**. There's a multitude of reasons for why (these three folders combine for over **150MB** of disk space is a big one, but I digress), but each time you clone the repository or pull down major changes, you'll need to run these three following commands to keep the app running.

1. Use **Composer** to download all of the API's third party dependencies by opening a commandline/terminal window and navigating to the base directory of the PHP Draft repository and executing:
  ```shell
  composer install
  ```
  
2. Have **yarn** to pull down all local third party dependencies related to the build process:
  ```shell
  yarn install
  ```
3. Make a copy of `/deploy/deploy.php.release` to the base directory and rename it `deploy.php`

4. Now use the settings wizard to create & export or import previously created settings:

    * **If setting up for the first time**: run **`vendor/bin/dep setup`** and follow the prompts to set all necessary variables for PHP Draft to run locally.
    * **If you've already run the setup wizard for your local installation before**, run **`vendor/bin/dep import`** and follow prompts to import your PHP Draft app settings

5. At the base directory of the repository, invoke **Gulp** to build the project locally:

  ```shell
  gulp build
  ```

6. Now open a web browser and open the URL that your web server is pointing at (`http://localhost` or `http://localhost:8080` for example) and verify that everything is working.

7. If everything works as expected, run **`vendor/bin/dep export`** to export your working settings so you can re-import them at another time (especially useful if you plan to deploy work-in-progress code to a different environment from this directory - the `import` command allows you to switch between the two quickly!)
  
### Great! You're up and running. Be sure to re-run `gulp build` when you make any changes to the Angular project in order to re-compile the frontend app.

# Making Database Updates
You will need to run migrations when new ones have been added from the main repository. Easiest way to do this is to simply run Phinx's migrate command: **`vendor/bin/phinx migrate`**.

Similarly, if you wish to add or edit columns or tables, you'll need to do so by creating a new migration. [Follow the Phinx documentation](http://docs.phinx.org/en/latest/commands.html#the-create-command) on how to do so.

# Frontend Build Options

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
