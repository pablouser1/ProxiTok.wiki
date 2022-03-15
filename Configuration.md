# Configuration
This page will examplain all posible configs that can be applied to your Proxitok Instance

## APP_URL
URL where the root directory of the app is located (example: http://localhost:8000)

## LATTE_CACHE
Path to the template engine cache (example: /tmp/latte)
Leave commented for default (./cache/latte)

## API_FORCE_LEGACY
1 to force legacy mode for the TikTok Wrapper. More info [here](https://github.com/pablouser1/TikScraperPHP/blob/master/README.md#legacy-mode)

## API_SIGNER_URL
URL for remote signer. More info [here](https://github.com/pablouser1/TikScraperPHP/blob/master/README.md#standard-mode-recommended)

## API_BROWSER_URL
URL for chromedriver. More info [here](https://github.com/pablouser1/TikScraperPHP/blob/master/README.md#standard-mode-recommended)

## API_TEST_ENDPOINTS
1 to enable test endpoints (t.tiktok.com). May help bypassing VERIFY_CODE sometimes

## API_CACHE
Cache engine to use, values can be:
### redis
* REDIS_HOST=localhost (Host or path to unix socket)
* REDIS_PORT=6379 (Set to -1 to use unix socket)
* REDIS_PASSWORD=example (Leave commented for no password)

### json
#### API_CACHE_JSON
Path to Api's cache, leave commented for ./cache/api

## Proxy
Proxy Config, will be used to make TikTok requests, useful if having VERIFY_CODE issues

* PROXY_HOST=HOSTNAME
* PROXY_PORT=8080
* PROXY_USERNAME=USERNAME
* PROXY_PASSWORD=PASSWORD