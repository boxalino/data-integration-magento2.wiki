## About

https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/690585601/Integration+Strategies#INSTANT-DATA-INTEGRATION

## Integration
**Use tag "boxalino/data-integration-magento2":"~1.3.0"**

In Magento2, in order to use _instant updates_ - the MVIEW ("Update by Schedule" indexer mode) must be enabled.

For the purpose of extending available integration with the _instant_ functionality, only the di.xml is to be updated:
1. Decide which properties must be exported (ex: stock, visibility, status, etc) and enable the instant mode on the property handlers.
2. Identify the mview subscribers
3. Set a server cron to run the MVIEW CLI command

**For a default Magento2 - DI integration it is sufficient to only update your Integration Layer di.xml**

#### Notes on using the MVIEW indexer:
1. Magento2 flaggs the entity ids (product, order, user) that have suffered any changes based on the configured subscribers/listeners ([sample of an mview.xml](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/mview-product.xml))
2. All e-shop accounts are exported in a loop (because the entity ids are flagged globally)
3. The flow is: 
* reading all MVIEW backlog IDs [step #1](https://github.com/boxalino/data-integration-magento2/blob/1.3.0/Framework/Console/AbstractMviewDataIntegration.php#L74)
* logging identified information (IDs and affected IDs - example children or parents of products), 
* exporting the affected IDs [step #3](https://github.com/boxalino/data-integration-magento2/blob/1.3.0/Framework/Console/AbstractMviewDataIntegration.php#L76)
* after a succesfull export for all accounts - the mview version ID is updated, the mview table is cleared [step#4](https://github.com/boxalino/data-integration-magento2/blob/1.3.0/Framework/Console/AbstractMviewDataIntegration.php#L80)

!! **The required configurations for enabling INSTANT mode are summed up in [di-instant.xml](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di-instant.xml)**

### 1. Declare the service for the instant service 
https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di-instant.xml#L3

#### 1.a Review the desired _timeout_ for the request
By default, setting it to 10sec - it should be sufficient [sample](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di-instant.xml#L11)

### 2. Decide the properties to be exported & enable the `instantMode` on the property handlers
`<type name="Boxalino\DataIntegration\Service\Document\Product\Attribute\Status">
        <arguments>
            <argument name="instantMode" xsi:type="boolean">true</argument>
        </arguments>
    </type>`
(as seen [here](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di-instant.xml#L15))

### 3. Add the _instant_ indexer to indexer.xml
https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/indexer-product.xml#L8

### 4. Add the _instant_ view to your mview.xml
https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/mview-product.xml#L24

### 5. Update the indexer mode to "Update by Schedule"
`php bin/magento indexer:set-mode schedule boxalino_di_instant_product`

### 6. Configure the CLI command elements 
1. [the MVIEW ID on the CLI service](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di-instant.xml#L32)
2. [the MVIEW ID RESOURCE for MVIEW service](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di-instant.xml#L38)
3. [Add the CLI command to list of available commands](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di-instant.xml#L46)

### 7. Update the DI configurations
https://github.com/boxalino/data-integration-magento2/wiki/Configurations#instant-update-configuration

####


If you`re using MVIEW for both DELTA & INSTANT, the final di.xml will looks similar to [di-mview.xml](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di-mview.xml)