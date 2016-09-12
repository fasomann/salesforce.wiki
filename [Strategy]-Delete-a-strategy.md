

DEPRECATED: the ressource must not be deleted.

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/scenarios/{scenarioId}/strategies/{strategyId}

### Description

Delete a strategy for the currently logged user.

### Method

DELETE

### Headers

X-Access-Token

### HTTP error codes

 * 404: The advertiser, the scenario or the operation does not exist.
 * 400: If the scenario and the advertiser are not linked.
 * 400: If the strategy and the scenario are not linked.
 * 403: The currently logged user cannot access the service or does not have the rights to delete the strategy.
 * 500: Error with database access or other internal issue.

### Example

```bash
curl -X DELETE -H "X-Access-Token: <token>" "http://api2.tradelab.fr/advertisers/897/scenarios/50/strategies/11"
```

```json
{
  "strategies": {
    "deleted": [
      11
    ]
  }
}
```

