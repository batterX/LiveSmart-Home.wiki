List with all settings that have been set on the liveX, including internal inverter parameters

URL: **`http://LIVEX_IP_ADDRESS/api.php?get=settings`**

Method: **`GET`**

Response format: **`JSON`**

---

### Output Example

```
{
    "VAR_NAME": {
        "ENTITY": {
            "varname": "VAR_NAME",
            "entity": ENTITY,
            "name": "NAME",
            "inuse": IN_USE,
            "mode": MODE,
            "v1": VALUE_1,
            "v2": VALUE_2,
            "v3": VALUE_3,
            "v4": VALUE_4,
            "v5": VALUE_5,
            "v6": VALUE_6,
            "s1": "STRING_1",
            "s2": "STRING_2",
            "updatetime": "UPDATE_TIME"
        },
        ...
    },
    ...
}
```

### Output Parameters

- **`varname`**, **`entity`** - (`String`, `Integer`) Identifiers for the type of setting  
  *All `varnames` and `entities` are documented in the batterX ID Protocol*

- **`name`** - (`String`) User-defined label for the setting

- **`inuse`**, **`mode`**, **`v1`**, **`v2`**, **`v3`**, **`v4`**, **`v5`**, **`v6`** - (`Integers`) Documented in the batterX ID Protocol

- **`s1`**, **`s2`** - (`Strings`) Documented in the batterX ID Protocol

---

### Examples

**`JavaScript Example`**

```javascript
$.ajax({
	url: "http://LIVEX_IP_ADDRESS/api.php?get=settings",
	success: function(response) {
	    console.log(response);
	}
});
```

**`PHP Example`**

```php
$response = file_get_contents("http://LIVEX_IP_ADDRESS/api.php?get=settings");
$jsonObject = json_decode($response, true);
var_dump($jsonObject);
```

**`Python Example`**

```python
import requests
response = requests.get("http://LIVEX_IP_ADDRESS/api.php?get=settings")
jsonObject = response.json()
print(jsonObject)
```