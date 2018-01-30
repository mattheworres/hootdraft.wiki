 1. Download the latest release from the **[project releases page](https://github.com/mattheworres/phpdraft/releases)** and extract the project to a temporary local directory.

 1. Create an empty MySQL database and a corresponding MySQL user that has full access to this database.

 1. Additionally, you should have a webserver (Apache, Nginx or IIS) setup to serve HTML and PHP. You will need to have the following items ready before beginning setup and deployment:
     - The IP address or DNS name of the webserver the app will be served from (SSH must be enabled & keys created - see [this article](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2) for help)
    - [Yarn](https://yarnpkg.com/lang/en/docs/install) installed on your server
    - [Node](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04) installed on your server, versions 8 or above (also, see [this AskUbuntu answer](https://askubuntu.com/a/480642) if you need help updating the version installed on your machine)
    - [PHP](http://php.net/manual/en/install.php) (preferably 7.0+) installed on your server and wired up to your web server of choice
    - Both the `mcrypt` and `pdo_mysql` PHP extensions enabled. To check, run `php -m | grep mcrypt` and `php -m | grep pdo_mysql` - if each command returns `mcrypt` and `pdo_mysql` respectively, they are installed.
    - A long, randomly generated JWT seed token (generate at least a 32-character token using a generator - [Google](http://lmgtfy.com/?q=generate+long+random+string) can help :) )
    - [Google Recaptcha 2](https://www.google.com/recaptcha) registration, both public and private keys
    - SMTP server credentials (like [Mailgun](https://www.mailgun.com) )
    - The absolute file path to the base directory the application will be stored on the webserver
         - **IMPORTANT** Requests from Apache/Nginx/IIS should be pointed to a [symbolic link](https://en.wikipedia.org/wiki/Symbolic_link) called `current` located within the `yoursite.com` folder (`/var/www/yoursite.com/current`, for example) which will be auto-created and updated during the PHPDraft deployment. Ensure the SSH user has full write permission to this directory, too.
		 - Within the `yoursite.com` folder on your server, multiple folders will (eventually, after multiple deployments) exist, each named a sequential number corresponding to the "build" contained within (so you will see folders `1` and `2` within the `yoursite.com` folder after 2 deployments). The symbolic link (`current`) will be automatically updated to point to the latest build during deployment.

 1. Open a command prompt or terminal on your computer, and navigate to the temporary local directory (same folder as `index.html`). Type **`vendor/bin/dep setup`** and hit enter to begin the automated PHP Draft settings wizard. It will ask you questions in the terminal window, type in the answers and hit enter to save.

 1. If your PHP Draft install will be at the base of the domain or subdomain (as in `sub.example.com` or `www.example.com`), **you may skip this step**. If your base URL looks like `www.example.com/phpdraft`, **do the following**:

    - Open `index.html` and find this HTML: `<base href="/">` and change it to match the directory path after the base domain. So if your base URL is `www.example.com/phpdraft`, then you must edit the HTML like this: `<base href="/phpdraft/">`

 1. Make any necessary changes to your `.htaccess` (Unix-like) or `web.config` (Windows) config files.
     - If you updated base `href` tag in `index.html` above, you'll need to edit line 5 of `.htaccess` like so: `RewriteBase /phpdraft`

 1. (Optional) Once the settings wizard has finished, type **`vendor/bin/dep backup`** to take the settings files the wizard created for you in the last step, and back them up in a *secure folder* elsewhere on this machine.

>This is helpful when upgrading the app in the future, as you can import these settings before deploying the application. A good suggestion is within your logged in user's home folder (along side Documents and Downloads folders, for example) in a folder called "phpdraft_settings". If you have more than 1 install, you would need to keep them in separate folders within `phpdraft_settings`

 1. **Time to deploy!** For best results, ensure your current machine is on hardwired ethernet instead of wireless.

 1. Type **`vendor/bin/dep deploy`** and wait as the deployer automatically uploads the app, installs dependencies and updates the app database. If you receive a success message from the deployer, continue on!

     - Check the project Gitter chat, or ping [Matt on Twitter](https://twitter.com/mattheworres) for help in this process.

 1. Go to the base URL of your PHP Draft install and register a new user account with your email address.

 1. In the `phpdraft` database, find the row in the `users` table that corresponds to your newly created account. Make three edits:

    - Change the value in the `enabled` column to `1` (which will enable your account)
    - Change the value in the `roles` column to `ROLE_ADMIN,ROLE_COMMISH` (which will make your account both a site administrator and a commissioner)
    - Change the value in the `verificationKey` to `NULL` (this deletes the key contained in the new user email sent to your email address - you don't need to validate your own email :) )

 1. Log in with your email address and password.

 1. In the top header bar, click on **Admin Stuff** then select **Player Data**. Using the CSV files contained in the `/resources/` directory, update each sport with the matching CSV file:

  Sport                      | CSV File
  -------------              | -------------
  Football (NFL)             | ProPlayers_NFLStandard_20xx.csv
  Football - Extended Rosters (NFL)    | ProPlayers_NFLExtended_20xx.csv
  Baseball (MLB)             | ProPlayers_MLB_20xx.csv
  Basketball (NBA)             | ProPlayers_NBA_20xx.csv
  Hockey (NHL)               | ProPlayers_NHL_20xx.csv
  Rugby (Super15)            | ProPlayers_Super15_20xx.csv

##### Congratulations! You have installed PHP Draft. Enjoy!

#### Common Issues

1. If you are encountering issues while `SaltService` attempts to create password salts (in new user registration and forgotten password processes), your installation of PHP may be missing the `mcrypt` extension. Depending on what type of PHP you have installed your mileage may vary, but `SaltService` requires the extension to be installed and enabled (on Ubuntu, a quick `sudo apt-get install php7.0-mcrypt` does the trick. Run `php -m | grep mcrypt` afterwards to verify that `mcrypt` is listed. If nothing returns - it's not installed, try again :( ).
