> 버전 : [스프린트 1](https://github.com/JunYoung-C/myproject1/milestone/1)

- HTTP form과 HTTP api를 혼용하여 사용하였다.
- 참고 자료
  - [REST API 제대로 알고 사용하기](https://meetup.toast.com/posts/92)
  - [What is REST](https://restfulapi.net/)
  - [REST API Reference](https://github.com/BoB10-SEDR/Server/wiki/REST-API-Reference)
  - [Boost-course Full-Stack Web Developer public Api](http://49.236.147.192:9090/swagger-ui.html#/%EC%98%88%EC%95%BD_API)
  - [인프런 HTTP 강의](https://www.inflearn.com/course/http-%EC%9B%B9-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC)
# 목차
## 메인
|Method|URI|Description|type|
|:--|:--|:--|:--|
|GET|/|메인 페이지 조회|-|

## 이미지
|Method|URI|Description|type|
|:--|:--|:--|:--|
|GET|/images/{originalFileName}|이미지 파일 조회|-|

## 회원
|Method|URI|Description|type|
|:--|:--|:--|:--|
|GET|/members|[회원 목록 검색](#회원-목록-검색)|api|
|GET|/members/signup|회원가입 페이지 조회|-|
|POST|/members/signup|[회원 등록](#회원-등록)|form|
|GET|/members/signin|로그인 페이지 조회|-|
|POST|/members/signin|[로그인](#로그인)|form|

## 게시물
|Method|URI|Description|type|
|:--|:--|:--|:--|
|POST|/posts|[게시물 등록](#게시물-등록)|form|
|GET|/posts|[게시물 목록 조회](#게시물-목록-조회)|api|
|GET|/posts/{postId}|[게시물 조회](#게시물-조회)|api|
|POST|/posts/{postId}|[게시물 수정](#게시물-수정)|form|
|DELETE|/posts/{postId}|[게시물 삭제](#게시물-삭제)|api|

## 댓글
|Method|URI|Description|type|
|:--|:--|:--|:--|
|POST|/comments|[댓글 등록](#댓글-등록)|form|
|GET|/comments|[댓글 목록 조회](#댓글-목록-조회)|api|
|DELETE|/comments/{commentId}|[댓글 삭제](#댓글-삭제)|api|

## 답글
|Method|URI|Description|type|
|:--|:--|:--|:--|
|POST|/replies|[답글 등록](#답글-등록)|form|
|GET|/replies|[답글 목록 조회](#답글-목록-조회)|api|
|DELETE|/replies/{replyId}|[답글 삭제](#답글-삭제)|api|
---
# Description

## 게시물 등록
- `POST /posts`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|memberId|Long|form|회원 고유 번호|
|files|`List<MultipartFile>`|form|동영상 또는 여러 이미지. 현 버전은 이미지만 해당|
|text|String|form|게시물 글|
### Responses

## 회원 목록 검색
- `GET /members`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|nickname|String|query|별명에 nickname을 포함하는 회원 검색|
### Responses
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|member.memberId|Long|body|회원 고유 번호|
|member.nickname|String|body|회원 별명|
|member.imagePath|String|body|프로필 사진 경로|
|count|Long|body|회원 인원 수. 최대 50명|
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
## 이미지 파일 조회
= GET `/images/{originalFileName}`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|originalFileName|String|path|파일 이름. ex) image.png|

### Responses
#### 200 OK
- 이미지 파일 반환
## 회원 등록
- `POST /members/signup`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|phoneNumberOrEmail|String|form|휴대폰 번호는 번호만 입력 가능. 이메일은 @ 필수.|
|name|String|form|회원 이름.|
|nickname|String|form|회원 별명. 문자, 숫자, 밑줄 및 마침표만 사용 가능|
|password|String|form|비밀번호|
### Responses
#### 200 OK

## 로그인
- `POST /signin`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|signInId|String|form|전화번호, 사용자 이름 또는 이메일 중 하나|
|password|String|form|비밀번호|
### Responses

## 게시물 등록
- `POST /posts`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|memberId|Long|form|회원 고유 번호|
|files|`List<MultipartFile>`|form|동영상 또는 여러 이미지. 현 버전은 이미지만 해당|
|text|String|form|게시물 글|
### Responses

## 게시물 목록 조회
- `GET /posts`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|page|int|query|페이지 인덱스. 0부터 시작.|
### Responses
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|post.postId|Long|body|게시물 고유 번호|
|post.member.memberId|Long|body|회원 고유 번호|
|post.member.nickname|String|body|회원 별명|
|post.member.imagePath|String|body|프로필 사진 경로|
|post.filePaths|`List<String>`|body|게시물 동영상 경로 또는 여러 이미지 경로. 현 버전은 이미지만 해당|
|post.text|String|body|게시물 글|
|post.createdDate|LocalDateTime|body|게시물 생성 날짜|
|post.commentCount|Long|body|게시물에 달린 댓글 개수|
|sliceInfo.hasNext|boolean|body|다음 게시물의 존재 여부|
|sliceInfo.maxSize|int|body|최대 게시물 개수: 10개|
|sliceInfo.page|int|body|현재 페이지|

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
      "commentCount": 0,
    }
  ],
  "sliceInfo": {
    "hasNext": true,
    "maxSize": 10,
    "page": 0
  }
}
```

## 게시물 조회
- `GET /posts/{postId}`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|postId|Long|path|게시물 고유 번호|
### Responses
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|postId|Long|body|게시물 고유 번호|
|member.memberId|Long|body|회원 고유 번호|
|member.nickname|String|body|회원 별명|
|member.imagePath|String|body|프로필 사진 경로|
|filePaths|`List<String>`|body|게시물 동영상 경로 또는 여러 이미지 경로. 현 버전은 이미지만 해당|
|text|String|body|게시물 글|
|createdDate|LocalDateTime|body|게시물 생성 날짜|
|commentCount|Long|body|게시물에 달린 댓글 개수|

```json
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
  "commentCount": 0
}
```

## 게시물 수정
- `POST /posts/{postId}`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|postId|Long|path|게시물 고유 번호|
|modifiedText|String|form|수정한 게시물 글. 글만 변경 가능.|
### Responses

## 게시물 삭제
- `DELETE /posts/{postId}`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|postId|Long|path|게시물 고유 번호|
### Responses

## 댓글 등록
- `POST /comments`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|postId|Long|form|게시물 고유 번호|
|memberId|Long|form|회원 고유 번호|
|text|String|form|댓글 내용|
### Responses

## 댓글 목록 조회
- `GET /comments`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|postId|Long|query|게시물 고유 번호|
|page|int|query|페이지 인덱스. 0부터 시작.|
### Responses
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|comment.commentId|Long|body|댓글 고유 번호|
|comment.member.memberId|Long|body|회원 고유 번호|
|comment.member.nickname|String|body|회원 별명|
|comment.member.imagePath|String|body|프로필 사진 경로|
|comment.text|String|body|댓글 내용|
|comment.createdDate|LocalDateTime|body|댓글 생성 날짜|
|comment.replyCount|Long|body|댓글에 달린 답글 개수|
|sliceInfo.hasNext|boolean|body|다음 댓글의 존재 여부|
|sliceInfo.maxSize|int|body|최대 댓글 개수: 20개|
|sliceInfo.page|int|body|현재 페이지|
```json
{
  "comments": [
    {
      "commentId": 0,
      "member": {
        "memberId": 0,
        "nickname": "junjun",
        "imagePath": "/images/a1.png"
      },
      "text": "제가 단 댓글입니다.",
      "createdDate": "2022-04-01 22:22:22"
      "replyCount": 0
    }
  ],
  "sliceInfo": {
    "hasNext": true,
    "maxSize": 10,
    "page": 0
  }
}
```

## 댓글 삭제
- `DELETE/comments/{commentId}`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|commentId|Long|path|댓글 고유 번호|
### Responses

## 답글 등록
- `POST /replies`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|commentId|Long|form|댓글 고유 번호|
|memberId|Long|form|회원 고유 번호|
|text|String|form|답글 내용|
### Responses

## 답글 목록 조회
- `GET /replies`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|commentId|Long|query|댓글 고유 번호|
|page|int|query|페이지 인덱스. 0부터 시작.|
### Responses
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|reply.replyId|Long|body|답글 고유 번호|
|reply.member.memberId|Long|body|회원 고유 번호|
|reply.member.nickname|String|body|회원 별명|
|reply.member.imagePath|String|body|프로필 사진 경로|
|reply.text|String|body|답글 내용|
|reply.createdDate|LocalDateTime|body|답글 생성 날짜|
|sliceInfo.hasNext|boolean|body|다음 답글의 존재 여부|
|sliceInfo.maxSize|int|body|최대 답글 개수: 20개|
|sliceInfo.page|int|body|현재 페이지|
```json
{
  "replies": [
    {
      "replyId": 0,
      "member": {
        "memberId": 0,
        "nickname": "junjun",
        "imagePath": "/images/a1.png"
      },
      "text": "제가 단 답글입니다.",
      "createdDate": "2022-04-01 22:22:22"
    }
  ],
  "sliceInfo": {
    "hasNext": true,
    "maxSize": 10,
    "page": 0
  }
}
```

## 답글 삭제
- `DELETE /replies/{replyId}`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|replyId|Long|path|답글 고유 번호|
### Responses


