# N-bbang API

## 목차
* [Party (모임)](#party-----)
  + [GET /v1/parties/{partyId}](#get-/v1/parties/{partyid})
  + [POST /v1/parties](#post--v1-parties)
  + [PUT /v1/parties/{partyId}/name](#put--v1-parties--partyid--name)
  + [PUT /v1/parties/{partyId}/schedule](#put--v1-parties--partyid--schedule)
  + [DELETE /v1/parties/{partyId}](#delete--v1-parties--partyid-)
* [Participant (참여자)](#participant------)
  + [GET /v1/parties/{partyId}/participants](#get--v1-parties--partyid--participants)
  + [POST /v1/parties/{partyId}/participants](#post--v1-parties--partyid--participants)
  + [POST /v1/parties/{partyId}/participants/{participantId}](#post--v1-parties--partyid--participants--participantid-)
  + [PUT /v1/parties/{partyId}/participants/{participantId}](#put--v1-parties--partyid--participants--participantid-)
  + [DELETE /v1/parties/{partyId}/participants/{participantId}](#delete--v1-parties--partyid--participants--participantid-)
* [Payment (결제)](#payment-----)
  + [GET /v1/parties/{partyId}/payments](#get--v1-parties--partyid--payments)
  + [GET /v1/parties/{partyId}/payments/{paymentId}](#get--v1-parties--partyid--payments--paymentid-)
  + [POST /v1/parties/{partyId}/payments](#post--v1-parties--partyid--payments)
  + [PUT /v1/parties/{partyId}/payments/{paymentId}](#put--v1-parties--partyid--payments--paymentid-)
  + [DELETE /v1/parties/{partyId}/payments/{paymentIds}](#delete--v1-parties--partyid--payments--paymentids-)
* [Statistics (통계)](#statistics-----)
  + [GET /v1/parties/{partyId}/stats/totality](#get--v1-parties--partyid--stats-totality)
  + [GET /v1/parties/{partyId}/stats/settlement](#get--v1-parties--partyid--stats-settlement)
  + [GET /v1/parties/{partyId}/stats/individual](#get--v1-parties--partyid--stats-individual)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

## Party (모임)
### GET /v1/parties/{partyId}
- 모임 정보 조회

#### Response
##### Body
```json
{
  "id" : "",
  "name" : "",
  "description" : "",
  "startAt" : "",
  "endAt" : "",
  "createdAt" : ""
}
```

***

### POST /v1/parties
- 모임 등록

#### Request
##### Body
```json
{
  "name" : "",
  "description" : "",
  "startAt" : "",
  "endAt": ""
}
```

#### Response
##### Body
```json
{
  "id" : ""
}
```

***

### PUT /v1/parties/{partyId}/name
- 모임명 수정

#### Request
##### Body
```json
{
  "name" : ""
}
```

#### Response
##### Body
```json
{
  "id" : ""
}
```

***

### PUT /v1/parties/{partyId}/schedule
- 모임일정 수정

#### Request
##### Body
```json
{
  "startAt" : "",
  "endAt" : ""
}
```

#### Response
##### Body
```json
{
  "id" : ""
}
```

***

### DELETE /v1/parties/{partyId}
- 모임 삭제

***

## Participant (참여자)

### GET /v1/parties/{partyId}/participants
- 모임 참여자 목록 조회

#### Response
##### Body
```json
[
  {
    "id" : "",
    "name" : "",
    "email" : ""
  }
]
```

***

### POST /v1/parties/{partyId}/participants
- 모임 참여자 등록
- 요청/응답 바디 array

#### Request
##### Body
```json
[
  {
    "name" : "",
    "email" : "{optional}"
  }
]
```

#### Response
##### Body
```json
[
  {
    "id" : "",
    "name" : ""
  }
]
```

***

### POST /v1/parties/{partyId}/participants/{participantId}
- 모임 참여하기

***

### PUT /v1/parties/{partyId}/participants/{participantId}
- 모임 참여자 정보 수정
- 허수아비일 땐 모임 생성자만, 참여자가 입장했을 땐 참여자만 수정 가능

#### Request
##### Body
```json
{
  "name" : "",
  "email" : "{optional}"
}
```

#### Response
##### Body
```json
{
  "id" : ""
}
```

***

### DELETE /v1/parties/{partyId}/participants/{participantId}
- 모임 참여자 삭제 (모임에서 나가기)

***

## Payment (결제)

### GET /v1/parties/{partyId}/payments
- 모임 결제 내역 목록 조회

#### Request
##### Parameter
```
includeParticipants=true
order={createdAt | amount}
```

#### Response
##### Body
```json
[
  {
    "id" : "",
    "name" : "",
    "place" : "",
    "amount" : "",
    "category" : "",
    "paymentParticipants" : {
      "payments" : [
        {
          "id" : "",
          "name" : ""
        }
      ],
      "withs" : [
        {
          "id" : "",
          "name" : ""
        }
      ]
    }
  }
]
```
- paymentParticipants는 사용 참여자 정보
- [검토] 트리플은 결제내역별 순서 있음. 순서 편집 기능 추가 여부

***

### GET /v1/parties/{partyId}/payments/{paymentId}
- 모임 결제 내역 상세 조회

#### Response
##### Body
```json
[
  {
    "id" : "",
    "name" : "",
    "place" : "",
    "amount" : "",
    "category" : "",
    "paymentParticipants" : {
      "payments" : [
        {
          "id" : "",
          "name" : ""
        }
      ],
      "withs" : [
        {
          "id" : "",
          "name" : ""
        }
      ]
    }
  }
]
```

***

### POST /v1/parties/{partyId}/payments
- 결제 내역 추가

#### Request
##### Body
```json
{
  "name" : "",
  "place" : "",
  "amount" : "",
  "category" : "",
  "paymentParticipants" : {
    "paymentParticipantIds" : [
      ""
    ],
    "withParticipantIds" : [
      ""
    ]
  }
}
```

#### Response
##### Body
```json
{
  "id" : ""
}
```

***

### PUT /v1/parties/{partyId}/payments/{paymentId}
- 결제 내역 수정

#### Request
##### Body
```json
{
  "name" : "",
  "place" : "",
  "amount" : "",
  "category" : "",
  "paymentParticipants" : {
    "paymentParticipantIds" : [
      ""
    ],
    "withParticipantIds" : [
      ""
    ]
  }
}
```

#### Response
##### Body
```json
{
  "id" : ""
}
```

***

### DELETE /v1/parties/{partyId}/payments/{paymentIds}
- 결제 내역 삭제
- id 목록을 받아서 여러건 삭제

## Statistics (통계)


### GET /v1/parties/{partyId}/stats/totality
- 총 지출 금액

#### Response
##### Body
```json
{
  "total" : ""
}
```
- 결제 목록은 결제 내역 목록 API 사용
- 카테고리별 목록, 그래프는 FE에서 처리

### GET /v1/parties/{partyId}/stats/settlement
- 정산내역
- 누가 누구에게, 얼마를

#### Response
##### Body
```json
[
  {
    "from" : { "id" : "", "name" : ""},
    "to" : { "id" : "", "name" : ""},
    "amount" : 0
  }
]
```

***

### GET /v1/parties/{partyId}/stats/individual
- 정산내역
- 개인별 지출 금액

#### Response
##### Body
```json
[
  {
    "id" : "",
    "name" : "",
    "expenditureAmount" : 0,
    "paymentAmount" : 0
  }
]
```
- expenditureAmount : 지출 금액
- paymentAmount : 결제 금액
