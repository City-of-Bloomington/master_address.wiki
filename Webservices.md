# Webservice API Reference

## Output formats
If no output format is specified, you will receive HTML. This means you can try out the webservice in your browser to get a feel for how it works.  Unless specified, the only other supported output format is JSON.

## Address Parse
Parses a street address string into parts
```
GET /addresses/parse
```
### Parameters
Parameter | Type | Description
--------- | ---- | -----------
address   | string | Full street address string
format    | string | Request output format

### Response
If successful, this method returns a [ParseResponse](https://github.com/City-of-Bloomington/master_address/blob/master/src/Domain/Addresses/UseCases/Parse/ParseResponse.php).
Null values will be left out of the response.
```json
{
    "street_number_prefix": "",
    "street_number"       : "",
    "street_number_suffix": "",
    "direction"           : "",
    "street_name"         : "",
    "streetType"          : "",
    "postDirection"       : "",
    "subunitType"         : "",
    "subunitIdentifier"   : "",
    "city"                : "",
    "state"               : "",
    "zip"                 : "",
    "zipplus4"            : ""
}
```



## Address Search
Search for addresses using wildcard matching for each of the address components. The address query will be parsed and a wildcard attached to each part.

Subunits are not returned.  For details about a subunit, use the Address Info query.

### HTTP request
```
GET /addresses
```

### Parameters
Parameter | Type | Description
--------- | ---- | -----------
address   | string | Full street address string
format    | string | Requested output format

### Example
```
GET /address?address=40 Mort
```

```sql
select * from address where street_number like '40%' and street_name like 'Mort%'
```

### Response
Returns an array of [Address](https://github.com/City-of-Bloomington/master_address/blob/master/src/Domain/Addresses/Entities/Address.php) entities that match the search query.
```json
[
    {
        "id": 4500,
        "street_number_prefix": null,
        "street_number": 400,
        "street_number_suffix": null,
        "address2": null,
        "address_type": "Street",
        "street_id": 1417,
        "jurisdiction_id": 1,
        "township_id": 5,
        "subdivision_id": null,
        "plat_id": null,
        "section": "33",
        "quarter_section": "SW",
        "plat_lot_number": null,
        "city": "Bloomington",
        "state": "IN",
        "zip": 47404,
        "zipplus4": 3734,
        "state_plane_x": 3107950,
        "state_plane_y": 1428710,
        "latitude": 39.1696,
        "longitude": -86.5359,
        "usng": null,
        "notes": null,
        "jurisdiction_name": "Bloomington",
        "plat_name": null,
        "township_name": "Bloomington",
        "subdivision_name": null,
        "street_direction": "N",
        "street_name": "Morton",
        "street_post_direction": null,
        "street_suffix_code": "ST",
        "status": "current",
        "subunit_count": 0,
        "streetAddress": "400 N Morton ST"
    }
]
```

## Address Info
Return detailed information about a single address.  This includes [Location](https://github.com/City-of-Bloomington/master_address/blob/master/src/Domain/Locations/Entities/Location.php), [Subunit](https://github.com/City-of-Bloomington/master_address/blob/master/src/Domain/Subunits/Entities/Subunit.php), and Purpose entities.

### HTTP request
```
GET /addresses/address_id
```

### Parameters
Parameter  | Type   | Description
---------  | ----   | -----------
address_id | int    | ID for address record
format     | string | Requested output format

### Response
Returns an [AddressInfoResponse](https://github.com/City-of-Bloomington/master_address/blob/master/src/Domain/Addresses/UseCases/Info/InfoResponse.php)
```JSON
{
    "address": {
        "id": 4501,
        "street_number_prefix": null,
        "street_number": 401,
        "street_number_suffix": null,
        "address2": null,
        "address_type": "Street",
        "street_id": 1417,
        "jurisdiction_id": 1,
        "township_id": 5,
        "subdivision_id": null,
        "plat_id": null,
        "section": "33",
        "quarter_section": "SW",
        "plat_lot_number": null,
        "city": "Bloomington",
        "state": "IN",
        "zip": 47404,
        "zipplus4": 3729,
        "state_plane_x": 3107700,
        "state_plane_y": 1428810,
        "latitude": 39.1699,
        "longitude": -86.5368,
        "usng": null,
        "notes": null,
        "jurisdiction_name": "Bloomington",
        "plat_name": null,
        "township_name": "Bloomington",
        "subdivision_name": null,
        "street_direction": "N",
        "street_name": "Morton",
        "street_post_direction": null,
        "street_suffix_code": "ST",
        "status": "current",
        "streetAddress": "401 N Morton ST"
    },
    "locations": [
        {
            "location_id": 5008,
            "type_id": 6,
            "address_id": 4501,
            "subunit_id": null,
            "mailable": true,
            "occupiable": true,
            "group_quarter": null,
            "active": true,
            "status": "current",
            "type_code": "GV",
            "type_name": "Government",
            "trash_day": null,
            "recycle_week": null,
            "address": "401 N Morton ST",
            "subunit": ""
        }
    ],
    "purposes": [
        {
            "id": 6,
            "name": "BLOOMINGTON CITY COUNCIL DISTRICT 6",
            "purpose_type": "CITY COUNCIL DISTRICT"
        },
        {
            "id": 7,
            "name": "BLOOMINGTON URBAN ENTERPRISE ZONE",
            "purpose_type": "ECONOMIC DEVELOPMENT AREA"
        },
        {
            "id": 49,
            "name": "West Side National Register Historic District",
            "purpose_type": "HISTORIC DISTRICT"
        },
        {
            "id": 127,
            "name": "DOWNTOWN TIF",
            "purpose_type": "ECONOMIC DEVELOPMENT AREA"
        },
        {
            "id": 275,
            "name": "BEAD",
            "purpose_type": "ECONOMIC DEVELOPMENT AREA"
        },
        {
            "id": 477,
            "name": "Showers Brothers Furniture Complex Local Historic District",
            "purpose_type": "HISTORIC DISTRICT"
        }
    ],
    "subunits": [
        {
            "id": 16506,
            "address_id": 4501,
            "type_id": 21,
            "identifier": "110",
            "notes": null,
            "state_plane_x": 3107710,
            "state_plane_y": 1428700,
            "latitude": 39.1696,
            "longitude": -86.5368,
            "usng": null,
            "status": "current",
            "type_code": "STE",
            "type_name": "SUITE"
        },
        {
            "id": 16507,
            "address_id": 4501,
            "type_id": 21,
            "identifier": "115",
            "notes": null,
            "state_plane_x": 3107720,
            "state_plane_y": 1428700,
            "latitude": 39.1696,
            "longitude": -86.5367,
            "usng": null,
            "status": "current",
            "type_code": "STE",
            "type_name": "SUITE"
        },
        {
            "id": 16508,
            "address_id": 4501,
            "type_id": 21,
            "identifier": "120",
            "notes": null,
            "state_plane_x": 3107730,
            "state_plane_y": 1428700,
            "latitude": 39.1696,
            "longitude": -86.5367,
            "usng": null,
            "status": "current",
            "type_code": "STE",
            "type_name": "SUITE"
        },
        {
            "id": 16509,
            "address_id": 4501,
            "type_id": 21,
            "identifier": "130",
            "notes": null,
            "state_plane_x": 3107730,
            "state_plane_y": 1428710,
            "latitude": 39.1697,
            "longitude": -86.5367,
            "usng": null,
            "status": "current",
            "type_code": "STE",
            "type_name": "SUITE"
        },
        {
            "id": 16510,
            "address_id": 4501,
            "type_id": 21,
            "identifier": "135",
            "notes": null,
            "state_plane_x": 3107730,
            "state_plane_y": 1428730,
            "latitude": 39.1697,
            "longitude": -86.5367,
            "usng": null,
            "status": "current",
            "type_code": "STE",
            "type_name": "SUITE"
        },
        {
            "id": 16511,
            "address_id": 4501,
            "type_id": 21,
            "identifier": "150",
            "notes": null,
            "state_plane_x": 3107740,
            "state_plane_y": 1428740,
            "latitude": 39.1697,
            "longitude": -86.5367,
            "usng": null,
            "status": "current",
            "type_code": "STE",
            "type_name": "SUITE"
        },
        {
            "id": 16512,
            "address_id": 4501,
            "type_id": 21,
            "identifier": "160",
            "notes": null,
            "state_plane_x": 3107740,
            "state_plane_y": 1428750,
            "latitude": 39.1697,
            "longitude": -86.5367,
            "usng": null,
            "status": "current",
            "type_code": "STE",
            "type_name": "SUITE"
        },
        {
            "id": 10416,
            "address_id": 4501,
            "type_id": 21,
            "identifier": "210",
            "notes": null,
            "state_plane_x": 3107740,
            "state_plane_y": 1428880,
            "latitude": 39.1701,
            "longitude": -86.5367,
            "usng": null,
            "status": "current",
            "type_code": "STE",
            "type_name": "SUITE"
        },
        {
            "id": 16513,
            "address_id": 4501,
            "type_id": 21,
            "identifier": "220",
            "notes": null,
            "state_plane_x": 3107740,
            "state_plane_y": 1428760,
            "latitude": 39.1698,
            "longitude": -86.5367,
            "usng": null,
            "status": "current",
            "type_code": "STE",
            "type_name": "SUITE"
        },
        {
            "id": 16514,
            "address_id": 4501,
            "type_id": 21,
            "identifier": "230",
            "notes": null,
            "state_plane_x": 3107750,
            "state_plane_y": 1428760,
            "latitude": 39.1698,
            "longitude": -86.5366,
            "usng": null,
            "status": "current",
            "type_code": "STE",
            "type_name": "SUITE"
        },
        {
            "id": 16515,
            "address_id": 4501,
            "type_id": 21,
            "identifier": "240",
            "notes": null,
            "state_plane_x": 3107750,
            "state_plane_y": 1428770,
            "latitude": 39.1698,
            "longitude": -86.5366,
            "usng": null,
            "status": "current",
            "type_code": "STE",
            "type_name": "SUITE"
        },
        {
            "id": 15066,
            "address_id": 4501,
            "type_id": 21,
            "identifier": "250",
            "notes": "Parks & Recreation Department",
            "state_plane_x": 3107630,
            "state_plane_y": 1428940,
            "latitude": 39.1703,
            "longitude": -86.5371,
            "usng": null,
            "status": "current",
            "type_code": "STE",
            "type_name": "SUITE"
        },
        {
            "id": 16516,
            "address_id": 4501,
            "type_id": 21,
            "identifier": "260",
            "notes": null,
            "state_plane_x": 3107750,
            "state_plane_y": 1428780,
            "latitude": 39.1698,
            "longitude": -86.5366,
            "usng": null,
            "status": "current",
            "type_code": "STE",
            "type_name": "SUITE"
        }
    ],
    "changeLog": {
        "entries": [],
        "total": null,
        "errors": null
    },
    "statusLog": [
        {
            "id": 2158,
            "status": "current",
            "start_date": {
                "date": "2000-01-01 00:00:00.000000",
                "timezone_type": 3,
                "timezone": "America\/Indiana\/Indianapolis"
            },
            "end_date": null
        }
    ],
    "errors": []
}
```
