

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/scenarios/{scenarioId}

### Description

Get a scenario of an advertiser.

Only Account Saas can use this service.

### Method

GET

### Headers

X-Access-Token

X-UI

### Query string parameters

* rf = json_array|json_hash (default to json_array)

  Flavor for response formatting (rf = response format)

### HTTP error codes

 * 404: The advertiser or the scenario does not exist.
 * 403: The currently logged user cannot access the service.
 * 500: Error with database access or other internal issue.

### Example

* **Execution**

```bash
curl -X GET -H "X-UI: dashboardSaas" -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/897/scenarios/5"
```

* **Response (rf=json_array)**

```json
{
  "advertisers": {
    "897": {
      "scenarios": [
        {
          "scn_id": 5,
          "utc_created_at": "2015-11-19T09:52:40Z",
          "utc_updated_at": "2015-11-19T09:52:40Z",
          "adv_id": 897,
          "name": "scenario1",
          "type": "",
          "display_type": "display",
          "abtest_ratio": 100,
          "daily_budget": 999
        }
      ]
    }
  }
}
```

* **Execution (rf=json_hash)**

```bash
curl -X GET -H "X-UI: dashboardSaas" -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/897/scenarios/5?rf=json_hash"
```

* **Response (rf=json_hash)**

```json
{
  "advertisers": {
    "897": {
      "scenarios": {
        "5": {
          "scn_id": 5,
          "utc_created_at": "2015-11-26T08:40:23Z",
          "utc_updated_at": "2015-11-26T08:40:23Z",
          "adv_id": 897,
          "name": "scenario1",
          "type": "retargeting",
          "display_type": "display",
          "abtest_ratio": 100,
          "daily_budget": 999
        }
      }
    }
  }
}
```

