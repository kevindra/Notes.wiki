# [request](https://www.npmjs.com/package/request)

**Installing:**
```bash
npm i request --save
npm i @types/request --save # for typescript
```

**Importing:**

```javascript
var request = require('request') // JS
import request from 'request' // TS
```
## GET
```javascript
...
    const options = {
      "https://myurl.com", // url
      {..}, // query params
      {..}, // headers
      gzip: true, // This setting allows the client to decompress the data, if server uses gzip
      json: true // Parse the http raw response into a json object
    }

    return await new Promise((resolve, reject) => {
      request(options, (err, res, body) => {
        if (err) {
          reject(err);
        }
        resolve(body); // body is already parsed into JSON object, no need to JSON.parse(body)
      });
    })
...
```

## POST
### POST JSON
```javascript
var myJSONObject = { ... };
request({
    url: "http://josiahchoi.com/myjson",
    method: "POST",
    json: true,   // <--Very important!!!
    body: myJSONObject
}, function (error, response, body){
    console.log(response);
});
```
### POST xml
```javascript
var myXMLText = '<xml>...........</xml>'
request({
    url: "http://josiahchoi.com/myjson",
    method: "POST",
    headers: {
        "content-type": "application/xml",  // <--Very important!!!
    },
    body: myXMLText
}, function (error, response, body){
    console.log(response);
});
```
[More details](https://stackoverflow.com/questions/6158933/how-is-an-http-post-request-made-in-node-js)

## Promisifying request

```javascript
...
const get = async (..) => {
    const options = {..}
    return await new Promise((resolve, reject) => {
      request(options, (err, res, body) => {
        if (err) {
          reject(err)
        }
        resolve(body)
      })
    })
}
...

get(..).then(console.log)
```

# [path](https://www.npmjs.com/package/path)

## Resolve relative path to absolute
```javascript
path.resolve(__dirname, '../../hello.txt')
```
