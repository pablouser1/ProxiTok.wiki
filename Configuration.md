# Active
| Key | Description | Options | Default | Example |
| :--: | :--: | :--: | :--: | :--: |
| APP_URL | URL where the root directory of the app is located | - | / | http://localhost:8000 |
| LATTE_CACHE | Path to the template engine cache | - | ./cache/latte | /tmp/latte |
| API_SIGNER (more info [here](https://github.com/pablouser1/TikScraperPHP#signing)) | Signing method to use | remote, browser | - | remote |
| API_SIGNER_URL | URL for signer | - | - | http://localhost:8080/signature |
| API_TEST_ENDPOINTS | Enable test endpoints (t.tiktok.com). May help bypassing captcha | 1, 0 | 0 | 1 |
| API_CACHE | Cache engine to use | redis, apcu, json | - | redis |

## Proxy
| Key | Description | Options | Example |
| :--: | :--: | :--: | :--: |
| PROXY_HOST | Proxy host and protocol to be used on requests to Tiktok | Valid protocols: http:// or https:// or socks4:// or socks5:// | http://EXAMPLE_IP |
| PROXY_PORT | Proxy port | - | 8080 |
| PROXY_USERNAME | Proxy username | - | username |
| PROXY_PASSWORD | Proxy password | - | password | 

## Redis cache
| Key | Example | Note |
| :--: | :--: | :--: |
| REDIS_HOST | localhost | Host or path to unix socket |
| REDIS_PORT | 6379 | Set to -1 to use unix socket |
| REDIS_PASSWORD | password | Leave commented for no password

## JSON cache
| Key | Example | Note |
| :--: | :--: | :--: |
| API_CACHE_JSON | /tmp/proxitok_redis | Leave commented for ./cache/api |

# Deprecated
These settings are still available but will be removed in the future

| Key | Description | Options | Default | Example |
| :--: | :--: | :--: | :--: | :--: |
| API_SIGNER_URL | URL for remote signer | - | - | http://localhost:8080/signature |
| API_BROWSER_URL | URL for chromedriver signer | - | - | http://localhost:4444 |