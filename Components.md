These are extra `imports` that you can add to your extensions which allows more open-source and flexibility.

## Geolocation
GeoLocation can be loaded using the following code:

**Note: This does require an API key from [IPInfo](https://ipinfo.io/)**
```js
import GeoLocation from '/WebServerAI/assets/AI/js/components/geolocation.js'
const location = new GeoLocation();// IPV4 or "auto"
/*
* @param {String} ipapiKey IP-API key goes here
* @param {String|String[]} [info='*'] Selections go in an array or use "*" for all selections
* @returns {JSON} JSON of IPA info 
*/
location.displayRecords(ipapiKey, info="*");
```

## Security
These are security to inputs that can sanitize and validate certain text

```js
import * as Security from '/WebServerAI/assets/AI/js/components/security.js';
console.log(Security.validate('127.0.0.1',Security.FILTER_VALIDATE_IP)); //Returns 127.0.0.1
```

**Functions:**

**validate **- Returns validated string/int/float/boolean

**sanitize **- Returns sanitized string/int/float/boolean

**Validate Filters:**
<markdown-accessiblity-table data-catalyst=""><table>
<thead>
<tr>
<th>Filter Name</th>
<th>ID</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>FILTER_VALIDATE_INT</td>
<td>257</td>
<td>Make sure the value is a <em>intager</em></td>
</tr>
<tr>
<td>FILTER_VALDATE_BOOLEAN</td>
<td>258</td>
<td>Make sure the value is a <em>boolean</em></td>
</tr>
<tr>
<td>FILTER_VALIDATE_FLOAT</td>
<td>259</td>
<td>Make sure the value is a <em>float</em></td>
</tr>
<tr>
<td>FILTER_VALIDATE_REGEXP</td>
<td>260</td>
<td>Make sure the value is a <em>RegExp</em></td>
</tr>
<tr>
<td>FILTER_VALIDATE_DOMAIN</td>
<td>277</td>
<td>Make sure the value is a <em>Domain</em></td>
</tr>
<tr>
<td>FILTER_VALIDATE_URL</td>
<td>273</td>
<td>Make sure the value is a <em>URL</em></td>
</tr>
<tr>
<td>FILTER_VALIDATE_EMAIL</td>
<td>274</td>
<td>Make sure the value is a <em>Email</em></td>
</tr>
<tr>
<td>FILTER_VALIDATE_IP</td>
<td>275</td>
<td>Make sure the value is a <em>IP</em></td>
</tr>
<tr>
<td>FILTER_VALIDATE_MAC</td>
<td>276</td>
<td>Make sure the value is a <em>MAC Address</em></td>
</tr>
</tbody>
</table></markdown-accessiblity-table>

**Sanitize Filters:**

<markdown-accessiblity-table data-catalyst=""><table>
<thead>
<tr>
<th>Filter Name</th>
<th>ID</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>FILTER_SANITIZE_ADD_SLASHES</td>
<td>523</td>
<td>Adds slashes to special characters</td>
</tr>
<tr>
<td>FILTER_SANITIZE_EMAIL</td>
<td>517</td>
<td>Sanitizes string to a valid email address</td>
</tr>
<tr>
<td>FILTER_SANITIZE_ENCODED</td>
<td>514</td>
<td>Encodes the string</td>
</tr>
<tr>
<td>FILTER_SANITIZE_NUMBER_FLOAT</td>
<td>520</td>
<td>Removes all non-digit characters but keeps <code>+</code>,<code>-</code></td>
</tr>
<tr>
<td>FILTER_SANITIZE_NUMBER_INT</td>
<td>519</td>
<td>Removes all non-digit characters</td>
</tr>
<tr>
<td>FILTER_SANITIZE_SPECIAL_CHARS</td>
<td>515</td>
<td>Converts special characters to <em>HTML Entities</em></td>
</tr>
<tr>
<td>FILTER_SANITIZE_URL</td>
<td>518</td>
<td>Sanitizes string to a valid URL</td>
</tr>
</tbody>
</table></markdown-accessiblity-table>

**Flags:**

<markdown-accessiblity-table data-catalyst=""><table tabindex="0">
<thead>
<tr>
<th>Flag Name</th>
<th>ID</th>
<th>Description</th>
<th>Merge</th>
</tr>
</thead>
<tbody>
<tr>
<td>FILTER_FLAG_ALLOW_FRACTION</td>
<td>4096</td>
<td>Allows <code>.</code> in floats</td>
<td>FILTER_SANITIZE_NUMBER_FLOAT</td>
</tr>
<tr>
<td>FILTER_FLAG_ALLOW_THOUSAND</td>
<td>8192</td>
<td>Allows <code>,</code> in floats</td>
<td>FILTER_SANITIZE_NUMBER_FLOAT</td>
</tr>
<tr>
<td>FILTER_FLAG_ALLOW_SCIENTIFIC</td>
<td>16384</td>
<td>Allows <code>e</code> or <code>E</code> in floats</td>
<td>FILTER_SANITIZE_NUMBER_FLOAT</td>
</tr>
<tr>
<td>FILTER_FLAG_STRIP_LOW</td>
<td>4</td>
<td>Adds slashes to special characters</td>
<td>FILTER_SANITIZE_SPECIAL_CHARS</td>
</tr>
<tr>
<td>FILTER_FLAG_STRIP_HIGH</td>
<td>8</td>
<td>Adds slashes to special characters</td>
<td>FILTER_SANITIZE_SPECIAL_CHARS</td>
</tr>
<tr>
<td>FILTER_FLAG_ENCODE_HIGH</td>
<td>32</td>
<td>Adds slashes to special characters</td>
<td>FILTER_SANITIZE_SPECIAL_CHARS</td>
</tr>
<tr>
<td>FILTER_FLAG_IPV4</td>
<td>1048576</td>
<td>Checks if IP is a <em>IPV4</em></td>
<td>FILTER_VALIDATE_IP</td>
</tr>
<tr>
<td>FILTER_FLAG_IPV6</td>
<td>2097152</td>
<td>Checks if IP is a <em>IPV6</em></td>
<td>FILTER_VALIDATE_IP</td>
</tr>
<tr>
<td>FILTER_FLAG_NO_PRIV_RANGE</td>
<td>8388608</td>
<td>Checks if IP is not in a private range</td>
<td>FILTER_VALIDATE_IP</td>
</tr>
<tr>
<td>FILTER_FLAG_NO_RES_RANGE</td>
<td>4194304</td>
<td>Checks if IP is not in a reserived range</td>
<td>FILTER_VALIDATE_IP</td>
</tr>
</tbody>
</table></markdown-accessiblity-table>

## Events
Process the `wsa-build` events

```js
import Events from '/WebServerAI/assets/AI/js/components/Events.js';
const e = new Events();
/*
   * @param CustomEvent event - CustomEvent List
   * @param String label - What you want to search
   * @return {*|undefined} Returns any value, UNDEFINED if not found
*/
e.get(event, label);
/**
     * Returns array of users statements
     * @param {String} str Users input
     * @returns {Array<String>} List of matching users dbl quotations
*/
e.statement(str);
/**
   * Gets file content
   * @param {String} url Location to get the file content
   * @param {Boolean} [isJSON=false] Converts string to JSON object
   * @param {Boolean} [async=false] Wait until page load
   * @returns {JSON|String}
   */
e.request(url, isJson=false, async=false);
/**
   * Looks up an array to see if value is in-place
   * @param {Array<*>} arr Array to lookup
   * @param {String|Number} index value to look at
   * @returns {Boolean}
   */
e.lookup(arr, index);
/**
   * Returns the output of a certain command from the AI
   * @param {RegExp} eventPattern Check what to 
   * @param {String} str String to check
   * @param {Function|null} [callback=null] Return as a function
   * @returns {RegExpMatchArray|null}
   */
e.cmdLine(eventPattern, str , callback=null);
```

## Utils

```js
import { rgbaToHex, 
    keyboardFocusable, 
    isDecimal, 
    version_compare,
    getInfo,
    isScrollable,
    getInfo,
    HTMLEncoder,
    HTMLDecoder,
    merge,
    uniqid,
    IS_ENABLED,
    //CONST
    VIDEO_PATH,
    AUDIO_PATH,
    IMAGE_PATH,
    SUBTITLE_PATH,
    DS,
    ORGIN} FROM "WebServerAI/assets/AI/js/components/utils.js";
```

RGBA: converts rgb(a)? to hexdecimal
```js
rgbaToHex(rgba);
```

keyboardFocusable: Checks if the element is keyboard-focusable

```js
keyboardFocusable(element);
```

isDecimal: Checks if number is a decimal

```js
isDecimal(number);
```

version_compare: Compares two versions either TRUE/FALSE or -1, 0, or 1

```js
/*
* v1 - version 1
* v2 - version 2
* operator [OPTIONAL] - <, >, <=, >=, =, ==, !=, or <>
*/
version_compare(v1, v2, '=');
```

getInfo: Get extension information based on language

```js
/**
 * Receives the extension information's based on language
 * @param {String} name Extension Name
 * @returns {String} JSON format of the extension
 */
getInfo(name);
```

isScrollable: Checks if an element is scrollable

```js
/**
 * Returns if element is scrollable
 * @param {Element} element Element to check
 * @returns {Number|Array<Number>} -1 if scrollbar is horizontal, 1 if scrollbar is vertical, 0 if no scrollabars are present
 */
isScrollable(elem);
```

HTMLEncoder: Encodes HTML to sanitized string

```js
/**
 * Decode HTML to encoded
 * @param {Array<String>|String} $items 
 * @returns {Array<String>|String} Returns the encoded HTML
 */
HTMLEncoder(name);
```

HTMLDecoder: Decodes sanitized string to HTML string

```js
/**
 * Encoded HTML to decoded
 * @param {Array<String>|String} $items 
 * @returns {Array<String>|String} Returns the decoded HTML
 */
HTMLDecoder($items);
```

merge: Join array items with a character

```js
/**
 * Merges array items with a certain character into 1 item array
 * @param {Array} Arr Array to merge
 * @param {String} mergeWith A character to merge items with
 * @returns {Array} Merges into 1 item array
 */
merge(Arr, mergeWith='');
```

uniqid: Generatates a uniqueID

```js
/**
  * Generate a unique id
  * @param {string} [prefix=''] Prefix to the start of the ID
  * @param {boolean} [more_entropy=false] add more to the list
  * @returns {string}
*/
uniqid(prefix='', more_entropy=false);
```

IS_ENABLED: Checks if the software is enabled

```js
IS_ENABLED();
```

<markdown-accessiblity-table data-catalyst=""><table>
<thead>
<tr>
<th>CONST</th>
<th>VALUE</th>
</tr>
</thead>
<tbody>
<tr>
<td>VIDEO_PATH</td>
<td><code>/WebServerAI/assets/AI/videos</code></td>
</tr>
<tr>
<td>AUDIO_PATH</td>
<td><code>/WebServerAI/assets/AI/audios</code></td>
</tr>
<tr>
<td>IMAGE_PATH</td>
<td><code>/WebServerAI/assets/AI/images</code></td>
</tr>
<tr>
<td>SUBTITLE_PATH</td>
<td><code>/WebServerAI/assets/AI/subtitles</code></td>
</tr>
<tr>
<td>DS</td>
<td><code>/</code></td>
</tr>
<tr>
<td>ORGIN</td>
<td><code>http(s)?//domain/</code></td>
</tr>
</tbody>
</table></markdown-accessiblity-table>