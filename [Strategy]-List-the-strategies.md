

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/scenarios/{scenarioId}/strategies

### Description

Only Account Saas can use this service.

List strategies by scenario. The list is ordered by the date of creation. The list is paginated.

### Method

GET

### Headers

X-Access-Token

X-UI

### Query string parameters

* rf = json_array|json_hash (default to json_array)

  Flavor for response formatting (rf = response format)

***

* psize=0-100 (default 20)

    Pagination: the maximum number of results returned in the response.

***

* pcursor=(integer) (default 0)

    Pagination: the offset of the first result returned in the response.

### HTTP error codes

 * 404: If the advertiser, the scenario or the strategy does not exist.
 * 404: If the scenario and the advertiser are not linked.
 * 500: Error with database access or other internal issue.

### Example (Client) - get associated advertisers

* **Execution**

```bash
curl -X GET -H "X-UI: dashboardSaas" -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/897/scenarios/29/strategies"
```

* **Response (rf=json_array)**

```json
{
  "advertisers": {
    "897": {
      "scenarios": {
        "72": {
          "strategies": [
            {
              "strategy_id": 225,
              "utc_created_at": "2016-02-25T09:57:28Z",
              "utc_updated_at": "2016-02-25T09:57:28Z",
              "adv_id": 897,
              "scn_id": 72,
              "name": "strategy_test_NW_01",
              "type": "thematic",
              "device_type": [
                "other",
                "phone"
              ],
              "supply_type": [
                "web",
                "mobile_app"
              ],
              "format_creative": [
                "iab",
                "mobile_banner"
              ],
              "os": [
                "Android",
                "Apple iOS"
              ],
              "daily_budget": 100,
              "daily_budget_type": "currency",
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
                  "end_hour": 14
                },
                {
                  "day": "sunday",
                  "start_hour": 1,
                  "end_hour": 7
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
                  "AE-02"
                ]
              },
              "status": "pending",
              "themes": [
                "drink",
                "video_games"
              ]
            },
            {
              "strategy_id": 224,
              "utc_created_at": "2016-02-25T09:53:47Z",
              "utc_updated_at": "2016-02-25T09:53:47Z",
              "adv_id": 897,
              "scn_id": 72,
              "name": "strategy_test_NW_01",
              "type": "thematic",
              "device_type": [
                "other",
                "phone"
              ],
              "supply_type": [
                "web",
                "mobile_app"
              ],
              "format_creative": [
                "iab",
                "mobile_banner"
              ],
              "os": [
                "Android",
                "Apple iOS"
              ],
              "daily_budget": 100,
              "daily_budget_type": "currency",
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
                  "end_hour": 14
                },
                {
                  "day": "sunday",
                  "start_hour": 1,
                  "end_hour": 7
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
                  "AE-02"
                ]
              },
              "status": "pending",
              "themes": [
                "drink",
                "video_games"
              ]
            },
            {
              "strategy_id": 223,
              "utc_created_at": "2016-02-25T09:53:15Z",
              "utc_updated_at": "2016-02-25T09:53:15Z",
              "adv_id": 897,
              "scn_id": 72,
              "name": "strategy_test_NW_01",
              "type": "thematic",
              "device_type": [
                "other",
                "phone"
              ],
              "supply_type": [
                "web",
                "mobile_app"
              ],
              "format_creative": [
                "iab",
                "mobile_banner"
              ],
              "os": [
                "Android",
                "Apple iOS"
              ],
              "daily_budget": 100,
              "daily_budget_type": "currency",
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
                  "end_hour": 14
                },
                {
                  "day": "sunday",
                  "start_hour": 1,
                  "end_hour": 7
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
                  "AE-02"
                ]
              },
              "status": "pending",
              "thematic": [
                "drink",
                "video_games"
              ]
            },
            {
              "strategy_id": 222,
              "utc_created_at": "2016-02-25T09:39:23Z",
              "utc_updated_at": "2016-02-25T09:39:23Z",
              "adv_id": 897,
              "scn_id": 72,
              "name": "strategy_test_NW_01",
              "type": "thematic",
              "device_type": [
                "other",
                "phone"
              ],
              "supply_type": [
                "web",
                "mobile_app"
              ],
              "format_creative": [
                "iab",
                "mobile_banner"
              ],
              "os": [
                "Android",
                "Apple iOS"
              ],
              "daily_budget": 100,
              "daily_budget_type": "currency",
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
                  "end_hour": 14
                },
                {
                  "day": "sunday",
                  "start_hour": 1,
                  "end_hour": 7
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
                  "AE-02"
                ]
              },
              "status": "pending",
              "themes": [
                "drink",
                "video_games"
              ]
            }
          ]
        }
      }
    }
  },
  "pagination": {
    "size": 3,
    "cursor": 0,
    "prevCursor": null,
    "nextCursor": 20,
    "total": 3
  }
}
```

