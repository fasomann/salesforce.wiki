

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/scenarios/{scenarioId}/strategies

### Description

Create a strategy for the currently logged user. It may be associated to a scenario. 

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

    The name of the strategy.

***

 * `type` = string, value: "retargeting"| "generic"|"thematic" (required)

    The type of the strategy. The type must match with the type of the scenario. For the constraints, see www.googledrive.com/host/0BwPtlrAIpQ3yTVBHTGF4cng3MEE.

    Example: `type=retargeting`

***

 * `device_type` = Array of strings (required)

    The device type of the strategy. The format of the device_type is an array: `["other","phone","tablet"]`. For the values and constraints, see www.googledrive.com/host/0BwPtlrAIpQ3ydGV5VVdOZnN3M1E.

    Examples: `device_type=["other"]` or `device_type=["phone","tablet"]`

***

 * `supply_type` = Array of strings (required)

    The supply_type type of the strategy. The format of the supply_type is an array: `["generic"]` among the valid values `"web"`, `"mobile_app"`, `"mobile_web"`, `"tablet_app"`, `"tablet_web"`. For the values and constraints, see www.googledrive.com/host/0BwPtlrAIpQ3ydGV5VVdOZnN3M1E.

***

 * `format_creative` = Array of strings (required)

    The format of the creatives that can be associated to the strategy. The format_creative is an array: `["iab","mobile_banner"]` among the valid values are `"iab"`, `"iab_impact"`, `"iab_skin"`, `"mobile_interstitial"`, `"mobile_banner"`, `"tablet_interstitial"`, `"tablet_banner"`. For the constraints and values, see www.googledrive.com/host/0BwPtlrAIpQ3yM3ZyaEZ4cEJFdzA.

***

 * `os` = Array of string

    The os target of the strategy. The "os" property should either be `"not provided"` (or `null`) or an array: `["Android", "Apple iOS"]`. Valid values are `"Unknown"`, `"Android"`, `"Apple iOS"`, `"Apple Mac"`, `"Microsoft Windows"`, `"BlackBerry OS"`, `"Microsoft Mobile"`, `"Linux"`, `"Symbian OS"`). The os target can be null if the `format_creative` is not type `mobile` or `tablet`.

***

 * `daily_budget` = float

    The daily budget of the strategy. The set up 0 means the daily budget is unlimited. This value mustn't be less than 0.

***

 * `daily_budget_type` = string, values: "currency"|"percentage" (required)

    The type of the daily budget.

    Example: `daily_budget_type=currency`

***

 * `brandsafety` = integer (required)

    The brandsafety of the strategy. This value must be between 0 and 100.

***

 * `daypart` = Array of objects (required)

    The daypart of the strategy. The format of the daypart is an array of objects: `[{day:'day',start_hour:'start_hour',end_hour:'start_hour'},{...},...]`. The 'day' must be a value from the following list: "sunday", "monday", "tuesday", "wednesday", "thursday", "friday" and "saturday". The 'start_hour' and 'start_hour' must be an integer between 0 and 23. The campaign will start serving at the beginning of the hour (6 is equivalent to "6:00" am). The campaign will stop serving at the end of the hour (23 is equivalent to "23:59"). The time slots must not overlap.

