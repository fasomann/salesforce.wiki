

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/strategies/{strategyId}/creatives/{creativeId}

### Description

Unind a creative from a strategy.

Only Account Saas can use this service.

### Method

DELETE

### Headers

X-Access-Token

X-UI

### HTTP codes

 * 200: binding deleted with success.
 * 404: If the advertiser, strategy, creative, or the binding do not exist.
 * 403: The currently logged user cannot access the service.
 * 500: Error with database access or other internal issue.

### Example

* **Execution**

```bash
curl -X DELETE http://api2.tradelab.fr/advertisers/758/strategies/2114/creatives/192 -H "X-Access-Token: 548d20a8fee9f3b661e633e202fe32c0"
```

* **Response (rf=json_array)**

```json
{
    "advertisers": {
        "758": {
            "strategies": {
                "2114": {
                    "creatives": []
                }
            }
        }
    }
}
```

