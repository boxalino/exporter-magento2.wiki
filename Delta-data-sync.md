During a delta data synchronization, the product properties get updated (stock, visibility, status, etc).
This will not add new products to the data index.

The Boxalino Delta Exporter can be executed as often **as every 25 min**. 
Beware, there should be **no delta exports for the 2 hours after a full data export**.

### MVIEW Integration
For the MVIEW integration, set the Magento Indexer mode to **"Update by Schedule"**.
Create a [crontab.xml](https://github.com/boxalino/rtux-integration-magento2/blob/master/etc/crontab.xml) in your project with the required time-frame:

```
<group id="default">
  <job name="boxalino_exporter_delta" instance="Boxalino\Exporter\Model\Indexer\Delta" method="execute">
      <schedule>*/30 7-23 * * *</schedule>
  </job>
</group>
```

### CLI Integration

When using a server cronjob for the delta, the export logic will rely on the catalog_product_entity.updated_at field to identify latest changes in the products.

`php bin/magento indexer:reindex boxalino_exporter_delta`

