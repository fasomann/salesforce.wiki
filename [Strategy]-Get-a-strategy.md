

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/scenarios/{scenarioId}/strategies/{strategyId}

### Description

Get a strategy of a scenario.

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

 * 404: The advertiser, scenario or the strategy does not exist.
 * 400: If the scenario and the advertiser are not linked.
 * 400: If the strategy and the scenario are not bound.
 * 403: The currently logged user cannot access the service.
 * 500: Error with database access or other internal issue.

### Example

* **Execution**

```bash
curl -X GET -H "X-UI: dashboardSaas" -H "X-Access-Token: <token>" "http://api2.tradelab.fr/advertisers/897/scenarios/29/strategies/287"
```

* **Response (rf=json_array)**

```json
{
  "advertisers": {
    "897": {
      "scenarios": {
        "29": {
          "strategies": [
            {
              "strategy_id": 287,
              "utc_created_at": "2015-12-07T17:07:11Z",
              "utc_updated_at": "2015-12-07T17:07:11Z",
              "adv_id": 897,
              "scn_id": 29,
              "name": "strategy",
              "type": "thematic",
              "device_type": "tablet",
              "supply_type": "mobile_app_mobile_web",
              "creative_pack": "mobile",
              "creative_subpack": "mobile_interstitial",
              "os": "",
              "daily_budget": 100,
              "brandsafety": 50,
              "daypart": [
                {
                  "day": "monday",
                  "start_hour": 15,
                  "end_hour": 23
                },
                {
                  "day": "monday",
                  "start_hour": 3,
                  "end_hour": 9
                }
              ],
              "country": {
                "action": "exclude",
                "country": [
                  "AU",
                  "FR"
                ]
              },
              "region": {
                "action": "include",
                "region": [
                  "AD-02",
                  "AE-AJ"
                ]
              },
              "themes": [
                "auto",
                "b_to_b"
              ],
              "status": "pending"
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
curl -X GET -H "X-UI: dashboardSaas" -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/897/scenarios/29/strategies/287?rf=json_hash"
```

* **Response (rf=json_hash)**

```json
{
  "advertisers": {
    "897": {
      "scenarios": {
        "29": {
          "strategies": {
            "287": {
              "strategy_id": 287,
              "utc_created_at": "2015-12-07T17:07:11Z",
              "utc_updated_at": "2015-12-07T17:07:11Z",
              "adv_id": 897,
              "scn_id": 29,
              "name": "strategy",
              "type": "branding_thematic",
              "device_type": "tablet",
              "supply_type": "mobile_app_mobile_web",
              "creative_pack": "mobile",
              "creative_subpack": "mobile_interstitial",
              "os": "",
              "daily_budget": 100,
              "brandsafety": 50,
              "daypart": [
                {
                  "day": "monday",
                  "start_hour": 15,
                  "end_hour": 23
                },
                {
                  "day": "monday",
                  "start_hour": 3,
                  "end_hour": 9
                }
              ],
              "country": {
                "action": "exclude",
                "country": [
                  "AU",
                  "FR"
                ]
              },
              "region": {
                "action": "include",
                "region": [
                  "AD-02",
                  "AE-AJ"
                ]
              },
              "themes": [
                "auto",
                "woman"
              ],
              "status": "pending"
            }
          }
        }
      }
    }
  }
}
```

