Send commands to the liveX. Control everything, from outputs to almost all internal inverter parameters. Currently only one command per request can be sent.

URL: **`http://LIVEX_IP_ADDRESS/api.php?set=command&type=TYPE&entity=ENTITY&text1=TEXT1&text2=TEXT2`**

Method: **`GET`**

Request Parameters:

- **`type`** - (`Integer | Required`) Command identifier, documented in the batterX ID Protocol

- **`entity`** - (`Integer | Optional | Default: 0`) Command identifier, documented in the batterX ID Protocol

- **`text1`**, **`text2`** - (`Strings | Optional | Default: ""`) Documented in the batterX ID Protocol

Response format: **`BOOLEAN`**

---

### Output Example

```
1
```

Returns **`1`** when command is added to the queue.  
***Note:** This does not mean that the command has been executed, you will need to manually confirm that.*

Returns empty string when command could not be inserted in the queue.

---

### Examples

**`JavaScript Example`**

```javascript
$.ajax({
    url: "http://LIVEX_IP_ADDRESS/api.php?set=command&type=20736&text1=1&text2=1",
    success: function(response) {
        console.log(response);
    }
});
```

**`PHP Example`**

```php
$response = file_get_contents("http://LIVEX_IP_ADDRESS/api.php?set=command&type=20736&text1=1&text2=1");
var_dump($response);
```

**`Python Example`**

```python
import requests
response = requests.get("http://LIVEX_IP_ADDRESS/api.php?set=command&type=20736&text1=1&text2=1")
print(response)
```