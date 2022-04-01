- 참고 자료
  - [REST API 제대로 알고 사용하기](https://meetup.toast.com/posts/92)
  - [What is REST](https://restfulapi.net/)
  - [REST API Reference](https://github.com/BoB10-SEDR/Server/wiki/REST-API-Reference#%EC%A0%84%EC%B2%B4-%EC%9E%A5%EB%B9%84-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C-get-devices)

# 목차
## 회원 API
|Method|URI|Description|
|:--|:--|:--|
|POST|/members|[회원 등록](#회원-등록)|
|GET|/members|[회원 조회](#회원-조회)|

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

## 회원 조회
사진, 닉네임, 이름
### Request Parameters
### Responses
#### 200 OK
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|memberId|Long|body||
|nickname|String|body||
|photoPath|String|body||

## 게시물 등록
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|memberId|Long|form||
|imageFiles|List<MultipartFile>|form||
|text|String|form||
### Responses

## 게시물 목록 조회
### Request Parameters
### Responses
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|postId|Long|body||
|member.memberId|Long|body||
|member.nickname|String|body||
|member.imagePath|String|body||
|filePath|String|body|현재 버전은 이미지 파일만 가능|
|text|String|body||
|createdDate|LocalDateTime|body||
|ownerComment.commentId|Long|body||
|ownerComment.text|String|body||
|PageInfo.commentId|Long|body||
|PageInfo.text|String|body||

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
      "filePath": "/images/a1.png",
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


