> If your project has the [Data Exporter Layer](https://github.com/boxalino/exporter-magento2) integrated, **it must be disabled or un-installed**.

In the Magento2 back-end, the configurations are in the Stores >> Configurations >> **Boxalino Data Integration tab** path.

>The configurations must be set for every Website / StoreView individually. Please do not activate the DI processes globally.

#### Credentials section
Boxalino Account Name, ApiKey and the ApiSecret are provided by Boxalino on your account kick-off.
   * _Status_ : must be activated on the Website that use the new DI strategy.
   * _Boxalino Account_ is provided by Boxalino on your account kick-off.
   * _API KEY / Secret_ use the [API credentials with the admin role](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/713785345/API+Credentials#Roles) (found in Intelligence Admin)
   * When **"_Use Development Data Index_"** (_dev flag_) is enabled, the exporter will update the [dev data index](https://github.com/boxalino/exporter-magento2/wiki/SOLR-data-indexes). 

> Keep in mind: The development data index access uses different ApiKey/ApiSecret/JS API Key credentials. Please use the credentials (dev=true or dev=false) as they have been provided.

   * _Test mode_, when enabled, will log the content of the export in a <root>/var/log/boxalino-di-**env**.log file
   * Orders and Customers export the data based on the configured _Data Integration Batch Size_. The purpose is to minimize the load on your server (so content will get exported in batches of the configured size). Set a higher value (100000) if you do not need the batch export.

> The products are not exported in batches/chunks because of the product nesting. If at the level of the project is identified that nesting is not an issue (`catalog_product_relation` and `catalog_product_super_X`), the batch can be enabled by updating the injected service with [`useChunk: true`](https://github.com/boxalino/data-integration-magento2/blob/master/Service/Document/Product/DocHandler.php#L392)

#### Full Data Integration Configuration
   * _Product_ will control the full product data sync, if it has been integrated.
   * _Customer_ will control the full user data sync, if it has been integrated.
   * _Orders_ will control the full order data sync, if it has been integrated.
   * _Dispatch Request Mode_ (disabled by default) must be enabled only when Boxalino confirms the BQ processing takes over 40-50min for the given account
   * _Boxalino Endpoint_ is the public service to which the full data syncs requests are made. [Please review the public Boxalino documentation](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/394559761/Sync+Request#Request-Definition)

#### Delta Integration Configuration
   * _Product_ will control the delta product data sync, if it has been integrated.
   * _Customer_ will control the delta user data sync, if it has been integrated.
   * _Orders_ will control the delta order data sync, if it has been integrated.
   * _Boxalino Endpoint_ is the public service to which the delta data syncs requests are made. [Please review the public Boxalino documentation](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/394559761/Sync+Request#Request-Definition)
   * _Outsource_ will allow your delta to re-use latest available content for doc_attribute, doc_attribute_value & doc_language in between delta syncs

> **Enabling the _outsource_ mode is only recommended on environments that have regular full data exports.**

> Full & Delta data integration processes can be handled with the use of CLI commands. Please review the wiki pages in regards to Integrations.

#### Instant Update Configuration
   * _Product_ will control the instant product data sync, if it has been integrated.
   * _Customer_ will control the instant user data sync, if it has been integrated.
   * _Orders_ will control the instant order data sync, if it has been integrated.
   * _Boxalino Endpoint_ is the public service to which the full data syncs requests are made. [Please review the public Boxalino documentation](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/394559761/Sync+Request#Request-Definition)

> The instant is only integrated via Magento2 MVIEW functionality. Please review the wiki pages in regards to Integrations.