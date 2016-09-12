

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/operations/{operationId}

### Description

Update some fields of an operation for the currently logged user. Also updates the utc_update_date field automatically.

Only Account Saas can use this service.

### Method

PUT

### Headers

X-Access-Token

X-UI

### Query string parameters

* rf = json_array|json_hash (default to json_array)

  Flavor for response formatting (rf = response format)

### Parameters

 * `name` = string (default to previous value)

    The name of the operation.

***

 * `timezone` = string with the format defined in the table Timezone. (default to previous value)

    The timezone date of the operation.

***

 * `tz_date_from` = datetime, the datetime must have the format yyyy-mm-dd hh:mm:ss (default to previous value)

    The start date of the operation.

***

 * `tz_date_to` = datetime, the datetime must have the format yyyy-mm-dd hh:mm:ss (default to previous value)

    The end date of the operation.

***

 * `budget_max` = integer (default to previous value)

    The maximum budget of the operation.

***

 * `pacing_kind` = string, value: "even"|"day" (default to previous value)

    The kind of pacing the operation.

***

 * `cpm_min` = integer (default to previous value)

    The minimum cpm of the operation. This value can be null if the imps_min is defined.

***

 * `cpm_max` = integer (default to previous value)

    The maximum cpm of the operation. This value can be null if the imps_max is defined.

***

 * `imps_min` = integer (default to previous value)

    The minimum impressions of the operation. This value can be null if the cpm_min is defined.

***

 * `imps_max` = integer (default to previous value)

    The maximum impressions of the operation. This value can be null if the cpm_max is defined.

***

 * `status` = string, value: "pending"|"active"|"inactive"|"paused" (default to previous value).

    The status of the operation.

***

 * `sync_status` = string, value: "unsync"|"sync"|"syncing" (default to previous value)

### HTTP error codes

 * 400: If the operation is not linked to the advertiser.
 * 400: Invalid parameter provided.
 * 403: The currently logged user cannot access the service or does not have the rights to update the operation.
 * 404: The advertiser or the operation does not exist and cannot be updated.
 * 500: Error with database access or other internal issue.

### Example

* **Execution**

```bash
curl -X PUT -H "X-UI: dashboardSaas" -H "X-Access-Token: <token>" "adv_id=89725152&scn_id=651651&name=operation1&timezone=Europe%2FParis&tz_date_from=2016-10-11+00%3A00%3A20&tz_date_to=2016-10-12+00%3A00%3A11&budget_max=99474&pacing_kind=even&cpm_min=0&cpm_max=12" 'http://api2.tradelab.fr/advertisers/897/operations'
```

* **Response (rf=json_array)**

```json
{
  "advertisers": {
    "897": {
      "operations": [
        {
          "op_id": 72,
          "utc_created_at": "2015-12-03T08:43:21Z",
          "utc_updated_at": "2015-12-03T08:43:21Z",
          "adv_id": 897,
          "scn_id": null,
          "name": "operation1",
          "timezone": "Europe/Paris",
          "tz_date_from": "2016-10-11T00:00:20Z",
          "tz_date_to": "2016-10-12T00:00:11Z",
          "budget_max": 99474,
          "pacing_kind": "even",
          "cpm_min": 0,
          "cpm_max": 12,
          "imps_min": null,
          "imps_max": null,
          "status": "pending",
          "sync_status": null
        }
      ]
    }
  }
}
```

* **Execution (rf=json_hash)**

```bash 
curl -X PUT -H "X-UI: dashboardSaas" -H "X-Access-Token: <token>" "adv_id=89725152&scn_id=651651&name=operation1&timezone=Europe%2FParis&tz_date_from=2016-10-11+00%3A00%3A20&tz_date_to=2016-10-12+00%3A00%3A11&budget_max=99474&pacing_kind=even&cpm_min=0&cpm_max=12" 'http://api2.tradelab.fr/advertisers/897/operations?rf=json_hash'
```

* **Response (rf=json_hash)**

```json
{
  "advertisers": {
    "897": {
      "operations": {
        "74": {
          "op_id": 74,
          "utc_created_at": "2015-12-03T08:53:01Z",
          "utc_updated_at": "2015-12-03T08:53:01Z",
          "adv_id": 897,
          "scn_id": null,
          "name": "operation1",
          "timezone": "Europe/Paris",
          "tz_date_from": "2016-10-11T00:00:20Z",
          "tz_date_to": "2016-10-12T00:00:11Z",
          "budget_max": 99474,
          "pacing_kind": "even",
          "cpm_min": 0,
          "cpm_max": 12,
          "imps_min": null,
          "imps_max": null,
          "status": "pending",
          "sync_status": null
        }
      }
    }
  }
}
```

