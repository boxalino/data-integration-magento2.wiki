## About

https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/690585601/Integration+Strategies#DELTA-DATA-INTEGRATION

## Integration
This repository will provide the elements used for creating the console command, mview and indexer definition.
This will facilitate dynamic configuration for your project and will provide the recommended plug-and-play flow.

**For a default Magento2 - DI integration it is sufficient to only update your Integration Layer di.xml**

##### 1. Add property handlers to the document handlers
For example, in the case of the doc_product, the following properties are available out of the box:
https://github.com/boxalino/rtux-integration-magento2/blob/3.0.0/etc/di_config/product_delta.xml

**Since the integration is done in your own integration layer, you can customize each property handler and data provider autonomously of available guidelines.**

##### 2. Declare which documents are loaded for a given integration mode
For example, in the case of the product-full integration, the following documents are needed:
https://github.com/boxalino/rtux-integration-magento2/blob/3.0.0/etc/di_config/di-delta.xml

Each of the _docHandlers_ defined on the _ProductIntegrationHandlerInterface_ will export in the given order the content required for the processing of the data index.

##### 3. Declare a CLI command
Due to the dependency to data-integration-doc-php library, there are pre-included structures that are compatible with every integration mode and needs.

For example, in order to add the boxalino:di:product:full command, the following must be added to your di.xml:
https://github.com/boxalino/rtux-integration-magento2/blob/3.0.0/etc/di_config/product-command.xml

> The above content for doc_product / product-full / product-command **is, respectively, available for the orders and users data export**. Please review the available structures in the di_config folder of the latest available tags for the rtux-integration-magento2 guidelines repository https://github.com/boxalino/rtux-integration-magento2/tree/3.0.0/etc/di_config


### Console Command

The repository allows to trigger the DI process via a command line.
This is helpful when the project relies on server crons.

* `` php bin/magento boxalino:di:full:order ``
* `` php bin/magento boxalino:di:full:product ``
* `` php bin/magento boxalino:di:full:user ``

Optionally, you can configure different run-times for different accounts on your e-shop:

`` php bin/magento boxalino:di:full:product <account-name> ``
