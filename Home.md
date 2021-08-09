This package is used for the **data integration layer** on a Magento2 setup.
This repository is the base to migrate the **Data Exporter Layer** to **Data Integration Layer**.

For a full Real Time User Experience (RTUX) project, the following dependencies apply:
1. [framework layer](https://github.com/boxalino/rtux-magento2)
2. [data integration layer](https://github.com/boxalino/data-integration-magento2)
3. [integration layer](https://github.com/boxalino/rtux-integration-magento2)

**It is required a FULL DATA SYNCHRONIZATION in order to create the data index for the configured Boxalino Account.**

### About the Data Integration Strategies
To get familiar with integration options, please review the Confluence documentation 
https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/690585601/Integration+Strategies

#### About the Data Integration Data Structure
The proposed Data Integration strategy will follow the required schemas documented in the public documentation: https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/252280881/Data+Structure

Per already familiar Boxalino integration strategy, the integration is client-driven - part of the client`s Integration Layer plugin, as described: https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/719978504/M2+Data+Integration+DI+Layer

## Prerequisites
1. Disable and remove the Data Exporter layer.
> The migration from the **Data Exporter Layer** ([exporter-magento2](https://github.com/boxalino/exporter-magento2)) must be done all-at-once, at least for the **delta** and **full** integrations.
2. rtux-magento2 tag 3.0.0 or newer
3. Follow the [service integration guidelines](https://github.com/boxalino/data-integration-magento2/wiki/Setup#4-integrate-the-services)