* **Execution (rf=json_hash)**

```bash
curl -X GET -H "X-UI: dashboardSaas" -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/897/scenarios/50/strategies?rf=json_hash"
```

* **Response (rf=json_hash)**

```json
{
  "advertisers": {
    "897": {
      "scenarios": {
        "72": {
          "strategies": {
            "206": {
              "strategy_id": 206,
              "utc_created_at": "2016-02-24T15:00:20Z",
              "utc_updated_at": "2016-02-24T15:00:20Z",
              "adv_id": 897,
              "scn_id": 72,
              "name": "strategy_test_NW_01",
              "type": "generic",
              "device_type": [
                "other",
                "phone"
              ],
              "supply_type": [
                "web",
                "mobile_app"
              ],
              "format_creative": [
                "iab",
                "mobile_banner"
              ],
              "os": [
                "Android",
                "Apple iOS"
              ],
              "daily_budget": 100,
              "daily_budget_type": "currency",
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
                  "end_hour": 14
                },
                {
                  "day": "sunday",
                  "start_hour": 1,
                  "end_hour": 7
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
                  "AE-02"
                ]
              },
              "status": "pending"
            },
            "207": {
              "strategy_id": 207,
              "utc_created_at": "2016-02-24T15:00:53Z",
              "utc_updated_at": "2016-02-24T15:00:53Z",
              "adv_id": 897,
              "scn_id": 72,
              "name": "strategy_test_NW_01",
              "type": "generic",
              "device_type": [
                "other",
                "phone"
              ],
              "supply_type": [
                "web",
                "mobile_app"
              ],
              "format_creative": [
                "iab",
                "mobile_banner"
              ],
              "os": [
                "Android",
                "Apple iOS"
              ],
              "daily_budget": 100,
              "daily_budget_type": "currency",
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
                  "end_hour": 14
                },
                {
                  "day": "sunday",
                  "start_hour": 1,
                  "end_hour": 7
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
                  "AE-02"
                ]
              },
              "status": "pending"
            },
            "208": {
              "strategy_id": 208,
              "utc_created_at": "2016-02-24T15:01:15Z",
              "utc_updated_at": "2016-02-24T15:01:15Z",
              "adv_id": 897,
              "scn_id": 72,
              "name": "strategy_test_NW_01",
              "type": "generic",
              "device_type": [
                "other",
                "phone"
              ],
              "supply_type": [
                "web",
                "mobile_app"
              ],
              "format_creative": [
                "iab",
                "mobile_banner"
              ],
              "os": [
                "Android",
                "Apple iOS"
              ],
              "daily_budget": 100,
              "daily_budget_type": "currency",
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
                  "end_hour": 14
                },
                {
                  "day": "sunday",
                  "start_hour": 1,
                  "end_hour": 7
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
                  "AE-02"
                ]
              },
              "status": "pending"
            }
          }
        }
      }
    }
  },
  "pagination": {
    "size": 3,
    "cursor": 0,
    "prevCursor": null,
    "nextCursor": 20,
    "total": 3
  }
}
```

