# Manually capture income

This endpoint can be used to capture the income result from manually viewing the income documents.

## Prerequisites
* You have read and understand the security section [click here for more details](../../guides/security/CreatingJsonWebToken.md)

Endpoint: ```income/v2/incomeVerification/${incomeVerificationId}/manualCapture/manualIncome```  
Method: POST  
Body:
```json
{
  "primaryIncome": {
    "payments": [
      {
        "date": "2021-06-29",
        "amount": 4238.22
      }
    ],
    "declaredAmount": 4500,
    "payDay": "29",
    "payCycle": "30"
  },
  "otherIncome": [
    {
      "payments": [
        {
          "date": "2021-06-17",
          "amount": 950.0
        }
      ],
      "declaredAmount": 1000,
      "payDay": "17",
      "payCycle": "30"
    }
  ],
  "accountHolderName": "Mr Raoul McClureBee",
  "bankName": "Nedbank",
  "bankAccountNumber": "1180234567"
}
```

Response:
No body is returned for this response

The `otherIncome` sent here replaces any automatically detected other income. Leave it out and the case's other
income result will be empty. See [Other Income](OtherIncome.md#manual-capture).

## Errors

The `401` and `403` responses that apply to every call are described in the
[security section](../../guides/security/CreatingJsonWebToken.md).

| HTTP Code | Error Type                      | Description                                                                                                           |
|-----------|---------------------------------|:----------------------------------------------------------------------------------------------------------------------|
| `404`     | `income-verification-not-found` | No case exists for the given `incomeVerificationId`                                                                   |
| `409`     | `income-verification-complete`  | The case has already completed, so income can no longer be manually captured                                          |
| `410`     | `entity-gone`                   | The case was deleted by the data retention policy. See [data retention](../../guides/data-retention/DataRetention.md) |

### Income verification already complete

Income can only be manually captured while the case is still in progress. Once the case has reached a final status,
the request is rejected with a `409` and the existing result is kept. A case that has already been manually captured
is complete, so a second capture on the same case is also rejected.

The `errors` array gives the case's current `status` and `subStatus`, with each value in `errorCode`. See
[Get income verification state](GetIncomeVerificationState.md) for what each value means.

```json
{
  "error": {
    "errorType": "income-verification-complete",
    "httpCode": 409,
    "traceId": "6abe06b37ed0754743e3feacdfa03bbc",
    "errors": [
      {
        "field": "status",
        "errorCode": "SUCCESS"
      },
      {
        "field": "subStatus",
        "errorCode": "HIGH_INCOME_CONFIDENCE"
      }
    ],
    "timestamp": "2026-12-03T09:37:16.000000000Z"
  }
}
```

