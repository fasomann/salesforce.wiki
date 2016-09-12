

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/scenarios/{scenarioId}/strategies/{strategyId}

### Description

Update some fields of a strategy for the currently logged user. Also updates the utc_update_date field automatically.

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

    The name of the strategy.

***

 * `type` = string, value: "generic"|"retargeting"|"thematic" (default to previous value)

    The type of the strategy. The type must match with the type of the scenario. For the constraints, see www.googledrive.com/host/0BwPtlrAIpQ3yZGQ3dlNNNjZORGc.

***

 * `device_type` = string, value: "phone_tablet_other"|"phone_tablet"|"phone_other"|"tablet_other"|"phone"|"tablet"|"other" (default to previous value)

    The device type of the strategy. If this value is equal mobile the field mobile must be set up. For the constraints, see www.googledrive.com/host/0BwPtlrAIpQ3yYktyVU9qSVNkMG8.

***

 * `supply_type` = string, value: "web_mobile_app_mobile_web"|"web_mobile_app"|"web_mobile_web"|"web"|"mobile_app_mobile_web"|"mobile_app"|"mobile_web"|"facebook_sidebar" (default to previous value)

    The supply_type type of the strategy. For the constraints, see www.googledrive.com/host/0BwPtlrAIpQ3yYktyVU9qSVNkMG8.

***

 * `creative_pack` = string, value: "classic"|"impact"|"mobile"|"skin" (default to previous value)

    The creative pack of the strategy. For the constraints, see www.googledrive.com/host/0BwPtlrAIpQ3yYktyVU9qSVNkMG8.

***

 * `creative_subpack` = string, value: "IAB_web_standard"|"IAB_web_impact"|"mobile_interstitial"|"mobile_banner"|"IAB_web_skin" (default to previous value)

    The creative subpack of the strategy. For the constraints, see www.googledrive.com/host/0BwPtlrAIpQ3yYktyVU9qSVNkMG8.

***

 * `os` = string, value: "Unknown"|"Android"|"Apple iOS"|"Apple Mac"|"Microsoft Windows"| "BlackBerry OS"|"Microsoft Mobile"|"Linux"|"Symbian OS" (default to previous value)

    The targeted OS by the strategy. The target os can be null if the creative_subpack is not set to "mobile_interstitial" or "mobile_banner". Several OS can be set up - then the OS must be separated by a comma.

***

 * `daily_budget` = float (default to previous value)

    The daily budget of the strategy. The set up 0 means the daily budget is unlimited. This value mustn't be less than 0.

***

 * `daypart` = string (default to previous value)

    The format of the daypart is an array of objects: `[{day:'day',start_hour:'start_hour',end_hour:'start_hour'},...`. The 'day' must be a value from the following list: "sunday", "monday", "tuesday", "wednesday", "thursday", "friday" and "saturday". The 'start_hour' and 'start_hour' must be between 0 and 23. They are integers. The time slots must not overlap.

***

 * `country` = string (default to previous value)

   The geo-targeted country by the strategy. The format of the country is a json: `{"action":"include/exclude","country":["code_country",...]}`.

***

 * `region` = string (default to previous value)

   The The geo-targeted region by the strategy. The format of the region is a json: `{"action":"include/exclude","region":["code_region",...]}`.

***

 * `themes` = string (default to previous value) (for type `thematic` only)

   The theme of the strategy. The format of the theme is a json: `["label", ...]`. For the constraints, see www.googledrive.com/host/0BwPtlrAIpQ3yd1BnUG5GbkFlRlk.

***

 * `segmentations` = string (JSON-formatted array of objects) (for type `retargeting` only)

    The segmentation description for the strategy. It can be segmented using segment ids and/or phase ids. A group of segment ids is also possible. The format of the segmentation is a JSON: `[object1, object2, ...]`. Each `object` defines a rows in the bid matrix. Each `object` is one of the following 

    * A phase definition:
    `{"id":(int),"type":"phase"}`

    * A segment definition
    `{"id":(int),"type":"segment"}`

    * A group of segment definition
    `{"ids":[(int),(int),...],"type":"segment_group"}`.

    This field cannot be updated if the status of the strategy is not `pending`. The field will be skipped if this is not the case.

    Example: `[{"id":123,"type":"phase"},{"id":124,"type":"phase"},{"id":456,"type":"segment"},{"ids":[456,421],"type":"segment_group"}]`

***

 * `recencies` = string (JSON-formatted array) (for type `retargeting` only)

    The recency description for the strategy. The format of the recency is a JSON: `[recency1, recency2, ...]`. Each `recency` is a string value among `"1h"`, `"6h"`, `"1d"`, `"7d"`, `"30d"`, `"lifetime"`. Each `recency` defines a column in the bid matrix.

    This field cannot be updated if the status of the strategy is not `pending`. The field will be skipped if this is not the case.

    Example: `["1d","7d","30d"]`

