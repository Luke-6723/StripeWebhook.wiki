## How to use

### Docker CLI

```cli
docker run -p 3000:3000 ghcr.io/Luke-6734/StripeWebhook:latest
```

### Docker Compose

```yml
services:
  stripehook:
    image: Luke-6734/StripeWebhook:latest
    restart: unless-stopped
    ports:
      - 3000:3000
```

### Run locally

```cli
git clone https://github.com/Luke-6723/StripeWebhook

cd StripeWebhook

npm install

npm run dev
```

### Endpoints

#### Checkout generation
`quantity` is optional and defaults to 1

`user_id` must be unique, otherwise you will overwrite data
```json
{
  "email": "email@example.com",
  "userId": "0123456789",
  "lineItems": [
    {
      "id": "prod_****"
      "quantity": 1
    }
  ]
}
```

#### User endpoints
```
GET /api/user/:userId
GET /api/user/:stripeCustomerId
```
#### Example output
```json
{
  "data": {
    "customerId": "cus_*******",
    "subscriptionId": "sub_*******",
    "status": "active",
    "priceId": "price_*******",
    "currentPeriodEnd": 1748808197,
    "currentPeriodStart": 1746129797,
    "cancelAtPeriodEnd": false,
    "paymentMethod": {
      "brand": "visa",
      "last4": "4242"
    }
  }
}
```