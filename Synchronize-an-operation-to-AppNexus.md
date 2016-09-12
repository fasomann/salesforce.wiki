

Feature
=======

To synchronize an `Operation` on AppNexus means to create an `Insertion order` from `operation` and `scenario`.

See the [schema operation synchronization](https://googledrive.com/host/0B5iwHwhBDwaTWjc5TVdKQ094Q0k/schema_synchro_operation.png).

Tools
=====

- API SAAS

The necessary entrypoints are `/operations`, `/scenarios` and `/operations/<id>/scenarios/<id>`.

- `x_tasks` table

The data in this table can be seen as requests to execute on AppNexus. These requests are processing by the daemon.

More details in https://docs.google.com/document/d/1bHslgTO569ivVQslyMRnP_gkxkTChP15HapEw3KRsL0/edit#heading=h.a9l3ttqrhf2o for the table `x_tasks` and https://docs.google.com/document/d/164AOOeRksGeIHaDgum4Bs1BGObyDPZCwUIYpBh_LDGw/edit#heading=h.xdxvqesqme3w for the type task `setInsertionOrder` .

- Deamon v1

The deamon listens to the entries of the `x_tasks` table. An entry with an `xtasks.type` `setInsertionOrder` is a request to add an `Insertion order` on AppNexus.

- Adapter

The adapter build a json task from the objects `operation` and `scenario` and inserts it in the table `x_tasks`.

- AppNexus sandbox for the tests

Process
=======

1. Create an `operation`
2. Create a `scenario` (if there are any scenarios)
3. Link the `operation` to a `scenario`
4. Update the `operation.status` to `active`

The synchronization starts in step 4 when this code is executing:
```
<?php

// app/controllers/OperationController.php


// code

public function updateOperation
{
// code

    $syncOperationAppnexus = new SynchronizationAppnexus($operation);
    $syncOperationAppnexus->synchronizeEntity();

// code

}
```

These classes [SynchronizationAbstract](https://github.com/tradelab/v2/blob/saas-intra/models/synchronization/SynchronizationAbstract.php) and [SynchronizationAppnexus](https://github.com/tradelab/v2/blob/saas-intra/models/synchronization/SynchronizationAppnexus.php) proceed to 
 - take the [operation adapter](https://github.com/tradelab/v2/blob/saas-intra/models/adapter/AdapterOperation.php), 
 - add the entries in the `x_tasks`, 
 - chain several actions with the daemon if necessary, 
 - set the status of the synchronization (`local`, `unsync`, `sync`, `syncing`)
 - get and save the response of AppNexus.

Tutorial
========

The goal is to set up of an AppNexus branding campaign for ALLIANZ (Tradelab id advertiser: 897) of acquisition type with these values:

|Operation |         |
| ---------- | -------
| name | test_NW_01 |
| timezone | Europe/Paris |
| tz_date_from | 2012-10-11 00:00:20 |
| tz_date_to | 2013-10-12 00:00:11 |
| budget_max | 999 |
| pacing_kind | even |
| imps_min | 100 |
| imps_max | 999 |

At first run this command to create an Operation:

```
curl --request POST \
  --url 'http://dev-intra-saas-api2.tradelab.fr/advertisers/897/operations' \
  --header 'content-type: application/x-www-form-urlencoded' \
  --header 'x-access-token: token' \
  --header 'x-ui: dashboardSaas' \
  --data 'name=test_NW_01&timezone=Europe%2FParis&tz_date_from=2012-10-11%2000%3A00%3A20&tz_date_to=2013-10-12%2000%3A00%3A11&budget_max=999&pacing_kind=even&imps_min=100&imps_max=900'
```

Next run this command to create a scenario of the type acquisition:

```
curl --request POST \
  --url 'http://dev-intra-saas-api2.tradelab.fr/advertisers/897/scenarios?rf=json_hash' \
  --header 'content-type: application/x-www-form-urlencoded' \
  --header 'x-access-token: token' \
  --header 'x-ui: dashboardSaas' \
  --data 'adv_id=897&name=scenario1&type=branding&display_type=video&abtest_ratio=100&daily_budget=999'
```

Then associate this scenario (id: 679) with the operation (id: 726):

```
curl --request POST \
  --url http://dev-intra-saas-api2.tradelab.fr/advertisers/897/scenarios/679/operations/726 \
  --header 'content-type: application/x-www-form-urlencoded' \
  --header 'x-access-token: token' \
  --header 'x-ui: dashboardSaas' \
  --data 'name=operation_NW_01&date_from=2015-11-18%2000%3A00%3A01&date_to=2015-11-26%2000%3A00%3A11&budget_max=99474&pacing_kind=even&cpm_min=0&cpm_max=0'
```

Now the operation is ready to be synchronize on AppNexus.
Therefor the operation status must be active, thus run this command:

```
curl --request PUT \
  --url http://dev-intra-saas-api2.tradelab.fr/advertisers/897/operations/726 \
  --header 'content-type: application/x-www-form-urlencoded' \
  --header 'x-access-token: token' \
  --header 'x-ui: dashboardClient' \
  --data status=active
```

This command creates an entry in the `x_tasks` table:

| task_id | usr_id | campaign_id | type | status | parent_id | async | task_json |
|---------|--------|-------------|------|--------|-----------|-------|-----------|
| 270862 | 897 | 0 | setInsertionOrder | 0 | 0 | 1 |  	{"advertiser_id":"45199","tradelab_adv_id":897,"insertion-order":{"name":"test_NW_01","timezone":"Europe\/Paris","currency":"EUR","state":"active","start_date":"2012-10-11 04:00:00","end_date":"2013-10-12 04:00:00","lifetime_budget":"2.00","enable_pacing":false,"line_items":[]},"daily_budget":999,"insertion-order_id":323663} |

Once the daemon has catched and processed this request, an insertion order is created. The status column will be set to 3/success.

A new entry is created in the `x_tasks_callback` table:

| callback_id | task_id | usr_id | created_id | started_utc | executed_utc | executions | status | action |
|-------------|---------|--------|------------|-------------|--------------|------------|--------|--------|
| 12 | 270862 | 897 | 2016-05-04 13:43:04 | 2016-05-04 13:43:07 | 2016-05-04 13:43:07 | 1 | success | setInsertionOrder |

A new entry is created in the `x_tasks_output` table:

| task_id | output |
|---------|--------|
| 270862 | 323663 |

A new entry is created in the ` operation_insertion_order` table:

| op_id | oi_id |
|-------|-------|
| 726 | 323663 |

Now we create a strategy of type generic:

```
curl --request POST \
  --url http://dev-intra-saas-api2.tradelab.fr/advertisers/897/scenarios/679/strategies \
  --header 'content-type: application/x-www-form-urlencoded' \
  --header 'x-access-token: token' \
  --header 'x-ui: dashboardSaas' \
  --data 'name=strategy_test_100_generic_other-phone-tablet&type=generic&device_type=%5B%22other%22%2C%20%22phone%22%2C%20%22tablet%22%5D&supply_type=%5B%22web%22%2C%22mobile_app%22%2C%20%22mobile_web%22%2C%20%22tablet_app%22%5D&format_creative=%5B%22iab%22%2C%20%22mobile_banner%22%2C%22mobile_interstitial%22%2C%20%22tablet_banner%22%5D&os=%5B%22Apple%20iOS%22%2C%22Android%22%5D&daily_budget=100&daily_budget_type=currency&brandsafety=50&daypart=%5B%7B%22day%22%3A%22monday%22%2C%22start_hour%22%3A15%2C%22end_hour%22%3A23%7D%2C%7B%22day%22%3A%22monday%22%2C%22start_hour%22%3A3%2C%22end_hour%22%3A14%7D%2C%7B%22day%22%3A%22sunday%22%2C%22start_hour%22%3A1%2C%22end_hour%22%3A7%7D%5D&country=%7B%22action%22%3A%22exclude%22%2C%22country%22%3A%5B%22AU%22%2C%22FR%22%5D%7D®ion=%7B%22action%22%3A%22include%22%2C%22region%22%3A%5B%22AD-02%22%2C%22AE-02%22%5D%7D'
```
The synchronization adapter inserts this entry into the x_tasks table:

| task_id | usr_id | campaign_id | type | status | parent_id | async | task_json |
|---------|--------|-------------|------|--------|-----------|-------|-----------|
| 271102 | 897 | 0 | editLineItem | status | 0 | 1 | {"adv_template":331722,"li_id_template":"1234139","adv":{"id":45199},"li":{"name":"strategy_test_100_generic_other-phone-tablet","oiid":284303,"isReta":false,"isFacebook":false,"type":"prospection","daily_budget":"100","enable_pacing":true,"state":"pending","revenue_type":"cost_plus_margin","revenue_value":0.64,"devices":["other devices","phone","tablet"],"supply_type_targets":["web","mobile_web","mobile_app"],"countries":[18,78],"regions":[1,9],"broker_fees":null,"pixels":[]}}|

The associated callback:

| callback_id | task_id | usr_id | created_id | started_utc | executed_utc | executions | status | action |
|-------------|---------|--------|------------|-------------|--------------|------------|--------|--------|
| 41 | 271102 | 897 | 2016-05-06 08:41:04 | 2016-05-04 13:43:07 | 2016-05-04 13:43:07 | 1 | success | createStrategyLineItem |

Then the daemon gets campaigns of the template:

| task_id | usr_id | campaign_id | type | status | parent_id | async | task_json |
|---------|--------|-------------|------|--------|-----------|-------|-----------|
| 271102 | 897 | 0 | getLineItemCampaigns | status | 0 | 1 | {"advertiser_id":331722,"line_item_id":"1234139"}|

The associated callback:

| callback_id | task_id | usr_id | created_id | started_utc | executed_utc | executions | status | action |
|-------------|---------|--------|------------|-------------|--------------|------------|--------|--------|
| 42 | 271102 | 897 | 2016-05-06 08:41:04 | 2016-05-04 13:43:07 | 2016-05-04 13:43:07 | 1 | success | getStrategyLineItemCampaigns |

For each campaign a new x_task of type `createCampaign` will be inserted:

| task_id | usr_id | campaign_id | type | status | parent_id | async | task_json |
|---------|--------|-------------|------|--------|-----------|-------|-----------|
| 271102 | 897 | 0 | createCampaign | status | 0 | 1 |{"adv_template":331722,"campaign_id_template":{"id":4501813,"profile_id":10586713},"adv":{"id":45199},"li":{"id":2970427,"oiid":284303},"tpl":{"name":"test_1","id":"1234139","format":"iab","type":"prospection","isReta":false,"isPerformance":false,"pixels":[{"id":202952,"roi_click_goal":1,"roi_view_goal":1.2,"state":"active"}]}}

The callback associated:

| callback_id | task_id | usr_id | created_id | started_utc | executed_utc | executions | status | action |
|-------------|---------|--------|------------|-------------|--------------|------------|--------|--------|
| 45 | 271102 | 897 | 2016-05-06 08:41:04 | 2016-05-04 13:43:07 | 2016-05-04 13:43:07 | 1 | success | createStrategyCampaign |

Go to the [console test of AppNexus](http://console-test.appnexus.com) to see the insertion order `test_NW_01` with the line `strategy_test_100_generic_other-phone-tablet` and the associated campaigns.

Update and synchronization of an Operation
------------------------------------------

The update of an operation creates an x_tasks of type `setInsertionOrder`. 


Deletion and synchronization of an Operation
---------------------------------------

The deletion of an operation creates an x_tasks of type `deleteInsertionOrder`. 

Documentation
------------------

- [Tâches](https://docs.google.com/document/d/1bHslgTO569ivVQslyMRnP_gkxkTChP15HapEw3KRsL0/edit)
- [Tâche setInsertionOrder](https://docs.google.com/document/d/164AOOeRksGeIHaDgum4Bs1BGObyDPZCwUIYpBh_LDGw/edit)
- [Tâche getInsertionOrder](https://docs.google.com/document/d/1STFGXX2fL7m9WK_EeD8yN4vFFgfnJeG4KO-BsUbr4gA/edit)