***

 * `status` = string, value: `"pending"`, `"active"`, `"inactive"`, `"paused"`

    The status of the strategy. A `pending` strategy can still be edited. For the other statuses, some fields may be prohibited from editing. The pending status is a way to mark strategies as draft. When ready the active status may be used.

    This field cannot be reverted to `pending` after the status of the strategy changed to an other value. The field will be skipped if this is not the case.

***

 * `bid_distribution` = string, value: `"linear"`, `"log2"`, `"byphase_linear"`, `"byphase_log2"`

    The distribution of the bid matrix in current strategy. This parameter is optional - its default value is set to `linear`.

***

 * `bid_values` = json|array[]

    Bid values holds the values used by the bid matrix. If `bid_distribution` is set to `log2` or `byphase_log2`, an array of values must be provided matching the number of segments. Otherwise, a value alone must be given. A value is a javascript object as `{"min":1.4, "max":42}` for instance.

### HTTP error codes

 * 404: The advertiser, the scenario or the strategy does not exist.
 * 400: If the scenario and the advertiser are not linked.
 * 400: If the strategy and the scenario are not linked.
 * 403: The currently logged user cannot access the service or does not have the rights to update the strategy.
 * 400: Parameter missing or invalid parameter provided.
 * 500: Error with database access or other internal issue.

### Example

* **Execution**

```bash
curl -X PUT -H "X-UI: dashboardSaas" -H "X-Access-Token: <token>" "name=strategy&type=thematic&device_type=tablet&supply_type=mobile_app_mobile_web&creative_pack=mobile&creative_subpack=mobile_interstitial&os=Apple+iOS%2CAndroid&daily_budget=100&brandsafety=50&daypart=%5B%7B%22day%22%3A%22monday%22%2C%22start_hour%22%3A15%2C%22end_hour%22%3A23%7D%2C%7B%22day%22%3A%22monday%22%2C%22start_hour%22%3A3%2C%22end_hour%22%3A9%7D%5D&country=%7B%22action%22%3A%22exclude%22%2C%22country%22%3A%5B%22AU%22%2C%22FR%22%5D%7D&region=%7B%22action%22%3A%22include%22%2C%22region%22%3A%5B%22AD-02%22%2C%22AE-AJ%22%5D%7D&thematic=%5B%22auto%22%2C+%22man%22+%5D&bid_distribution=linear&bid_values=%7B%22min%22%3A1.4%2C%22max%22%3A42%7B"
```

* **Response (rf=json_array)**

```json
{
  "advertisers": {
    "897": {
      "scenarios": {
        "33": {
          "strategies": [
            {
              "strategy_id": 46,
              "utc_created_at": "2015-12-08T15:52:28Z",
              "utc_updated_at": "2015-12-08T15:52:28Z",
              "adv_id": 897,
              "scn_id": 33,
              "name": "strategy",
              "type": "branding_thematic",
              "device_type": "tablet",
              "supply_type": "mobile_app_mobile_web",
              "creative_pack": "mobile",
              "creative_subpack": "mobile_interstitial",
              "os": "Apple iOS,Android",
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
                "man"
              ],
              "bid_distribution": "linear",
              "bid_values": {
                "min": 1.4,
                "max": 42
              }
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
curl -X PUT -H "X-UI: dashboardSaas" -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/897/scenarios/1/strategies" --data "name=strategy&type=branding_thematic&device_type=tablet&supply_type=mobile_app_mobile_web&creative_pack=mobile&creative_subpack=mobile_interstitial&os=Apple+iOS%2CAndroid&daily_budget=100&brandsafety=50&daypart=%5B%7B%22day%22%3A%22monday%22%2C%22start_hour%22%3A15%2C%22end_hour%22%3A23%7D%2C%7B%22day%22%3A%22monday%22%2C%22start_hour%22%3A3%2C%22end_hour%22%3A9%7D%5D&country=%7B%22action%22%3A%22exclude%22%2C%22country%22%3A%5B%22AU%22%2C%22FR%22%5D%7D&region=%7B%22action%22%3A%22include%22%2C%22region%22%3A%5B%22AD-02%22%2C%22AE-AJ%22%5D%7D&thematicLabel=%5B%22video_games%22%2C+%22drink%22+%5D&%5Dbid_distribution=linear&bid_values=%7B%22min%22%3A1.4%2C%22max%22%3A42%7B"
```

* **Response (rf=json_hash)**

```json
{
  "advertisers": {
    "897": {
      "scenarios": {
        "33": {
          "strategies": {
            "45": {
              "strategy_id": 45,
              "utc_created_at": "2015-12-08T15:48:43Z",
              "utc_updated_at": "2015-12-08T15:48:43Z",
              "adv_id": 897,
              "scn_id": 33,
              "name": "strategy",
              "type": "branding_thematic",
              "device_type": "tablet",
              "supply_type": "mobile_app_mobile_web",
              "creative_pack": "mobile",
              "creative_subpack": "mobile_interstitial",
              "os": "Apple iOS,Android",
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
              "thematic": [
                "drink",
                "video_games"
              ],
              "bid_distribution": "linear",
              "bid_values": {
                "min": 1.4,
                "max": 42
              }
            }
          }
        }
      }
    }
  }
}
```

