# N-bbang API

## 목차
* [Party (모임)](#party-모임)
  + [GET /v1/parties/{partyId}](#get-v1partiespartyid)
  + [POST /v1/parties](#post-v1parties)
  + [PUT /v1/parties/{partyId}](#put-v1partiespartyid)
  + [DELETE /v1/parties/{partyId}](#delete-v1partiespartyid)
* [Participant (참여자)](#participant-참여자)
  + [GET /v1/parties/{partyId}/participants](#get-v1partiespartyidparticipants)
  + [POST /v1/parties/{partyId}/participants](#post-v1partiespartyidparticipants)
  + [POST /v1/parties/{partyId}/participants/{participantId}](#post-v1partiespartyidparticipantsparticipantid)
  + [POST /v1/parties/{partyId}/participants/enter](#post-v1partiespartyidparticipantsenter)
  + [PUT /v1/parties/{partyId}/participants/{participantId}](#put-v1partiespartyidparticipantsparticipantid)
  + [DELETE /v1/parties/{partyId}/participants/{participantId}](#delete-v1partiespartyidparticipantsparticipantid)
* [Payment (결제)](#payment-결제)
  + [GET /v1/parties/{partyId}/payments](#get-v1partiespartyidpayments)
  + [GET /v1/parties/{partyId}/payments/{paymentId}](#get-v1partiespartyidpaymentspaymentid)
  + [POST /v1/parties/{partyId}/payments](#post-v1partiespartyidpayments)
  + [PUT /v1/parties/{partyId}/payments/{paymentId}](#put-v1partiespartyidpaymentspaymentid)
  + [DELETE /v1/parties/{partyId}/payments/{paymentIds}](#delete-v1partiespartyidpaymentspaymentids)
* [Statistics (통계)](#statistics-통계)
  + [GET /v1/parties/{partyId}/stats/totality](#get-v1partiespartyidstatstotality)
  + [GET /v1/parties/{partyId}/stats/settlement](#get-v1partiespartyidstatssettlement)
  + [GET /v1/parties/{partyId}/stats/individual](#get-v1partiespartyidstatsindividual)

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
  "createdAt" : "",
  "invitationCode" : ""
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
  "id" : "",
  "invitationCode" : ""
}
```

***

### PUT /v1/parties/{partyId}
- 모임 수정

#### Request
##### Body
```json
{
  "name" : "",
  "description" : "",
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
- 모임 참여자 목록 추가 (모임 생성자가 허수아비로 사전 등록)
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

### POST /v1/parties/{partyId}/participants/enter
- 모임 참여하기 (초대코드 통해서 redirect)
- 미리 만들어져있는 허수아비에 등록

#### Request
##### Body
```json
{
  "name" : "",
  "email" : ""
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
