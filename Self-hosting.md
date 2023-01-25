This article covers all methods and configurations available to host your own Proxitok instance

# Docker (Recommended)
You can clone this repo and use the Docker Compose file to get a ready to use instance with just one command.

Clone the repo with:
```bash
git clone https://github.com/pablouser1/ProxiTok
```

Then, run this command to build and run the instance:
```bash
APP_URL='https://example.com' docker-compose up
```

Replace https://example.com with the URL of your instance

Your instance will be available on http://localhost:8080

# Manual
## Requirements
* php >= 7.4
* mbstring and xml PHP extensions
* apcu (for smaller servers) or Redis (_heavily_ recommended for public instances)
* chromedriver or a signing service, more info [here](https://github.com/pablouser1/TikScraperPHP#signing)

Clone the repository and fetch the requiered external packages with:
```bash
composer install --no-dev # Remove no-dev flag if development
```

Copy the .env.example file to .env and modify it. More info [here](Configuration)

Then you can run it using for example the PHP Development Server with:
```bash
php -S localhost:8080
```

## Updating
Please remember running `composer install` after pulling the new changes. This will sync your dependencies with the new `composer.lock` file.

# Heroku
You may also use a ready-to-use Heroku deployment:

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://www.heroku.com/deploy/?template=https://github.com/pablouser1/ProxiTok)