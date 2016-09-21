

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/operations/{operationId}

### Description

Get an operation of an advertiser.

Only Account Saas can use this service.

### Method

GET

### Headers

X-UI

X-Access-Token

### Query string parameters

 * rf = json_array|json_hash (default to json_array)

    Flavor for response formatting (rf = response format)

### HTTP error codes

 * 400: If the operation is not linked to the advertiser.
 * 404: The advertiser or the operation does not exist.
 * 403: The currently logged user cannot access the service.
 * 500: Error with database access or other internal issue.

### Output

* broadcast_status

    The `broadcast_status` is a read-only value of the ouput and give an overall status of the broadcast-ability of the operation, taking into account `tz_date_from`, `tz_date_to`, `timezone`, `status`, `sync_status` and the current date. Possible values are:
    - `draft` (not ready)
    - `future` (ready but start at a future date)
    - `ended` (the end date is past)
    - `live` (broadcasting)
    - `inactive` (ready, starting at a future date but manually disabled)
    - `paused` (ready for current broadcasting but manually disabled)

### Example

```bash
curl -X GET -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/897/operations/18"
```

* **Response (rf=json_hash)**

```json
{
  "advertisers": {
    "897": {
      "operations": [
        {
          "op_id": 18,
          "utc_created_at": "2015-11-25T17:08:38Z",
          "utc_updated_at": "2015-11-25T17:08:38Z",
          "adv_id": 897,
          "scn_id": null,
          "name": "operation1",
          "timezone": "Europe/Amsterdam",
          "tz_date_from": "2016-10-11T00:00:20Z",
          "tz_date_to": "2016-10-12T00:00:11Z",
          "budget_max": 99474,
          "pacing_kind": "even",
          "cpm_min": 0,
          "cpm_max": 12,
          "imps_min": null,
          "imps_max": null,
          "status": "pending",
          "sync_status": null,
          "broadcast_status": "draft"
        }
      ]
    }
  }
}
```

* **Response (rf=json_array)**

```bash 
curl -X GET -H "X-Access-Token: <token>" "http://api2.tradelab.fr/advertisers/897/operations/18?rf=json_array"
```

* **Response (rf=json_array)**

```json
{
  "advertisers": {
    "897": {
      "operations": {
        "18": {
          "op_id": 18,
          "utc_created_at": "2015-11-25T17:08:38Z",
          "utc_updated_at": "2015-11-25T17:08:38Z",
          "adv_id": 897,
          "scn_id": null,
          "name": "operation1",
          "timezone": "Europe/Amsterdam",
          "tz_date_from": "2016-10-11T00:00:20Z",
          "tz_date_to": "2016-10-12T00:00:11Z",
          "budget_max": 99474,
          "pacing_kind": "even",
          "cpm_min": 0,
          "cpm_max": 12,
          "imps_min": null,
          "imps_max": null,
          "status": "pending",
          "sync_status": null,
          "broadcast_status": "draft"
        }
      }
    }
  }
}
```

