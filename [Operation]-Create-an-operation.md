

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/operations

### Description

Create an operation for an advertiser.

Only Account Saas can use this service.

### Method

POST

### Headers

X-Access-Token

X-UI

### Query string parameters

* rf = json_array|json_hash (default to json_array)

  Flavor for response formatting (rf = response format)

### Parameters

 * `name` = string (required)

    The name of the operation.

***

 * `timezone` = string - to list the allowed values, see https://github.com/fasomann/salesforce/wiki/%5BTimezones%5D-List-timezones 

    The timezone date of the operation.

***

 * `tz_date_from` = datetime, the datetime must have the format yyyy-mm-dd hh:mm:ss (required)

    The start date of the operation. The start date must be greater than the current date. The timezone is defined in the field `timezone`.

***

 * `tz_date_to` = datetime, the datetime must have the format yyyy-mm-dd hh:mm:ss s (required)

    The end date of the operation. The end date must be greater than the start date (`date_from`). The timezone is defined in the field `timezone`.

***

 * `budget_max` = float (required)

    The maximum budget of the operation. It mustn't be less than 0.

***

 * `pacing_kind` = string, value: "even"|"day" (required)

    The kind of pacing the operation.

***

 * `cpm_min` = integer

    The minimum cpm of the operation. This value can be null if the imps_min is defined. It mustn't be less than 0 and mustn't exceed cpm_max.

***

 * `cpm_max` = integer

    The maximum cpm of the operation. This value can be null if the imps_max is defined.

***

 * `imps_min` = integer

    The minimum impressions of the operation. This value can be null if the cpm_min is defined. It mustn't be less than 0 and mustn't exceed imps_max.

***

 * `imps_max` = integer

    The maximum impressions of the operation. This value can be null if the cpm_max is defined.

***

 * `status` = string, value: "pending"|"active"|"inactive"|"paused"

    The status of the operation. By default the value is "pending".

***

 * `sync_status` = string, value: "unsync"|"sync"|"syncing"

    This value can be null.

### HTTP error codes

 * 400: Parameter missing or invalid parameter provided.
 * 400: If the operation is not linked to the advertiser.
 * 403: The currently logged user cannot access the service.
 * 500: Error with database access or other internal issue.

### Example

* **Execution**

```bash
curl -X POST -H "X-UI: dashboardSaas" -H "X-Access-Token: <token>" "adv_id=89725152&scn_id=651651&name=operation1&timezone=Europe%2FParis&tz_date_from=2016-10-11+00%3A00%3A20&tz_date_to=2016-10-12+00%3A00%3A11&budget_max=99474&pacing_kind=even&cpm_min=0&cpm_max=12" 'http://api2.tradelab.fr/advertisers/897/operations'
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
curl -X POST -H "X-UI: dashboardSaas" -H "X-Access-Token: <token>" "adv_id=89725152&scn_id=651651&name=operation1&timezone=Europe%2FParis&date_from=2016-10-11+00%3A00%3A20&date_to=2016-10-12+00%3A00%3A11&budget_max=99474&pacing_kind=even&cpm_min=0&cpm_max=12" 'http://api2.tradelab.fr/advertisers/897/operations?rf=json_hash'
```

* **Response**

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

