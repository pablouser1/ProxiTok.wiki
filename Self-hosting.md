# Self-hosting
This will cover all methods and configurations available to host your own Proxitok instance

## Docker
TODO

## Manual
### Requirements
* php >= 7.3
* Redis (recommended)
* chromedriver (necessary if running on Standard mode), more info [here](https://github.com/pablouser1/TikScraperPHP/blob/master/README.md)

Clone the repository and fetch the requiered external packages with:
```bash
composer install
```
Copy the .env.example file to .env and modify it. More info [here](Configuration)

Then you can run it using for example the PHP Development Server with:
```bash
php -S localhost:8080
```