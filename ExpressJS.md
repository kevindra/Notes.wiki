# Troubleshooting

## Undefined Request Body 
In express, receiving undefined `req.body`. If you're using `json` as the request body in your `POST` api, you will need express to parse the body first.

```javascript
const app = express()

// without this, request body will be undefined
app.use(express.json())
```

More info: https://techeplanet.com/express-request-body-undefined/

## Blank request body
In Express, receiving blank `{}` `req.body`. When using `POST`, you must set the `Content-Length` header in the request.