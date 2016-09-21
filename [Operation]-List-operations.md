

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/operations

### Description

Only Account Saas can use this service.

List operations for an advertiser. The list is ordered by creation date and paginated.

### Method

GET

### Headers

X-Access-Token

X-UI

### Query string parameters

* rf = json_array|json_hash (default to json_array)

  Flavor for response formatting (rf = response format)

***
* status = active|inactive|any (default 'active')

    *active* means
    - tz_date_from <= current date (first moment of the day)
    - tz_date_to >= yesterday (last moment of the day) OR empty tz_date_to (0000-00-00 00:00:00)
    - status: active

    *inactive* means not-active

***
* psize=0-100 (default 20)

    Pagination: the maximum number of results returned in the response.

***

* pcursor=(integer) (default 0)

    Pagination: the offset of the first result returned in the response.

### HTTP error codes

 * 404: If the advertiser does not exists.
 * 500: Error with database access or other internal issue.

### Output

* broadcasting_status

    The `broadcasting_status` is a read-only value of the ouput and give an overall status of the broadcast-ability of the operation, taking into account `tz_date_from`, `tz_date_to`, `timezone`, `status`, `sync_status` and the current date. Possible values are:
    - `draft` (not ready)
    - `future` (ready but start at a future date)
    - `ended` (the end date is past)
    - `live` (broadcasting)
    - `inactive` (ready, starting at a future date but manually disabled)
    - `paused` (ready for current broadcasting but manually disabled)

### Example (Client) - get associated advertisers

* **Execution**

```bash
curl -X GET -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/897/operations"
```

* **Response (rf=json_array)**

```json
{
  "advertisers": {
    "897": {
      "operations": [
        {
          "op_id": 65,
          "utc_created_at": "2015-12-02 13:42:10",
          "utc_updated_at": "2015-12-02 13:53:40",
          "adv_id": 897,
          "scn_id": null,
          "name": "Hello Op",
          "timezone": "Europe/Amsterdam",
          "tz_date_from": "2015-12-01 23:30:00",
          "tz_date_to": "2015-12-24 03:30:00",
          "budget_max": 0.1,
          "pacing_kind": "day",
          "cpm_min": 0,
          "cpm_max": 0,
          "imps_min": null,
          "imps_max": null,
          "status": "pending",
          "sync_status": "",
          "broadcast_status": "draft"
        },
        {
          "op_id": 64,
          "utc_created_at": "2015-12-02 09:56:48",
          "utc_updated_at": "2015-12-02 09:56:48",
          "adv_id": 897,
          "scn_id": null,
          "name": "fdg",
          "timezone": "Europe/Amsterdam",
          "tz_date_from": "2015-12-14 23:45:00",
          "tz_date_to": "2015-12-14 23:46:00",
          "budget_max": 2,
          "pacing_kind": "day",
          "cpm_min": 0,
          "cpm_max": 0,
          "imps_min": null,
          "imps_max": null,
          "status": "pending",
          "sync_status": "",
          "broadcast_status": "draft"
        },
        {
          "op_id": 63,
          "utc_created_at": "2015-12-01 16:25:08",
          "utc_updated_at": "2015-12-01 16:38:13",
          "adv_id": 897,
          "scn_id": null,
          "name": "blabla",
          "timezone": "Europe/Paris",
          "tz_date_from": "2015-01-10 00:00:01",
          "tz_date_to": "2015-01-19 00:00:11",
          "budget_max": 994748,
          "pacing_kind": "even",
          "cpm_min": 1,
          "cpm_max": 23,
          "imps_min": null,
          "imps_max": null,
          "status": "pending",
          "sync_status": "unsync",
          "broadcast_status": "draft"
        }
      ]
    }
  },
  "pagination": {
    "size": 20,
    "cursor": 0,
    "prevCursor": null,
    "nextCursor": 20,
    "total": 3
  }
}
```

* **Execution (rf=json_hash)**

```bash
curl -X GET -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/897/operations?rf=json_hash"
```

* **Response**

```json
{
  "advertisers": {
    "897": {
      "operations": {
        "40": {
          "op_id": 40,
          "utc_created_at": "2015-11-26T17:59:02Z",
          "utc_updated_at": "2015-11-26T17:59:02Z",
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
        },
        "41": {
          "op_id": 41,
          "utc_created_at": "2015-11-26T17:59:16Z",
          "utc_updated_at": "2015-11-26T17:59:16Z",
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
        },
        "42": {
          "op_id": 42,
          "utc_created_at": "2015-11-26T17:59:17Z",
          "utc_updated_at": "2015-11-26T17:59:17Z",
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
  },
  "pagination": {
    "size": 20,
    "cursor": 0,
    "prevCursor": null,
    "nextCursor": 20,
    "total": 3
  }
}
```

