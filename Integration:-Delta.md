## About

https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/690585601/Integration+Strategies#DELTA-DATA-INTEGRATION

> A sample preview for a complete integration of the default configurations will look like [di.xml](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di.xml) or [di-mview.xml](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di-mview.xml)

In the bellow steps, each of the added service and sections is reviewed :) 

## Integration
This repository will provide the elements used for creating the console command, mview and indexer definition.
This will facilitate dynamic configuration for your project and will provide the recommended plug-and-play flow.

**For a default Magento2 - DI integration it is sufficient to only update your Integration Layer di.xml**


***
#### Before you continue
Decide how your project is supposed to handle delta syncs:
1. **With the use of a CLI command** : the conditional for export will rely on the updated_at/ created_at field from the entity tables (customer, order, product) (ex: [for user](https://github.com/boxalino/data-integration-magento2/blob/1.2.0/Model/ResourceModel/Document/User/ModeIntegrator.php#L34), [for product](https://github.com/boxalino/data-integration-magento2/blob/1.2.0/Model/ResourceModel/Document/Product/ModeIntegrator.php#L32), [for order](https://github.com/boxalino/data-integration-magento2/blob/1.2.0/Model/ResourceModel/Document/Order/ModeIntegrator.php#L33))
2. **With the use of an indexer** : same conditional as on option #1 (scheduled via cron)
3. **With the use of the MVIEW indexer** : updates the flagged entity IDs in the designated MVIEW tables (scheduled via cron) 
4. **With the use of the MVIEW CLI command** : updates the flagged IDs in the designated MVIEW tables

#### Notes on using the MVIEW indexer:
1. The indexer mode must be set to mode `scheduler` (ex: `php bin/magento indexer:set-mode schedule boxalino_di_delta_product`)
2. Magento2 flaggs the entity ids (product, order, user) that have suffered any changes based on the configured subscribers/listeners in mview.xml ([sample of an mview.xml](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/mview-product.xml))
3. All e-shop accounts are exported in a loop (because the entity ids are flagged globally)
4. The flow is: 
* reading all MVIEW backlog IDs [step #1](https://github.com/boxalino/data-integration-magento2/blob/1.3.0/Framework/Console/AbstractMviewDataIntegration.php#L74)
* logging identified information (IDs and affected IDs - example children or parents of products), 
* exporting the affected IDs [step #3](https://github.com/boxalino/data-integration-magento2/blob/1.3.0/Framework/Console/AbstractMviewDataIntegration.php#L76)
* after a succesfull export for all accounts - the mview version ID is updated, the mview table is cleared [step#4](https://github.com/boxalino/data-integration-magento2/blob/1.3.0/Framework/Console/AbstractMviewDataIntegration.php#L80)

#### Notes on using the CLI commands
* Make sure there are server crons triggering the data syncs


***


### 1. Declare the delta document handlers
For example, in the case of the doc_product, the following doc_**X** files are available out of the box:
https://github.com/boxalino/rtux-integration-magento2/blob/3.1.2/etc/di_config/product-delta.xml
(same for order-delta.xml & user-delta.xml)

##### *Review the desired _timeout_ for the SYNC request*
For example, if your setup exports multiple accounts in a sequence - set a lower value as to not wait for the _success response from the endpoint_

### 2. Add the relevant definitions for your integration method
**Based on the chosen integration option, review the relevant content from the [di-config](https://github.com/boxalino/rtux-integration-magento2/tree/3.1.2/etc/di_config) folder**

##### 1. For cli-command only
Use the files `<type>-delta.xml` and `<type>-command.xml`, for each **<type>**: _product_,_order_,_user_

##### 2. For indexer only
Use the files `<type>-delta.xml` and `indexer-<type>.xml`, `crontab-indexer.xml` for each **<type>**: _product_,_order_,_user_

##### 3. For MVIEW integration
Use the files `<type>-delta.xml`, `indexer-<type>.xml`, `mview-<type>.xml`, `crontab-mview.xml` for each **<type>**: _product_,_order_,_user_

##### 4. For MVIEW CLI integration
Use the files `<type>-delta.xml`, `indexer-<type>.xml`, `mview-<type>.xml`, `di-delta-mview.xml` for each **<type>**: _product_,_order_,_user_

### 3. Review the di-delta full configurations
If you add the bellow services definitions to your di.xml, the delta CLI commands will be available for all content types:
https://github.com/boxalino/rtux-integration-magento2/blob/3.1.2/etc/di_config/di-delta.xml


#### Console Command

The repository allows to trigger the DI process via a command line.
This is helpful when the project relies on server crons.

* `` php bin/magento boxalino:di:delta:order `` or `` php bin/magento boxalino:di:delta:mview:order ``
* `` php bin/magento boxalino:di:delta:product `` or `` php bin/magento boxalino:di:delta:mview:product ``
* `` php bin/magento boxalino:di:delta:user `` or `` php bin/magento boxalino:di:delta:mview:user ``

Optionally, you can configure different run-times for different accounts on your e-shop:

`` php bin/magento boxalino:di:delta:product <account-name> ``

**The MVIEW CLI command does not accept input parameters: the flagged MVIEW ids are deleted at the end of the export.**