***

 * `country` = Array of objects

   The geo-targeted country of the strategy. The format of the country is an array of objects: `[{"action":"include/exclude","country":["code_country",...]}]`. `code_country` must respect the [ISO 3166-2](http://www.iso.org/iso/fr/home/standards/country_codes/updates_on_iso_3166.htm?show=tab3). For the list of the countries, see https://github.com/fasomann/salesforce/wiki/%5BCountries%5D-List-countries.

***

 * `region` = Array of objects

   The geo-targeted region of the strategy. The format of the region is an array of objects: `[{"action":"include/exclude","region":["code_region",...]}]`. For the list of the level1_iso_3166_2 regions, see https://github.com/fasomann/salesforce/wiki/%5BRegions%5D-List-Regions.

***

 * `themes` = Array of object (for type `thematic` only)

   Themes of the strategy. The format of the themes is an array: `[["id" => "thematic"], ...]`. The valid values are `'auto','b_to_b','beauty_and_care','e_commerce','entertainment','family','finance','gardening','high_tech','insurance','man','man_fashion','press','property','sport','travel','video_games','visibilty','woman','woman_fashion'`.

    Example: `themes=[["id" => "press"],["id" => "sport"]]`

***

 * `segmentations` = Array of objects (for type `retargeting` only)

    The segmentation description for the strategy. It can be segmented using segment ids and/or phase ids. A group of segment ids is also possible. The format of the segmentation is an array of objects: `[object1, object2, ...]`. Each `object` defines a rows in the bid matrix. Each `object` is one of the following 

    * A phase definition:
    `{"id":(int),"type":"phase"}`

    * A segment definition
    `{"id":(int),"type":"segment"}`

    * A group of segment definition
    `{"ids":[(int),(int),...],"type":"segment_group"}`.

    Example: `[{"id":123,"type":"phase"},{"id":124,"type":"phase"},{"id":456,"type":"segment"},{"ids":[456,421],"type":"segment_group"}]`

***

 * `recencies` = Array of strings (for type `retargeting` only)

    The recency description for the strategy. The format of the recency is an array of objects: `[recency1, recency2, ...]`. Each `recency` is a string value among `"1h"`, `"6h"`, `"1d"`, `"7d"`, `"30d"`, `"lifetime"`. Each `recency` defines a column in the bid matrix.

    Example: `["1d","7d","30d"]`

***

 * `status` = string, values: `"pending"`, `"active"`, `"inactive"`, `"paused"`

    The status of the strategy. A `pending` strategy can still be edited. For the other statuses, some fields may be prohibited from editing. The pending status is a way to mark strategies as draft. When ready the active status may be used.

***

 * `bid_distribution` = string, values: `"linear"`, `"log2"`, `"byphase_linear"`, `"byphase_log2"`

    The distribution of the bid matrix in the current strategy. This parameter is optional with its default value `"linear"`.

***

 * `bid_values` = Array of objects or object

    `bid_values` holds the values used by the bid matrix. If `bid_distribution` is set to `linear` or `log2`, an object must be provided (`{"min":1.4, "max":42}` for instance). Otherwise, if `bid_distribution` is set to `byphase_linear` or `byphase_log2`, an array of values must be provided matching the number of segments (`[{"min":1.4, "max":42}, {"min":2, "max":4.2}]`.

### HTTP error codes

 * 404: If the advertiser or the scenario does not exist.
 * 400: If the scenario and the advertiser are not linked.
 * 400: Invalid parameter provided.
 * 403: The currently logged user cannot access the service.
 * 500: Error with database access or other internal issue.

### Example

* **Execution**

```bash
curl -X POST -H "X-UI: dashboardSaas" -H "X-Access-Token: <token>" -H "Content-Type: application/x-www-form-urlencoded" -d 'name=strategy&type=thematic&device_type=%5B%22other%22%2C+%22phone%22%5D&supply_type=%5B%22web%22%2C%22mobile_app%22%5D&format_creative=%5B%22iab%22%2C+%22mobile_banner%22%5D&os=%5B%22Apple+iOS%22%2C%22Android%22%5D&daily_budget=100&daily_budget_type=currency&brandsafety=50&daypart=%5B%7B%22day%22%3A%22monday%22%2C%22start_hour%22%3A15%2C%22end_hour%22%3A23%7D%2C%7B%22day%22%3A%22monday%22%2C%22start_hour%22%3A3%2C%22end_hour%22%3A14%7D%2C%7B%22day%22%3A%22sunday%22%2C%22start_hour%22%3A1%2C%22end_hour%22%3A7%7D%5D&country=%7B%22action%22%3A%22exclude%22%2C%22country%22%3A%5B%22AU%22%2C%22FR%22%5D%7D&region=%7B%22action%22%3A%22include%22%2C%22region%22%3A%5B%22AD-02%22%2C%22AE-AJ%22%5D%7D&themes=%5B%22auto%22%2C+%22travel%22+%5D&bid_distribution=linear&bid_values=%7B%22min%22%3A1.4%2C%22max%22%3A42%7B' 'http://api.tradelab.fr/advertisers/897/scenarios/1/strategies'
```

* **Response (rf=json_array)**

```json
{
    "advertisers": {
        "897": {
            "scenarios": {
                "1": {
                    "strategies": [
                        {
                            "strategy_id": 7,
                            "utc_created_at": "2016-01-13T15:12:23Z",
                            "utc_updated_at": "2016-01-13T15:12:23Z",
                            "adv_id": 897,
                            "scn_id": 1,
                            "name": "strategy",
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
                                "Apple iOS",
                                "Android"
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
                                    "AE-AJ"
                                ]
                            },
                            "themes": {
                                "auto": "auto",
                                "travel": "travel"
                            },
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
curl -X POST -H "X-UI: dashboardSaas" -H "X-Access-Token: <token>" "http://api2.tradelab.fr/advertisers/897/scenarios/1/strategies" --data "name=strategy&type=branding_thematic&device_type=tablet&supply_type=mobile_app_mobile_web&creative_pack=mobile&creative_subpack=mobile_interstitial&os=Apple+iOS%2CAndroid&daily_budget=100&brandsafety=50&daypart=%5B%7B%22day%22%3A%22monday%22%2C%22start_hour%22%3A15%2C%22end_hour%22%3A23%7D%2C%7B%22day%22%3A%22monday%22%2C%22start_hour%22%3A3%2C%22end_hour%22%3A9%7D%5D&country=%7B%22action%22%3A%22exclude%22%2C%22country%22%3A%5B%22AU%22%2C%22FR%22%5D%7D&region=%7B%22action%22%3A%22include%22%2C%22region%22%3A%5B%22AD-02%22%2C%22AE-AJ%22%5D%7D&themes=%5B%22auto%22%2C+%22travel%22+&%5Dbid_distribution=linear&bid_values=%7B%22min%22%3A1.4%2C%22max%22%3A42%7B"
```

* **Response (rf=json_hash)**

```json
{
    "advertisers": {
        "897": {
            "scenarios": {
                "1": {
                    "strategies": {
                        "8": {
                            "strategy_id": 8,
                            "utc_created_at": "2016-01-13T15:21:49Z",
                            "utc_updated_at": "2016-01-13T15:21:49Z",
                            "adv_id": 897,
                            "scn_id": 1,
                            "name": "strategy",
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
                                "Apple iOS",
                                "Android"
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
                                    "AE-AJ"
                                ]
                            },
                            "themes": {
                                "auto": "auto",
                                "travel": "travel"
                            },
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

