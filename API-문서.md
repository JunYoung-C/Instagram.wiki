- 참고 자료
  - [REST API 제대로 알고 사용하기](https://meetup.toast.com/posts/92)
  - [What is REST](https://restfulapi.net/)
  - [REST API Reference](https://github.com/BoB10-SEDR/Server/wiki/REST-API-Reference#%EC%A0%84%EC%B2%B4-%EC%9E%A5%EB%B9%84-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C-get-devices)

# 목차
## 회원 API
|Method|URI|Description|
|:--|:--|:--|
|POST|/members|[회원 등록](#회원-등록)|
|GET|/members|[회원 목록 조회](#회원-조회)|

## 게시물 API
|Method|URI|Description|
|:--|:--|:--|
|POST|/posts|[게시물 등록](#게시물-등록)|
|GET|/posts|[게시물 목록 조회](#게시물-목록-조회)|
|DELETE|/posts/{postId}|[게시물 삭제](#게시물-삭제)|

## 댓글 API
|Method|URI|Description|
|:--|:--|:--|
|POST|/comments|[댓글 등록](#댓글-등록)|
|GET|/comments|[댓글 목록 조회](#댓글-목록-조회)|
|PATCH|/comments/{commentId}|[댓글 수정](#댓글-수정)|
|DELETE|/comments/{commentId}|[댓글 삭제](#댓글-삭제)|

## 답글 API
|Method|URI|Description|
|:--|:--|:--|
|POST|/replies|[답글 등록](#답글-등록)|
|GET|/replies|[답글 목록 조회](#답글-목록-조회)|
|PATCH|/replies/{replyId}|[답글 수정](#답글-수정)|
|DELETE|/replies/{replyId}|[답글 삭제](#답글-삭제)|
---
# Description
## 회원 등록
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|id|String|form|휴대폰 번호나 이메일 주소가 입력될 수 있다.|
|name|String|form||
|nickname|String|form||
|password|String|form||
### Responses
#### 200 OK

## 회원 목록 조회
사진, 닉네임, 이름
### Request Parameters
### Responses
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|member.memberId|Long|body|회원 고유 번호|
|member.nickname|String|body|회원 별명|
|member.imagePath|String|body|프로필 사진 경로|
```json
{
  "members": [
    {
      "memberId": 0,
      "nickname": "junjun",
      "imagePath": "/image/a01.png"
    }
  ],
  "count": 50
}
```
## 게시물 등록
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|memberId|Long|form|회원 고유 번호|
|files|List<MultipartFile>|form|동영상 또는 여러 이미지. 현 버전은 이미지만 해당|
|text|String|form|게시물 글|
### Responses

## 게시물 목록 조회
### Request Parameters
### Responses
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|postId|Long|body|게시물 고유 번호|
|member.memberId|Long|body|회원 고유 번호|
|member.nickname|String|body|회원 별명|
|member.imagePath|String|body|프로필 사진 경로|
|filePaths|List<String>|body|게시물 동영상 또는 여러 이미지. 현 버전은 이미지만 해당|
|text|String|body|게시물 글|
|createdDate|LocalDateTime|body|게시물 생성 날짜|
|ownerComment.commentId|Long|body|게시물 주인이 단 댓글의 고유 번호|
|ownerComment.text|String|body|게시물 주인이 단 댓글 내용|
|PageInfo.currentPage|Long|body|현재 게시물 페이지 인덱스|
|PageInfo.hasNext|String|body|다음 게시물의 존재 여부|
|PageInfo.currentPageSize|String|body|현재 페이지의 게시물 개수|

```json
{
  "posts": [
    {
      "postId": 0,
      "member": {
        "memberId": 0,
        "nickname": "junjun",
        "imagePath": "/images/a1.png"
      },
      "filePaths": [
        "/images/a1.png"
      ],
      "text": "제가 올린 게시물입니다.",
      "createdDate": "2022-04-01 22:22:22",
      "ownerComments": [
        {
          "commentId": 0,
          "text": "안녕하세요~"
        }
      ]
    }
  ],
  "PageInfo": {
    "currentPage": 0,
    "hasNext": true,
    "currentPageSize": 10
  }
}
```

## 게시물 삭제
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|||||
|||||
### Responses

## 댓글 등록
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|||||
|||||
### Responses

## 댓글 목록 조회
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|||||
|||||
### Responses

## 댓글 수정
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|||||
|||||
### Responses

## 댓글 수정
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|||||
|||||
### Responses

## 댓글 삭제
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|||||
|||||
### Responses

## 답글 등록
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|||||
|||||
### Responses

## 답글 목록 조회
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|||||
|||||
### Responses

## 답글 수정
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|||||
|||||
### Responses

## 답글 삭제
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|||||
|||||
### Responses


