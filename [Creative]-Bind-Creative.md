

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/strategies/{strategyId}/creatives/{creativeId}

### Description

Bind a strategy with a creative.

Only Account Saas can use this service.

### Method

POST

### Headers

X-Access-Token

X-UI

### HTTP codes

 * 201: binding created with success.
 * 404: If the advertiser, strategy or creative do not exist.
 * 403: The currently logged user cannot access the service.
 * 500: Error with database access or other internal issue.

### Example

* **Execution**

```bash
curl -X POST http://api2.tradelab.fr/advertisers/758/strategies/2114/creatives/192 -H "X-Access-Token: 548d20a8fee9f3b661e633e202fe32c0"
```

* **Response (rf=json_array)**

```json
{
    "advertisers": {
        "758": {
            "strategies": {
                "2114": {
                    "creatives": [
                        {
                            "creative_id": 192,
                            "name": "AUTO_TEST_CREA_SC1",
                            "kit_id": "54",
                            "type": "media",
                            "label": "iab",
                            "secure": 0,
                            "size_id": "3",
                            "utc_created_at": "2016-06-13T13:51:39Z",
                            "utc_updated_at": "0000-00-00T00:00:00Z",
                            "active": 1,
                            "fullName": "MatKit20160610 iab - 300x250 AUTO_TEST_CREA_SC1"
                        }
                    ]
                }
            }
        }
    }
}
```

