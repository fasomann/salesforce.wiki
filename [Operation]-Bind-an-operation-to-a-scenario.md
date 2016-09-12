

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/scenarios/{scenarioId}/operations/{operationId}

### Description

Only Account Saas can use this service.

Link an operation to a scenario. This is only possible if the operations going to be linked to the scenario do not overlap chronologically.

### Method

POST

### Headers

X-Access-Token

X-UI

### Query string parameters

* rf = json_array|json_hash (default to json_array)

  Flavor for response formatting (rf = response format)

### HTTP error codes

 * 404: If the advertiser, scenarios or operation does not exist.
 * 400: If the advertiser, scenarios or operation are not linked.
 * 400: If the dates of the operation are not valid.
 * 500: Error with database access or other internal issue.

### Example (Client)

* **Execution**

```bash
curl -X POST -H "X-UI: dashboardSaas" -H "X-Access-Token: <token>" "http://api2.tradelab.fr/advertisers/897/scenarios/3/operations/18"
```

* **Response (rf=json_array)**

```json
{
  "advertisers": {
    "897": {
      "scenarios": {
        "3": {
          "operations": [
            {
              "op_id": 18,
              "utc_created_at": "2015-11-25T17:08:38Z",
              "utc_updated_at": "2015-11-25T17:08:38Z",
              "adv_id": 897,
              "scn_id": "3",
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
              "sync_status": null
            }
          ]
        }
      }
    }
  }
}
```

* **Execution (rf=json_hash)**

```bash
curl -X POST -H "X-UI: dashboardSaas" -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/897/scenarios/3/operations/18?rf=json_hash"
```

* **Response (rf=json_hash)**

```json
{
  "advertisers": {
    "897": {
      "scenarios": {
        "3": {
          "operations": {
            "18": {
              "op_id": 18,
              "utc_created_at": "2015-11-25T17:08:38Z",
              "utc_updated_at": "2015-11-25T17:08:38Z",
              "adv_id": 897,
              "scn_id": "3",
              "name": "operation1",
              "timezone": "Europe/Amsterdam",
              "date_from": "2016-10-11T00:00:20Z",
              "date_to": "2016-10-12T00:00:11Z",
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
  }
}
```

