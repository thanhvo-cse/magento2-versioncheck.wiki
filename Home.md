Welcome to the magento2-versioncheck wiki!

# Installation
```shell
composer require thanhvo-cse/magento2-versioncheck
bin/magento setup:upgrade
```

# Usage
* Add file version.txt at root folder
* Add query param versioncheck=1
* Example: http://magento.local/admin/admin/dashboard/index/key/af1b193bcf5b688f8cf308b5933e9a38cf058fb483e3de39221aca017e44f2e3/?versioncheck=1

![Screenshot 2024-06-25 at 21 38 56](https://github.com/thanhvo-cse/magento2-versioncheck/assets/28495119/a43ca2b9-0e28-4b2d-b54c-733c5006f2c8)


