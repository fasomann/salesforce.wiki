

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/scenarios/{scenarioId}

### Description

Update some fields of an scenario for the currently logged user. Also update the utc_update_date field automatically.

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

 * `adv_id` = integer (default to previous value)

    The advertiser's id of the scenario.

***

 * `type` = string, value: "retargeting"|"branding"|"custom"|"performance"|"acquisition" (default to previous value)

    The type of the scenario.

***

 * `display_type` = string, value: "display"|"video" (default to previous value)

    The display type of the scenario.

***

 * `name` = string (default to previous value)

    The name of the scenario.

***

 * `abtest_ratio` = float (default to previous value)

    The A/B test ratio of the scenario.

***

 * `daily_budget` = float (default to previous value)

    The daily_budget of the scenario.

### HTTP error codes

 * 400: Parameter missing or invalid parameter provided.
 * 403: The currently logged user cannot access the service or does not have the rights to update the scenario.
 * 404: The advertiser, the scenario or the operation does not exist and cannot be updated.
 * 500: Error with database access or other internal issue.

### Example

* **Execution**

```bash
curl -X PUT -H "X-UI: dashboardSaas" -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/897/scenarios" --data "adv_id=897&name=scenario1&type=retargeting&display_type=video&abtest_ratio=100&daily_budget=999"
```

* **Response (rf=json_array)**

```json
{
  "advertisers": {
    "897": {
      "scenarios": [
        {
          "scn_id": 32,
          "utc_created_at": "2015-12-03T10:01:53Z",
          "utc_updated_at": "2015-12-03T10:01:53Z",
          "adv_id": 897,
          "name": "scenario1",
          "type": "retargeting",
          "display_type": "video",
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
curl -X PUT -H "X-UI: dashboardSaas" -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/897/scenarios" --data "adv_id=897&name=scenario1&type=retargeting&display_type=video&abtest_ratio=100&daily_budget=999?rf=json_hash"
```

* **Response (rf=json_hash)**

```json
{
  "advertisers": {
    "897": {
      "scenarios": {
        "6": {
          "scn_id": 6,
          "utc_created_at": "2015-11-30T09:46:23Z",
          "utc_updated_at": "2015-11-30T09:46:23Z",
          "adv_id": 897,
          "name": "scenario1",
          "type": "retargeting",
          "display_type": "video",
          "abtest_ratio": 100,
          "daily_budget": 999
        }
      }
    }
  }
}
```

