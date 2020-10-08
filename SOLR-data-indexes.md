With the use of Boxalino, there are the following data indexes available:
1. production
2. development

This is decided based on the active configuration for the Sales Channel.

A few restrictions apply:
1. there should be **no configuration differences** between data indexes (ex: same fields definitions)
2. the production data index has **priority** over the development data index. This means that the exporter must be configured at different times if both indexes are active on the account.