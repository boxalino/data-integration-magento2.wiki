As a practice, in order to keep integrations isolated ([API-context](https://github.com/boxalino/rtux-magento2) from [Data Integration-context](https://github.com/boxalino/data-integration-magento2)), we recommend to create a new plugin in your project vendor.

This will allow to:
1. add new property handlers for custom (product/order/user/voucher/user-generated) content
2. activate only the integration modes desired for the project
3. create custom data providers for the Data Integration schemas
4. handle crons, indexers and integration strategies 

**In your data-integration (boxalino-di) plugin, add the desired configurations to your project di.xml.**

> Sample configurations are available on tag 3.0.0 from the [rtux-integration-magento2 library](https://github.com/boxalino/rtux-integration-magento2/tree/master/etc/di_config)

1. For adding attribute definitions, review https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/doc_attribute.xml
2. For exporting the attribute values (multiselect, options, etc) and more, check https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/doc_attribute_value.xml
3. For declaring the product content property handlers and data providers - https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/doc_product.xml

For further requirements on running FULL data syncs, review [Integration:Full page](https://github.com/boxalino/data-integration-magento2/wiki/Integration:-Full)

For further requirements on running DELTA data syncs, review [Integration:Delta page]
(https://github.com/boxalino/data-integration-magento2/wiki/Integration:-Delta)

> A sample preview for a complete integration of the default configurations will look like [di.xml](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di.xml) or [di-mview.xml](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/di_config/di-mview.xml)