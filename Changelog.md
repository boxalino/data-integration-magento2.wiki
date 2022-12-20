#  1.5.1
### Logging
Added 3 new logging files (_must be enabled in the integration layer_):
 * only the top-level logs are registered:
 * * `Boxalino DI: Mview information: at the beginning of the sync`
 * * `Boxalino DI: Start ACCOUNT_MODE.doc_product_MODE_TM sync for ACCOUNT`
 * * `Boxalino DI: XX items found for ACCOUNT_MODE.doc_product_MODE_TM`
 * * (for delta) `Boxalino DI: upgrading ACCOUNT_MODE.doc_product_MODE_TM sync mode to F: COUNT is bigger than allowed THRESHOLD`
 * * `Boxalino DI: End of ACCOUNT_MODE.doc_product_MODE_TM sync for ACCOUNT`
 * * `Boxalino DI: Updating the mview version for boxalino_di:boxalino_di_delta_product from X to Y`
 * * `Boxalino DI: Clearing the boxalino_di:boxalino_di_delta_product  changelog for version older than Y`
 * (when test=true) info on SYNC REQUEST 
 * * the other logs for intermediary steps are available in the default file (boxalino-di.log)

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

