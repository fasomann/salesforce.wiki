

Deprecated : this endpoint must edit the status but it deletes the ressource for the moment.

### URL

http://api2.tradelab.fr/advertisers/{advertiserId}/operations/{operationId}


### Description

Delete an operation for the currently logged user.

### Method

DELETE

### Headers

X-Access-Token

### HTTP error codes

 * 400: If the operation is not linked to the advertiser.
 * 403: The currently logged user cannot access the service or does not have the rights to delete the operation.
 * 404: The advertiser or the operation does not exist and cannot be deleted.
 * 500: Error with database access or other internal issue.

### Example

```bash
curl -X DELETE -H "X-Access-Token: <token>" "http://api2.tradelab.fr/advertisers/897/operations/92"
```

```json
{
  "advertisers": {
    "897": {
      "operation": {
        "deleted": 92
      }
    }
  }
}
```

