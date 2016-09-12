

DEPRECATED: the ressource must not be deleted.

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/scenarios/{scenarioId}

### Description

Delete a scenario of the currently logged user.

### Method

DELETE

### Headers

X-Access-Token

### HTTP error codes

 * 403: The currently logged user cannot access the service or does not have the rights to delete the scenario.
 * 404: The advertiser or the scenario does not exist and cannot be deleted.
 * 500: Error with database access or other internal issue.

### Example

```bash
curl -X DELETE -H "X-Access-Token: 2edea2d97af82b307d15defb60fe06d0" "http://api2.tradelab.fr/advertisers/897/scenarios/92"
```

```json
{
  "advertisers": {
    "897": {
      "scenario": {
        "deleted": 92
      }
    }
  }
}
```

