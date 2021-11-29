## About

https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/690585601/Integration+Strategies#DELTA-DATA-INTEGRATION

## Integration
This repository will provide the elements used for creating the console command, mview and indexer definition.
This will facilitate dynamic configuration for your project and will provide the recommended plug-and-play flow.

**For a default Magento2 - DI integration it is sufficient to only update your Integration Layer di.xml**

### Before you continue
Decide how your project is supposed to handle delta syncs:
1. **With the use of a CLI command** : the conditional for export will rely on the updated_at/ created_at field from the entity talbes (customer, order, product) (ex: [for user](https://github.com/boxalino/data-integration-magento2/blob/1.2.0/Model/ResourceModel/Document/User/ModeIntegrator.php#L34), [for product](https://github.com/boxalino/data-integration-magento2/blob/1.2.0/Model/ResourceModel/Document/Product/ModeIntegrator.php#L32), [for order](https://github.com/boxalino/data-integration-magento2/blob/1.2.0/Model/ResourceModel/Document/Order/ModeIntegrator.php#L33))
2. **With the use of an indexer** : same conditional as on option #1
3. **With the use of the MVIEW indexer** : same conditional as on option #1 + the updated entity ids flagged in the designated MVIEW tables for entity



##### 1. Declare the delta document handlers
For example, in the case of the doc_product, the following doc_X files are available out of the box:
https://github.com/boxalino/rtux-integration-magento2/blob/3.1.0/etc/di_config/product_delta.xml

##### 2. Add the relevant definitions for your integration method
**Based on the chosen integration option, review the relevant content from the [di-config](https://github.com/boxalino/rtux-integration-magento2/tree/3.1.0/etc/di_config) folder**

###### 1. For cli-command only
Use the files <type>-delta.xml and <type>-command.xml, for each **type**: _product_,_order_,_user_

###### 2. For cli-command only
Use the files <type>-delta.xml and indexer-<type>.xml, for each **type**: _product_,_order_,_user_

###### 3. For MVIEW integration
Use the files <type>-delta.xml, indexer-<type>.xml, mview-<type>.xml, for each **type**: _product_,_order_,_user_

You can also create a crontab.xml for your cron needs.

##### 3. Review the di-delta full configurations
For example, in order to add the boxalino:di:delta:X command, the following must be added to your di.xml:
https://github.com/boxalino/rtux-integration-magento2/blob/3.1.0/etc/di_config/di-delta.xml

> The above content for product-delta.xml / indexer-product.xml / mview-product.xml **is, respectively, available for the orders and users data export**. Please review the available structures in the di_config folder of the latest available tags for the rtux-integration-magento2 guidelines repository https://github.com/boxalino/rtux-integration-magento2/tree/3.1.0/etc/di_config


### Console Command

The repository allows to trigger the DI process via a command line.
This is helpful when the project relies on server crons.

* `` php bin/magento boxalino:di:delta:order ``
* `` php bin/magento boxalino:di:delta:product ``
* `` php bin/magento boxalino:di:delta:user ``

Optionally, you can configure different run-times for different accounts on your e-shop:

`` php bin/magento boxalino:di:delta:product <account-name> ``
