List with all settings that have been set on the Live&Smart, including internal inverter parameters

URL: **`http://YOUR_IP_ADDRESS/api.php?get=settings`**

Method: **`GET`**

Response format: **`JSON`**

---

### Output Example

```
{
    "VAR_NAME": {
        "ENTITY": {
            "VarName": "VAR_NAME",
            "entity": "ENTITY",
            "Name": "NAME",
            "InUse": "IN_USE",
            "Mode": "MODE",
            "V1": "VALUE_1",
            "V2": "VALUE_2",
            "V3": "VALUE_3",
            "V4": "VALUE_4",
            "V5": "VALUE_5",
            "V6": "VALUE_6",
            "S1": "STRING_1",
            "S2": "STRING_2",
            "UpDateTime": "UPDATE_TIME"
        },
        ...
    },
    ...
}
```

### Output Parameters

- **`VarName`**, **`entity`** - (`String`, `Integer`) Identifiers for the type of setting  
  *All `VarNames` and `entities` are documented in the batterX ID Protocol*

- **`Name`** - (`String`) User-defined label for the setting

- **`InUse`**, **`Mode`**, **`V1`**, **`V2`**, **`V3`**, **`V4`**, **`V5`**, **`V6`** - (`Integers`) Documented in the batterX ID Protocol

- **`S1`**, **`S2`** - (`Strings`) Documented in the batterX ID Protocol

---

### Examples

**`JavaScript Example`**

```javascript
$.ajax({
	url: "http://YOUR_IP_ADDRESS/api.php?get=settings",
	success: function(response) {
	    console.log(response);
	}
});
```

**`PHP Example`**

```php
$response = file_get_contents("http://YOUR_IP_ADDRESS/api.php?get=settings");
$jsonObject = json_decode($response, true);
var_dump($jsonObject);
```

**`Python Example`**

```python
import requests
response = requests.get("http://YOUR_IP_ADDRESS/api.php?get=settings")
jsonObject = response.json()
print(jsonObject)
```