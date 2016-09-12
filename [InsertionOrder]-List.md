

### URL

http://api2.tradelab.fr/advertisers/$advertiserId/insertionorders

### Description

List all insertion orders of an advertiser. The list can be filtered with various parameters.

### Method

GET

### Headers

X-Access-Token

### Query string parameters

 * rf = json_array|json_hash (default to json_array)

    Flavor for response formatting (rf = response format)

* status = active|future[inactive|any(default 'active')

    Filter by status (appnexus only): active only ('active'), active+start in the future ('future'), active+inactive ('all')

* longterm = true|false|any (default 'any')

    Filter by longterm condition (appnexus only)

* orderBy (string) (default `urgency_DESC`)

    Sort the list of insertion orders against a criteria. List of criteria and associated values are

    - `name_ASC` : sort by name of insertion orders, A to Z.
    - `age_DESC` : sort by start date of insertion orders, oldest to most recent.
    - `urgency_DESC` : sort by end date of insertion orders for non-ended insertion orders, from least number of days before end to most remaining days before end. Ended insertion orders are returned after, from the least number of days after end to the most number of days after end.
    - `budget_DESC` : sort by budget of insertion orders, biggest budget to smallest budget.
    - `id_ASC` : sort by identifier of insertion orders, smallest to biggest (equivalent to creation date ordering).

* psizeApn = 1-100 (default 20)

    Pagination: the maximum number of results returned in the response for Appnexus insertion orders.

* pcursorApn = (integer) (default 0)

    Pagination: the offset of the first result returned in the response for Appnexus insertion orders.

* psizeDbm = 1-100 (default 20)

    Pagination: the maximum number of results returned in the response for Dbm insertion orders.


* pcursorDbm = (integer) (default 0)

    Pagination: the offset of the first result returned in the response for Dbm insertion orders.

### HTTP error codes

 * 403: The currently logged user cannot access the advertiser data.
 * 404: The advertiser does not exist.
 * 500: Error with database access or other internal issue.

### Example (Maison d'en France) - IO Appnexus seulement

* **Execution (rf=json_array)**

```bash
curl -X GET -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/306/insertionorders?status=any"
```

* **Response**

```json
{
    "insertion_orders": {
        "appnexus": [
            {
                "id": "49669",
                "name": "Campagne Juin 2013"
            },
            {
                "id": "53630",
                "name": "Campagne Juillet 2013"
            },
            {
                "id": "62540",
                "name": "Campagne Septembre 2013"
            },
            {
                "id": "77774",
                "name": "Campagne Octobre 2013"
            },
            {
                "id": "83659",
                "name": "Campagne Novembre 2013"
            },
            {
                "id": "93145",
                "name": "Campagne Décembre 2013"
            },
            {
                "id": "107608",
                "name": "Campagne Fevrier 2014"
            },
            {
                "id": "111440",
                "name": "Campagne Mars"
            },
            {
                "id": "118097",
                "name": "Campagne Avril"
            },
            {
                "id": "124676",
                "name": "Campagne Mai"
            },
            {
                "id": "126977",
                "name": "Campagne Juin 2014"
            },
            {
                "id": "138953",
                "name": "Campagne juillet 2014"
            },
            {
                "id": "156000",
                "name": "Maison d en France Setp-dec 2014"
            },
            {
                "id": "178644",
                "name": "Maison d en France - Janvier 2015"
            },
            {
                "id": "185107",
                "name": "MDF Février 2015"
            },
            {
                "id": "190925",
                "name": "MDF Mars 2015"
            },
            {
                "id": "200606",
                "name": "MDF Avril 2015"
            },
            {
                "id": "206908",
                "name": "OI_MaisonsdenFrance_lead_May15_LongTerm"
            }
        ]
    },
     "pagination": {
        "appnexus": {
            "size": 20,
            "cursor": 0,
            "nextCursor": null,
            "prevCursor":null,
            "total": 18
        },
        "dbm": {
            "size": 20,
            "cursor": 0,
            "nextCursor": null,
            "prevCursor":null,
            "total": 0
        }
    }
}
```

* **Execution (rf=json_hash)**

```bash
curl -X GET -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/306/insertionorders?rf=json_hash&status=any"
```

* **Response**

```json
{
    "insertion_orders": {
        "appnexus": {
            "49669": "Campagne Juin 2013",
            "53630": "Campagne Juillet 2013",
            "62540": "Campagne Septembre 2013",
            "77774": "Campagne Octobre 2013",
            "83659": "Campagne Novembre 2013",
            "93145": "Campagne Décembre 2013",
            "107608": "Campagne Fevrier 2014",
            "111440": "Campagne Mars",
            "118097": "Campagne Avril",
            "124676": "Campagne Mai",
            "126977": "Campagne Juin 2014",
            "138953": "Campagne juillet 2014",
            "156000": "Maison d en France Setp-dec 2014",
            "178644": "Maison d en France - Janvier 2015",
            "185107": "MDF Février 2015",
            "190925": "MDF Mars 2015",
            "200606": "MDF Avril 2015",
            "206908": "OI_MaisonsdenFrance_lead_May15_LongTerm"
        }
    },
     "pagination": {
        "appnexus": {
            "size": 20,
            "cursor": 0,
            "nextCursor": null,
            "prevCursor":null,
            "total": 18
        },
        "dbm": {
            "size": 20,
            "cursor": 0,
            "nextCursor": null,
            "prevCursor":null,
            "total": 0
        }
    }
}
```

### Example (Futuroscope) - IO Appnexus + IO DBM

* **Execution (rf=json_array)**

```bash
curl -X GET -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/486/insertionorders&status=any"
```

* **Response**

```json
{
    "insertion_orders": {
        "appnexus": [
            {
                "id": "94687",
                "name": "OI Futuroscope In banner"
            },
            {
                "id": "95379",
                "name": "OI Futuroscope Expand"
            },
            {
                "id": "95380",
                "name": "OI Futuroscope IAB +  FBX"
            },
            {
                "id": "140307",
                "name": "OI Futuroscope été 2014"
            },
            {
                "id": "171255",
                "name": "OI TEST Futuroscope"
            },
            {
                "id": "173543",
                "name": "Futuroscope dec 2014"
            },
            {
                "id": "181967",
                "name": "Futuroscope Janv 2015"
            },
            {
                "id": "185288",
                "name": "Futuroscope Fev 2015"
            },
            {
                "id": "190924",
                "name": "Futuroscope Mars 2015"
            },
            {
                "id": "197255",
                "name": "PA MMAA v2"
            },
            {
                "id": "197889",
                "name": "Futuroscope Suisse"
            },
            {
                "id": "197892",
                "name": "Futuroscope Belgique - Luxembourg"
            },
            {
                "id": "199369",
                "name": "Futuroscope Avril 2015"
            },
            {
                "id": "201130",
                "name": "Futuroscope Native"
            },
            {
                "id": "206308",
                "name": "OI_Futuroscope_France_May15"
            },
            {
                "id": "213404",
                "name": "OI_Futuroscope_Espagne_May-Jun15"
            }
        ],
        "dbm": [
            {
                "id": "1555013",
                "name": "Futuroscope preroll 2015"
            },
            {
                "id": "1658060",
                "name": "Habillage Preroll"
            },
            {
                "id": "1670465",
                "name": "Futuroscope IPTV"
            }
        ]
    },
     "pagination": {
        "appnexus": {
            "size": 20,
            "cursor": 0,
            "nextCursor": null,
            "prevCursor":null,
            "total": 16
        },
        "dbm": {
            "size": 20,
            "cursor": 0,
            "nextCursor": null,
            "prevCursor":null,
            "total": 3
        }
    }
}
```

* **Execution (rf=json_hash)**

```bash
curl -X GET -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/advertisers/486/insertionorders?rf=json_hash&status=any"
```

* **Response**

```json
{
    "insertion_orders": {
        "appnexus": {
            "94687": "OI Futuroscope In banner",
            "95379": "OI Futuroscope Expand",
            "95380": "OI Futuroscope IAB +  FBX",
            "140307": "OI Futuroscope été 2014",
            "171255": "OI TEST Futuroscope",
            "173543": "Futuroscope dec 2014",
            "181967": "Futuroscope Janv 2015",
            "185288": "Futuroscope Fev 2015",
            "190924": "Futuroscope Mars 2015",
            "197255": "PA MMAA v2",
            "197889": "Futuroscope Suisse",
            "197892": "Futuroscope Belgique - Luxembourg",
            "199369": "Futuroscope Avril 2015",
            "201130": "Futuroscope Native",
            "206308": "OI_Futuroscope_France_May15",
            "213404": "OI_Futuroscope_Espagne_May-Jun15"
        },
        "dbm": {
            "1555013": "Futuroscope preroll 2015",
            "1658060": "Habillage Preroll",
            "1670465": "Futuroscope IPTV"
        }
    },
     "pagination": {
        "appnexus": {
            "size": 20,
            "cursor": 0,
            "nextCursor": null,
            "prevCursor":null,
            "total": 16
        },
        "dbm": {
            "size": 20,
            "cursor": 0,
            "nextCursor": null,
            "prevCursor":null,
            "total": 3
        }
    }
}
```

