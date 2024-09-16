# 4.0.0
## Details
1. Provides an update to logging flow: there is a file for each sync type (product, order, user, others). Additionally, there is a file for _product delta_, _product instant_ and _others delta_ (ex: user_generated_content, etc).

2. Updates to timeouts for LOADBYCHUNKURL call.

## Dependencies
Must use `boxalino/data-integration-doc-php:6.0.0` or newer.

## Integration Update (logger)
Due to logging flow update, make sure to migrate the di.xml changes from [this commit](https://github.com/boxalino/rtux-integration-magento2/commit/599e06180e71891ac2776c18a0fca07f85363297) : 
1. Remove the `logger` from `Boxalino\DataIntegration\Service\Document\Attribute\IntegrationPropertyHandlerAbstract`
2. Remove the `logger` from `Boxalino\DataIntegration\Service\Document\AttributeValue\IntegrationPropertyHandlerAbstract`
3. Add `<argument name="logger" xsi:type="object">Boxalino\DataIntegration\Logger\Full\Logger</argument>` to `Boxalino\DataIntegrationDoc\Service\Integration\ProductIntegrationHandlerInterface`
4. Add `<argument name="logger" xsi:type="object">Boxalino\DataIntegration\Logger\Delta\Logger</argument>` to `Boxalino\DataIntegrationDoc\Service\Integration\ProductDeltaIntegrationHandlerInterface`
5. Add `<argument name="logger" xsi:type="object">Boxalino\DataIntegration\Logger\Instant\Logger</argument>` to `Boxalino\DataIntegrationDoc\Service\Integration\ProductInstantIntegrationHandlerInterface`
6. Remove `logger` from `Boxalino\DataIntegration\Service\Document\Order\IntegrationPropertyHandlerAbstract`
7. Add `<argument name="logger" xsi:type="object">Boxalino\DataIntegration\Logger\Order\Logger</argument>` to `Boxalino\DataIntegrationDoc\Service\Integration\OrderIntegrationHandlerInterface`
8. Add `<argument name="logger" xsi:type="object">Boxalino\DataIntegration\Logger\Order\Logger</argument>` to `Boxalino\DataIntegrationDoc\Service\Integration\OrderDeltaIntegrationHandlerInterface`
9. Remove `logger` from `Boxalino\DataIntegration\Service\Document\User\IntegrationPropertyHandlerAbstract`
10. Add `<argument name="logger" xsi:type="object">Boxalino\DataIntegration\Logger\User\Logger</argument>` to `Boxalino\DataIntegrationDoc\Service\Integration\UserIntegrationHandlerInterface`
11. Add `<argument name="logger" xsi:type="object">Boxalino\DataIntegration\Logger\User\Logger</argument>` to `Boxalino\DataIntegrationDoc\Service\Integration\UserDeltaIntegrationHandlerInterface`
12. Remove `logger` from `Boxalino\DataIntegration\Service\Document\UserGeneratedContent\Review`
13. Remove `logger` from `Boxalino\DataIntegration\Service\Document\UserSelection\Wishlist`

# 3.0.0
## Details
Provides generic samples & structures for the client to be able to export content for doc_content, doc_user_generated_content & doc_user_selection. 

## Dependencies
Must use `boxalino/data-integration-doc-php:5.0.0` or newer.

## Backwards-Compatibility check
There have been changes for the product entity resource (as seen [here](https://github.com/boxalino/data-integration-magento2/commit/fc37ae8cd0b32d7e532bf47d7396fa55a0e2b94a#diff-b0d963dbcd7a3ef03a05934910ef6271155ceaf814520a038a32056b81d2277d)). 

If you have created your own resources, based of the plugin traits, take note of the change: `_getEntityByWebsiteIdSelect` >> `_getProductEntityByWebsiteIdSelect` and `getRelationEntityTypeSelect` >> `getProductRelationEntityTypeSelect` . The select SQLs have been migrated in the [ProductResourceTrait](https://github.com/boxalino/data-integration-magento2/blob/3.0.1/Model/ResourceModel/Document/Entity/ProductResourceTrait.php)

## Integration Update (to enable doc_X exports)
As an integrator, check the already available samples for [doc_user_selection (Wishlist export)](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/doc_user_selection.xml) & [doc_user_generated_content (Review export)](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/doc_user_generated_content.xml). 

In the integration layer, create the Model & Resource required for any other data-type exports.
In order to assist with further extensions:
1. use the Model [GenericDataProvider](https://github.com/boxalino/data-integration-magento2/blob/master/Model/DataProvider/Document/GenericDataProvider.php) 
2. use the Resource [GenericResourceProvider](https://github.com/boxalino/data-integration-magento2/blob/master/Model/ResourceModel/Document/GenericResourceProvider.php).

The generic service [GenericDocLineHandler](https://github.com/boxalino/data-integration-magento2/blob/master/Service/Document/GenericDocLineHandler.php) has been created as a virtual type (follow the sample xml).

> Note: the console commands are supported as `boxalino:di:full:user_selection`, `boxalino:di:full:user_generated_content`, `boxalino:di:full:content` and the respective `delta`.


# 2.1.0
## Dependencies
PHP 8.3 compatibility check.
Follow the [composer.json](https://github.com/boxalino/rtux-integration-magento2/blob/4.0.0/composer.json) from our Integration samples for further details. No other integration updates/changes.

#  2.0.0
## Dependencies
Upgrade to `boxalino/data-integration-doc-php:4.0.0` - memory improvement by not using [`object_get_vars`](https://bugs.php.net/bug.php?id=79392&edit=1) for dynamic generation of the data structure. 

### Integration Update
Remove the definition of `docHandlers` from the di.xml (as seen in [this commit](https://github.com/boxalino/rtux-integration-magento2/commit/a6766d6ba2638d542d9aa5fd81a304ff622e7b06))

## Configuration
The configuration path have been [updated from camelCase to snake_case](https://github.com/boxalino/data-integration-magento2/commit/6aaedaa4874c9a4900f0ea48355eefcf21ec1db8). The new keys are: `apiKey` -> `api_key`, `apiSecret` -> `api_secret`, `devIndex` -> `is_dev`, `isTest` -> `is_test`, `batchSize` -> `batch_size`. This change will allow to convert configuration paths to environment variable names.

#  1.5.1
## Logging
Added 3 new logging files (_must be enabled in the integration layer_):
 * only the top-level logs are registered:
   * `Boxalino DI: Mview information: at the beginning of the sync`
   * `Boxalino DI: Start ACCOUNT_MODE.doc_product_MODE_TM sync for ACCOUNT`
   * `Boxalino DI: XX items found for ACCOUNT_MODE.doc_product_MODE_TM`
   * (for delta) `Boxalino DI: upgrading ACCOUNT_MODE.doc_product_MODE_TM sync mode to F: COUNT is bigger than allowed THRESHOLD`
   * `Boxalino DI: End of ACCOUNT_MODE.doc_product_MODE_TM sync for ACCOUNT`
   * `Boxalino DI: Updating the mview version for boxalino_di:boxalino_di_delta_product from X to Y`
   * `Boxalino DI: Clearing the boxalino_di:boxalino_di_delta_product  changelog for version older than Y`
 * (when test=true) info on SYNC REQUEST 
   * the other logs for intermediary steps are available in the default file (boxalino-di.log)
### Integration Update
**Make the following updates to use isolated log file per sync mode**:
 1. full logger - `Boxalino\DataIntegration\Logger\Full\Logger` to be used for the following services in di.xml:
*  `ProductIntegrationHandlerInterface`
*  `OrderIntegrationHandlerInterface`
*  `UserIntegrationHandlerInterface`
 2. delta logger - `Boxalino\DataIntegration\Logger\Delta\Logger` to be used for the following services in di.xml:
*  `ProductDeltaIntegrationHandlerInterface`
*  `OrderDeltaIntegrationHandlerInterface`
*  `UserDeltaIntegrationHandlerInterface`
 3. instant logger - `Boxalino\DataIntegration\Logger\Instant\Logger` to be used for the following services in di.xml:
*  `ProductInstantIntegrationHandlerInterface`

## Delta-Full Conversion
`fullConversionThreshold` is of type number; must be set to a reasonable value for your project per latest limits discovery (>11k, <16k) [rtux-integration-magento2/di.xml at master · boxalino/rtux-integration-magento2](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di.xml#L187) 

the conversion happens here [data-integration-magento2/DiIntegrationThresholdTrait.php at master · boxalino/data-integration-magento2](https://github.com/boxalino/data-integration-magento2/blob/master/Service/Integration/DiIntegrationThresholdTrait.php#L43)

> This feature is included with the purpose of removing the _filter by ids in the database_ `IN (<ids>)`, thus optimizing the SQL performance. It is only valuable on integrations when there are more than 12-15k product updates for a delta.