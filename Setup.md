This repository is the connector to Boxalino`s GCP Data Integration process. 
It will provide document & attribute handler services suited for a Magento2 environment.

Use the **Integration Guidelines** to integrate the default services or to customize data providers.

> The use of the Data Integration Layer requires to use the samples & guidelines following **tag 3.0.0** of the Integration Layer Guidelines https://github.com/boxalino/rtux-integration-magento2/tree/3.0.0. This will, respectively, update the Framework Layer (rtux-magento2) to version 3.0.0


## Difference between Data Integration and Data Exporter Layer
The data integration layer will transform your e-shop data in the [Boxalino Data Structures](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/252280881/Data+Structure). 
> Read more about the new structure on the public documentation https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/252149803/Data+Integration

In the Data Exporter Layer, the exported product attributes had a prefix of **"products_"**. 
This prefix is no longer applied for the new Data Integration (DI) strategy.

_Due to this, the Integration Layer elements must be updated if you are changing your data synchronization strategy from the Data Exporter Layer to the Data Integration Layer._