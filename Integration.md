**Up-to-date information on [M2 Data Integration confluence page](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/719978504/M2+Data+Integration+DI+Layer)**

As a practice, in order to keep integrations isolated ([API-context](https://github.com/boxalino/rtux-magento2) from [Data Integration-context](https://github.com/boxalino/data-integration-magento2)), we recommend to create a new plugin in your project vendor.

This will allow to:
1. add new property handlers for custom (product/order/user/voucher/user-generated) content
2. activate only the integration modes desired for the project
3. create custom data providers for the Data Integration schemas
4. handle crons, indexers and integration strategies 
