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
