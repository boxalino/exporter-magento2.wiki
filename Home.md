This package is used for the **data integration layer** on a Shopware6 setup.

For a full Real Time User Experience (RTUX) project, the following dependencies apply:
1. [framework layer](https://github.com/boxalino/rtux-magento2)
2. [exporter layer](https://github.com/boxalino/exporter-magento2)
3. [integration layer](https://github.com/boxalino/rtux-integration-magento2)

In order to have a Shopware6 Boxalino deployment, a full data synchronization is required in order to create the data index for the configured account.

## Prerequisites 

Before you are able to run the exporter commands, the following dependencies must be declared in your integration layer:
1. ProductComponentInterface (handles products data export logic)
2. OrderComponentInterface (handles customer data export logic)
3. CustomerComponentInterface (handles transactions data export logic)

