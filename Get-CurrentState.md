Return the latest Solar, Input, Output and Battery measurements, updated every ±5 seconds.

URL: **`http://YOUR_IP_ADDRESS/api.php?get=currentState`**

Method: **`GET`**

Response format: **`JSON`**

---

### Output Example

```json
{"logtime":"2018-10-10 09:12:27","273":{"1":23430},"305":{"1":-596},"337":{"1":-1397},"353":{"1":-1397},"354":{"1":5000},"369":{"1":33},"2833":{"0":23444},"2865":{"0":536},"2897":{"0":-1176,"3":-1000,"2":1220},"2913":{"0":-1176,"3":-1000,"2":1220},"1297":{"1":23410},"1329":{"1":0},"1361":{"1":0},"1377":{"1":0},"1378":{"1":4999},"1042":{"1":5400},"1058":{"1":0},"1074":{"1":100},"1121":{"1":0},"1553":{"1":24800},"1569":{"1":572},"1617":{"1":1397},"1554":{"1":0},"1570":{"1":0},"1618":{"1":0},"1634":{"0":1397},"2321":{"1":0,"2":0,"3":0,"4":0},"2325":{"1":0,"2":0,"3":0,"4":0},"2337":{"1":0,"2":0,"3":0,"4":0},"2465":{"1":1,"2":1,"3":1,"4":1}}
```

### Output Parameters

```
{
    "logtime": "LOGTIME",
    "TYPE": {
        "ENTITY": VALUE,
        ...
    },
    ...
}
```

- **`LOGTIME`** - (`String`) Date & Time when the measurements were logged  
  *(Format: `YYYY-MM-DD hh:mm:ss`)*

- **`TYPE`, `ENTITY`** - (`Integers`) Identifiers for the type of measurement  
  *All `types` and `entities` are documented in our ID Protocol*

-  **`VALUE`** - (`Integer`) Measured value

---

### Examples

**`JavaScript Example`**

```javascript
$.ajax({
	url: "http://YOUR_IP_ADDRESS/api.php?get=currentState",
	success: function(response) {
	    console.log(response);
            alert("Total Solar Power: " + response["1634"]["0"] + " W");
	}
});
```

**`PHP Example`**

```php
$response = file_get_contents("http://192.168.178.234/api.php?get=currentState");
$jsonObject = json_decode($response, true);
echo "Total Solar Power: " . $jsonObject["1634"]["0"] . " W";
```

**`Python Example`**

```python
import requests
response = requests.get("http://YOUR_IP_ADDRESS/api.php?get=currentState")
jsonObject = response.json()
print(jsonObject)
print("Total Solar Power: " + str(jsonObject["1634"]["0"]) + " W")
```