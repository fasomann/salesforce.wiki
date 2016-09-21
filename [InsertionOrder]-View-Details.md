

### URL

http://api2.tradelab.fr/advertisers/$advertiserId/insertionorders/$insertionorderId

### Description

Get the details of an insertion order. The default dsp where the insertion order is searched in is appnexus.

### Method

GET

### Headers

X-Access-Token

### Query string parameters

 * rf = json_array|json_hash (default to json_array)

    Flavor for response formatting (rf = response format)

 * dsp = appnexus|dbm (default to appnexus)

    Name of DSP to search for the insertion order

 * lineitems = true|false (default 'false')

    List line items of the insertion order in the resulting data

### HTTP error codes

 * 403: The currently logged user cannot access the advertiser data.
 * 404: The advertiser / insertion order does not exist.
 * 500: Error with database access or other internal issue.

### Example (IO appnexus en cours)

* **Execution (rf=json_array)**

```bash
curl -X GET -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/486/insertionorders/206308"
```

* **Response**

```json
{
    "insertion_orders": [
        {
            "id": "206308",
            "advertiser_id": "486",
            "dsp": "appnexus",
            "name": "OI_Futuroscope_France_May15",
            "start": "2015-05-01 00:00:00",
            "end": "2015-05-31 23:59:59",
            "budget": "28800",
            "status": "active",
            "days_total": 31,
            "days_elapsed": 21,
            "days_remaining": 10,
            "longterm":false
        }
    ]
}
```

* **Execution (rf=json_hash)**

```bash
curl -X GET -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/486/insertionorders/206308?rf=json_hash"
```

* **Response**

```json
{
    "insertion_orders": {
        "206308": {
            "id": "206308",
            "advertiser_id": "486",
            "dsp": "appnexus",
            "name": "OI_Futuroscope_France_May15",
            "start": "2015-05-01 00:00:00",
            "end": "2015-05-31 23:59:59",
            "budget": "28800",
            "status": "active",
            "days_total": 31,
            "days_elapsed": 21,
            "days_remaining": 10,
            "longterm":false
        }
    }
}
```

### Example (IO appnexus terminé)

* **Execution (rf=json_array)**

```bash
curl -X GET -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/486/insertionorders/94687"
```

* **Response**

```json
{
    "insertion_orders": [
        {
            "id": "94687",
            "advertiser_id": "486",
            "dsp": "appnexus",
            "name": "OI Futuroscope In banner",
            "start": "2013-12-06 00:00:00",
            "end": "2014-07-06 23:59:59",
            "budget": "89816",
            "status": "inactive",
            "days_total": 213,
            "days_elapsed": 213,
            "days_remaining": 0,
            "longterm":false
        }
    ]
}
```

### Example (IO appnexus futur)

* **Execution (rf=json_array)**

```bash
curl -H "X-Access-Token: 905d7e4f2f8e1b5db7a1a7f83064c2d1" "http://api2.tradelab.fr/advertisers/32/insertionorders/214215"
```

* **Response**

```json
{
    "insertion_orders": [
        {
            "id": "214215",
            "advertiser_id": "32",
            "dsp": "appnexus",
            "name": "OI_SPEEDY_REPEAT_Perf_IAB_Jun15",
            "start": "2015-06-01 00:00:00",
            "end": "2015-06-30 23:59:59",
            "budget": "3500",
            "status": "active",
            "days_total": 30,
            "days_elapsed": 0,
            "days_remaining": 30,
            "days_beforeStart": 5,
            "longterm": false
        }
    ]
}
```

### Example (IO DBM)

* **Execution (rf=json_array)**

```bash
curl -X GET -H "X-Access-Token: a34b71273369a24bcf1186db14b4c195" "http://api2.tradelab.fr/advertisers/758/insertionorders/1486340?dsp=dbm"
```

* **Response**

```json
{
  "insertion_orders": [
    {
      "id": "1486340",
      "advertiser_id": "758",
      "dsp": "dbm",
      "name": "OI FNAC DEC 2014",
      "budget": 17500,
      "budget_type": "Amount",
      "start": "2014-12-11 00:00:00",
      "end": "2014-12-24 23:59:00",
      "days_total": 14,
      "days_elapsed": 14,
      "days_remaining": 0
    }
  ]
}
```


### Example (IO invalid - missing dsp)

* **Execution (rf=json_array)**

```bash
curl -X GET -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/486/insertionorders/1555013"
```

* **Response**

```json
{
    "insertion_orders": [ ]
}
```

### Example (avec line items)

* **Execution**

```bash
curl -X GET -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/486/insertionorders/206308?lineitems=true"
```

* **Response**

```json
{
    "insertion_orders": [
        {
            "id": "206308",
            "advertiser_id": "486",
            "dsp": "appnexus",
            "name": "OI_Futuroscope_France_May15",
            "start": "2015-05-01 00:00:00",
            "end": "2015-05-31 23:59:59",
            "budget": "28208",
            "status": "active",
            "days_total": 31,
            "days_elapsed": 27,
            "days_remaining": 4,
            "longterm": false,
            "line_item_ids": [
                "1575394",
                "1575486",
                "1669927",
                "1695792",
                "1695808",
                "1736497",
                "1876212",
                "1928081"
            ]
        }
    ]
}
```

