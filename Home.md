# payments

결제를 실행하고 결제 ID를 반환합니다. 결제를 진행하기 위해 카드 정보를 토스페이먼츠 서버에 전달하면 결제 API는 누락된 정보나 잘못된 형식이 없는지 확인합니다. 문제가 없으면 결제 ID를 반환하고, 정보가 누락되거나 형식이 잘못된 경우에는 오류 코드를 반환합니다.

## Endpoint definition
`payments` Request a card payment.

## HTTP method
<span class="label label-primary">POST</span>

## Request body fields

| Field | Required / Optional | Description | Data type |
|-------|--------|---------------|----|
| card | Required | Specify a card brad. | string |
| amount | Required | Specify the payment amount. | integer |
| description | Optional | Describe the payment briefly. | string |

## Sample request

```
curl -X 'POST' \
  'https://tech-writer-assignment.herokuapp.com/payments' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "card": {
    "brand": "BC",
    "number": "12345678901234",
    "expiry": "1101",
    "cvc": "123"
  },
  "amount": 20000,
  "description": "Purchasing T-shirts"
}'
```

## Sample response

```json
{
  "id": "pm__19XJJ02eZvKYlo2ClwuJ1rbA",
  "result": "SUCCESS",
  "createdAt": "2022-11-01T07:48:30.164Z",
  "data": {
    "card": {
      "brand": "BC",
      "number": "12345678901234",
      "expiry": "1101",
      "cvc": "123"
    },
    "amount": 20000,
    "description": "Purchasing T-shirts"
  }
}
```
The following table describes each item in the response.

| Response item | Description | Data type |
|----------|------------|--------|
| **id** | Indicates the payment ID. | string |
| **result** | Indicates whether the payment was successful or not. | string |
| **createdAt** | Indicates the time when the payment was made. | string |
| **data** | Displays information sent when the payment request was made. | object |

## Error and status codes

The following table lists the status and error codes related to the payment request.

| Status code | Description |
|--------|----------|
| 200 | Successful response |
| 400 | Bad request -- one or more of the fields was rejected. |
