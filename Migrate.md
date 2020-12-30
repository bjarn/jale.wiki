# Migrate from...

Currently using Laravel Valet or WeProvide's Valet+ fork? Follow the steps below to prepare your machine to use Jale.

## Valet
Removing Valet takes only a few steps. We use the same binaries as Valet but since we want a clean installation to prevent issues with conflicting configurations, we still remove them, except for MySQL. In order to preserve your databases. But it is *important* to select the same MySQL version in the Jale installation. Otherwise your databases might get corrupted.

```
valet uninstall --force
composer global remove laravel/valet
sudo rm /usr/local/bin/valet
rm -r ~/.valet

brew uninstall dnsmasq
brew uninstall nginx

# You only have to uninstall PHP versions you actually installed.
brew uninstall php@7.1
brew uninstall php@7.2
brew uninstall php@7.3
brew uninstall php@7.4
brew uninstall php

sudo rm -rf /usr/local/Cellar/dnsmasq
sudo rm -rf /usr/local/Cellar/nginx
sudo rm -rf /usr/local/Cellar/php*
sudo rm -rf /etc/resolver/test
```

And you're done! Install Jale by following the [Getting Started](https://github.com/bjarn/jale/wiki/Getting-started) guide.

## Valet+
// Coming soon.