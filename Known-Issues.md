## 2.0.0-beta.1-1

* **Silencing is not working without an explicitly built-in filter**
  * https://github.com/sensu/sensu-go/issues/1449
  * Will be handled via documentation

* **OpenTSDB transformer doesn’t trim trailing whitespace**
  * https://github.com/sensu/sensu-go/pull/1458

* **Timezones are not properly handled when creating a silenced entry**
  * https://github.com/sensu/sensu-go/issues/1448 

* **Keepalives are not handled**
  * Related: https://github.com/sensu/sensu-go/issues/1160

* **Silenced events that are filtered are not logged**

* **Keepalive fields**
  * https://github.com/sensu/sensu-go/issues/1440

* **Metrics with zero-values are not displayed correctly**
  * https://github.com/sensu/sensu-go/issues/1460

* **Cannot update entity through sensuctl**
  * https://github.com/sensu/sensu-go/issues/1461 

* **Statsd documentation features an incorrect example**
  * https://github.com/sensu/sensu-docs/issues/406

* **Round-robin checks cannot be created via sensuctl check create**
  * https://github.com/sensu/sensu-go/issues/1465

* **Cannot create proxy entities via sensuctl / API**
  * https://github.com/sensu/sensu-go/issues/1468

* **An updated Asset SHA can fail to display**
  * https://github.com/sensu/sensu-go/issues/1467

* **splay_coverage should not be mandatory (default of 90) when using `sensuctl check set-proxy-requests`**
  * https://github.com/sensu/sensu-go/issues/1470

* **Proxy check request splays do not work**
  * https://github.com/sensu/sensu-go/issues/1471

* **Metrics using a handler with not_silenced filter will crash the backend**
  * https://github.com/sensu/sensu-go/issues/1472

* **Using an invalid statsd metrics host does not report an error**
  * https://github.com/sensu/sensu-go/issues/1473