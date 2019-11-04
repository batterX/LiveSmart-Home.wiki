List with the latest inverter warnings / faults

URL: **`http://LIVEX_IP_ADDRESS/api.php?get=warningsdata&from=YYYYMMDD`**

Method: **`GET`**

Request Parameters:
- **`from`** - (`Optional`) Date as `YYYYMMDD`. If empty, return only current active warnings

Response format: **`JSON`**

---

### Output Example

```
[["2019-10-14 11:28:00",[18928]],["2019-10-14 11:28:19",[17921,17408,17443,18928]],["2019-10-14 12:13:33",[18918]]]
```

### Output Parameters

```
[
    [
        "LOGTIME",
        [VALUE, ...]
    ],
    ...
]
```

- **`LOGTIME`** - (`String`) Timestamp when the warnings were logged.

- **`VALUE`** - (`Integer`) Inverter warning/fault active at time of the log

The inverter warning/fault IDs from the `VALUE` fields are documented in the batterX ID Protocol.

---

### Examples

**`JavaScript Example`**

```javascript
$.ajax({
	url: "http://LIVEX_IP_ADDRESS/api.php?get=warningsdata&from=20191014",
	success: function(response) {
	    console.log(response);
	}
});
```

**`PHP Example`**

```php
$response = file_get_contents("http://LIVEX_IP_ADDRESS/api.php?get=warningsdata&from=20191014");
$jsonArray = json_decode($response, true);
var_dump($jsonArray);
```

**`Python Example`**

```python
import requests
response = requests.get("http://LIVEX_IP_ADDRESS/api.php?get=warningsdata&from=20191014")
jsonArray = response.json()
print(jsonArray)
```