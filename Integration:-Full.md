## About

https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/690585601/Integration+Strategies#FULL-DATA-INTEGRATION

## Integration
This repository will provide the elements used for creating the console command & cron job.
This will facilitate dynamic configuration for your project and will provide the recommended plug-and-play flow.

### Console Command

The repository allows to trigger the DI process via a command line.
This is helpful when the project relies on server crons.

* `` php bin/magento boxalino:di:full:order ``
* `` php bin/magento boxalino:di:full:product ``
* `` php bin/magento boxalino:di:full:user ``

Optionally, you can configure different run-times for different accounts on your e-shop:

`` php bin/magento boxalino:di:full:product <account-name> ``
