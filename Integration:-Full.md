## About

https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/690585601/Integration+Strategies#FULL-DATA-INTEGRATION


> A sample preview for a complete integration of the default configurations will look like [di.xml](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di.xml) or [di-mview.xml](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di-mview.xml)

In the bellow steps, each of the added service and sections is reviewed :) 

## Integration
This repository will provide the elements used for creating the console command.
This will facilitate dynamic configuration for your project and will provide the recommended plug-and-play flow.

**For a default Magento2 - DI integration it is sufficient to only update your Integration Layer di.xml**

##### 1. Add property handlers to the document handlers
For example, in the case of the doc_product, the following properties are available out of the box:
https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/doc_product.xml

* Make sure to declare the `brand` property [here](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/doc_product.xml#L47)
* Make sure to configure the `images` export [here](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/doc_product.xml#L55)
* Make sure to configure the `media images` export [here](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/doc_product.xml#L62)

**Since the integration is done in your own integration layer, you can customize each property handler and data provider autonomously of available guidelines.**

##### 2. Declare which documents are loaded for a given integration mode
For example, in the case of the product-full integration, the following documents are needed:
https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/product-full.xml

Each of the _docHandlers_ defined on the _ProductIntegrationHandlerInterface_ will export in the given order the content required for the processing of the data index.

##### 3. Declare a CLI command
Due to the dependency to data-integration-doc-php library, there are pre-included structures that are compatible with every integration mode and needs.

###### a) CLI Command Integration
For example, in order to add the `boxalino:di:full:product` command, the following must be added to your di.xml:
https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/product-command.xml

###### a) MVIEW CLI Command Integration
We recommend to use the MVIEW CLI command if/when your delta integration is:
a) using the MVIEW indexer
b) the crontab to clear changelog is not integrated

For example, in order to add the `boxalino:di:full:mview:product` command, the following must be added to your di.xml:
https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di-full-mview.xml


> The above content for doc_product / product-full / product-command **is, respectively, available for the orders and users data export**. Please review the available structures in the di_config folder of the latest available tags for the rtux-integration-magento2 guidelines repository https://github.com/boxalino/rtux-integration-magento2/tree/master/etc/di_config


### Console Command

The repository allows to trigger the DI process via a command line.
This is helpful when the project relies on server crons.

* `` php bin/magento boxalino:di:full:order ``
* `` php bin/magento boxalino:di:full:product ``
* `` php bin/magento boxalino:di:full:user ``

Optionally, you can configure different run-times for different accounts on your e-shop:

`` php bin/magento boxalino:di:full:product <account-name> ``

## Exporting product data in chunk
When there are no complicated relationships between products (ex: configurable items with many children, grouped products and other relations available in catalog_product_relation and catalog_product_super_X) - the batch can be enabled.

In order to achieve this, it is required to update preference for the **DocProductHandlerInterface service**.

> NOTE: review the di.xml from this repository to identify what definitions are currently set. The shared snippet might not be up-to-date.
```
<preference for="Boxalino\DataIntegrationDoc\Service\Integration\Doc\DocProductHandlerInterface" type="<YOUR-INTEGRATION-LAYER-NAMESPACE>\Service\Document\Product\DocHandler"/>
    <type name="<YOUR-INTEGRATION-LAYER-NAMESPACE>\Service\Document\Product\DocHandler">
        <arguments>
            <argument name="logger" xsi:type="object">Boxalino\DataIntegration\Logger\Logger</argument>
        </arguments>
    </type>
```

In the created `Product\DocHandler` file, you should rewrite the `useChunk` function.
```
<?php declare(strict_types=1);
namespace <YOUR-INTEGRATION-LAYER-NAMESPACE>\Service\Document\Product;

use Boxalino\DataIntegration\Service\Document\Product\DocHandler as OriginalDocHandler;

class DocHandler extends OriginalDocHandler 
{

    /**
    * Rewritten to export product data in chunks
    * The chunk size is configured in boxalino_di/di_config/batch_size (same used for product/order/users)
    *
    * @return bool
    */
    public function chunk() : bool
    {
        return true;
    }


}
```