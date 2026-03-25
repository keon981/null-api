# API

##  Plan

### GET - `/plan`

**Head**

| name          | Type   | Required | Description  | Filed |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token | ---   |

**Param**

| name     | Type    | Required | Description                                  | Filed |
| -------- | ------- | -------- | -------------------------------------------- | ----- |
| id       | string  | false    | ---                                          | ---   |
| status   | string  | false    | option:  SCHEDULED ,IN_TREATMENT , COMPLETED | ---   |
| page     | Integer | false    | default:1                                    | ---   |
| per_page | Integer | false    | default:20                                   | ---   |

**Param Example**

```
/plans?patient_id=TWC_511122
/plans?status=COMPLETED
/plans?patient_id=TWC_5111231&status=IN_TREATMENT
/plans?page=1&per_page=20
```

**Success Response**

| name | Type | Required | Description | Field |
| --#### | --#### | --#### | --#### | --#### |
| page | Object | true |  |  |
|     currnet_page | Integer | true |  |  |
|     total | Integer | true |  |  |
| plans | Object[] | true |  |  |
|     id | String | true |  |  |
|     name | String | true |  |  |
|     last_date | String | true |  |  |
|     clinical_goals | Object | true |  |  |
|         pass | Integer | true |  |  |
|         warning | Integer | true |  |  |
|         failed | Integer | true |  |  |
|     status | String | true | `SCHEDULED` ,`IN_TREATMENT` , `COMPLETED` |  |


**Success Example**

```json
{
  "page": {
    "currnet_page": 10,
    "total": 21
  },
  "plans": [
    {
      "id": "NlAgsjLRFnljLMx",
      "name": "JASON",
      "last_date": "2020-12-02",
      "clinical_goals": {
        "pass": 111,
        "warning": 123,
        "failed": 88
      },
      "status": "COMPLETED"
    },
    {
      "id": "pjdKowRQFDnQqeE",
      "name": "Peter",
      "last_date": "2020-12-02",
      "clinical_goals": {
         "pass": 2,
        "warning": 58,
        "failed": 116
      },
      "status": "IN_TREATMENT"
    }
  ]
}
```

**Error Response**

| Code | Status       | Required | Description  |     |
| ---- | ------------ | -------- | ------------ | --- |
| 401  | Unauthorized | true     | 未經授權     |     |
| 500  |              |          | Server Error |     |

### **Error 401 Example**

```json
{
  "detail": "Not authenticated"
}
```

### PATCH - `/plan/{plan_setup_uid}/status `

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | String | ✔        | Bearer token |       |

**Param**

| name           | Type   | Required | Description | Field |
| -------------- | ------ | -------- | ----------- | ----- |
| plan_setup_uid | String |          |             |       |

**Param Example**

```
/plans?patient_id=TWC_511122
/plans?status=COMPLETED
/plans?patient_id=TWC_5111231&status=IN_TREATMENT
```

**Body**

| name   | Type   | Required | Description | Field |
| ------ | ------ | -------- | ----------- | ----- |
| status | String | ✔        |             |       |

**Body Example**

```
{ "status": "COMPLETED" }
```

**Success Response**
| name   | Type   | Required | Description | Field |
| ------ | ------ | -------- | ----------- | ----- |
| result | Object | ✔        |             |       |

**Success Example**

```json
{
  "result": { "OK" }
}
```

**Error Response**

| Code | Status       | Description  |     |
| ---- | ------------ | ------------ | --- |
| 401  | Unauthorized | 未經授權     |     |
| 409  | Conflict     | 狀態衝突     |     |
| 422  |              |              |     |
| 500  |              | Server Error |     |

**Error 401 Example**

```json
{
  "detail": "Not authenticated"
}
```