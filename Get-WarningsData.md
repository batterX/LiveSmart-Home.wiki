List with the latest inverter warnings / faults

URL: **`http://YOUR_IP_ADDRESS/api.php?get=warningsData&count=COUNT`**

Method: **`GET`**

Request Parameters:
- **`count`** - (`Integer | Optional | Default: 1`) Number of records (rows) requested

Response format: **`JSON`**

---

### Output Example

```
[
    {
        "id": "327",
        "value": "18928",
        "logtime": "2018-08-08 07:28:05"
    },
    {
        "id": "328",
        "value": "17921 17408 17443 18928",
        "logtime": "2018-08-08 12:02:10"
    },
    {
        "id": "329",
        "value": "18928",
        "logtime": "2018-08-08 12:04:35"
    }
]
```

### Output Parameters

- **`id`** - The row number in the WarningsData table

- **`value`** - (`List of Integers`) Space separated list with inverter warnings/faults active at time of the log

- **`logtime`** - (`DateTime`) Date & Time when the warnings were logged.

The inverter warning/fault IDs from the `value` field are documented in the batterX ID Protocol.

---

### Examples

**`JavaScript Example`**

```javascript
$.ajax({
	url: "http://YOUR_IP_ADDRESS/api.php?get=warningsData&count=3",
	success: function(response) {
	    console.log(response);
	}
});
```

**`PHP Example`**

```php
$response = file_get_contents("http://YOUR_IP_ADDRESS/api.php?get=warningsData&count=3");
$jsonArray = json_decode($response, true);
var_dump($jsonArray);
```

**`Python Example`**

```python
import requests
response = requests.get("http://YOUR_IP_ADDRESS/api.php?get=warningsData&count=3")
jsonArray = response.json()
print(jsonArray)
```