This is the documentation for the SmartSight API.

## Routes

### POST /v1/classify

Takes an image as input and returns predictions.

#### Examples

```console
curl -X POST -H 'Content-Type: multipart/form-data' -F 'file=@pizza.jpg' http://localhost:3000/v1/classify
```

#### Success

```json
{
  "meta": {
    "type": "success",
    "code": 200
  },
  "data": "[
    {\"class\": \"pizza, pizza pie\", \"score\": 0.884148},
    {\"class\": \"butcher shop, meat market\", \"score\": 0.002444},
    {\"class\": \"carbonara\", \"score\": 0.00208},
    {\"class\": \"trifle\", \"score\": 0.002078},
    {\"class\": \"pomegranate\", \"score\": 0.001326}
  ]"
}
```

#### Error

```json
{
  "error": {
    "code": 415,
    "message": "Unsupported Media Type (jpg, jpeg)"
  }
}
```