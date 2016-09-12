

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/scenarios

### Description

Only Account Saas can use this service.

List scenarios of an advertiser. The list is ordered by the date of the creation. The list is paginated.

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

 * 404: If the advertiser or the scenario does not exist.
 * 404: If the scenario or the advertiser are not linked.
 * 500: Error with database access or other internal issue.

### Example (Client) - get associated advertisers

* **Execution**

```bash
curl -X GET -H "X-UI: dashboardSaas" -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/897/scenarios"
```

* **Response (rf=json_array)**

```json
{
  "advertisers": {
    "897": {
      "scenarios": [
        {
          "scn_id": 30,
          "utc_created_at": "2015-12-03 09:02:53",
          "utc_updated_at": "2015-12-03 09:02:53",
          "adv_id": 897,
          "name": "scenario1",
          "type": "retargeting",
          "display_type": "video",
          "abtest_ratio": "100.00",
          "daily_budget": 999
        },
        {
          "scn_id": 29,
          "utc_created_at": "2015-12-03 08:48:58",
          "utc_updated_at": "2015-12-03 08:48:58",
          "adv_id": 897,
          "name": "Scenarion test 1",
          "type": "acquisition",
          "display_type": "display",
          "abtest_ratio": "20.00",
          "daily_budget": 0.3
        },
        {
          "scn_id": 28,
          "utc_created_at": "2015-12-02 10:28:01",
          "utc_updated_at": "2015-12-02 10:28:01",
          "adv_id": 897,
          "name": "scenario1",
          "type": "retargeting",
          "display_type": "video",
          "abtest_ratio": "100.00",
          "daily_budget": 999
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
curl -X GET -H "X-UI: dashboardSaas" -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/897/scenarios?rf=json_hash"
```

* **Response (rf=json_hash)**

```json
{
  "advertisers": {
    "897": {
      "scenarios": {
        "11": {
          "scn_id": 11,
          "utc_created_at": "2015-11-19T09:57:49Z",
          "utc_updated_at": "2015-11-19T09:57:49Z",
          "adv_id": 897,
          "name": "scenario1",
          "type": "",
          "display_type": "display",
          "abtest_ratio": 100,
          "daily_budget": 999
        },
        "12": {
          "scn_id": 12,
          "utc_created_at": "2015-11-19T09:57:50Z",
          "utc_updated_at": "2015-11-19T09:57:50Z",
          "adv_id": 897,
          "name": "scenario1",
          "type": "",
          "display_type": "display",
          "abtest_ratio": 100,
          "daily_budget": 999
        },
        "13": {
          "scn_id": 13,
          "utc_created_at": "2015-11-19T09:57:50Z",
          "utc_updated_at": "2015-11-19T09:57:50Z",
          "adv_id": 897,
          "name": "scenario1",
          "type": "",
          "display_type": "display",
          "abtest_ratio": 100,
          "daily_budget": 999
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

