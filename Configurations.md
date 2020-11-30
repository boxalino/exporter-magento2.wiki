The base exporter-magento2 repository will allow the integration layer to [access Boxalino-specific configurations](https://github.com/boxalino/rtux-magento2/blob/master/etc/di.xml#L69) via the required [BoxalinoRealTimeUserExperienceApi ConfigurationInterface](https://github.com/boxalino/rtux-magento2/blob/master/Helper/Api/Configuration.php).

In the Magento2 back-end, the configurations are in the Stores >> Configurations >> **Boxalino API tab** path.

#### Credentials tab
1. _Status_ : _enable_ the data exporter on the store views/websites that must run; _disable_ the exporter on the websites it is disabled; there is provided 1 Boxalino account per Magento2 Website.
2. _Boxalino account name , Boxalino password_
3. _Data index_ : the data index that the environment updates (production or development). It should match the dev/prod index configured in the API framework.

> Read more about [**the available Data Indexes**](https://github.com/boxalino/exporter-magento2/wiki/SOLR-data-indexes).

#### Products tab
1. _Additional tables_ : extra-tables from your Magento2 database that have to be used for additional logic on attributes
2. _Properties to include in export_
3. _Properties to exclude from export_
4. _Export product images URLs_ :  Export image and thumbnail image URLs (not required if standard usage of search and recommendations in Magento2, as Magento2 renders the images itself; is required if an active API newsletter integration exists on the account).
5. _Export product URLs_ : Export product URLs (not required if standard usage of search and recommendations in Magento, as Magento renders the URL itself).

#### Customers tab
The customers export is handled by the [CustomerExporterInterface](https://github.com/boxalino/exporter-magento2/blob/master/Service/Component/Customer.php) service. Different preference can be declared in your integration di.xml

1. _Status_ : if disabled, the customers.csv is not created;
2. _Additional tables_ : extra-tables from your Magento2 database that have to be used for additional logic on attributes
3. _Properties to include in export_
4. _Properties to exclude from export_

#### Transactions tab
The transactions export is handled by the [TransactionExporterInterface](https://github.com/boxalino/exporter-magento2/blob/master/Service/Component/Transaction.php) service. Different preference can be declared in your integration di.xml

1. _Status_ : if disabled, the transactions.csv is not created;
2. _Additional tables_ : extra-tables from your Magento2 database that have to be used for additional logic on attributes
3. _Properties to include in export_
4. _Properties to exclude from export_
5. _Mode_ : **use Full (historical) mode for a 1st data export**. Once there is a confirmation that the full transactions history is loaded in the client`s BigQuery dataset - _set to Incremental (last 30 days)_

#### Advanced tab
1. _Publish configuration changes automatically_ : this option is enabled by default; this is relevant in case there are new product attributes added as it will not stop the exporter.
2. _DI Response Wait Time_ (s) : by default it is set to 300(s) but this **must be updated per your projects needs**. It represents the time (seconds) for how long the connection to the DI (exporter endpoint) is open. Recommended values: 60 (for delta), 300 (for full).
3. _Local Temporary Archive Path_ : 	
If set, the exported archive will be temporary stored in that path; If empty, the archive will be created in the directory PHP stores temporary files by default. You can find out which one is it via sys_get_temp_dir()
