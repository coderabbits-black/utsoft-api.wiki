# Files

사용자가 촬영한 영상이나 사진을 업로드 합니다.

## Request

### HTTP request

```
POST /api/files
```

### Authorization

이 메소드를 호출할 때 OAuth 2.0 방식의 인증이 필요합니다.

### Parameters

이 메소드를 호출할때 파라미터를 제공하지 말아주세요.

### Request body

```js
{
  "files": [{
    "Name": String,
    "Data": Base64String
  }] 
}
```

## Response

성공하면 이 메서드는 ok 상태를 반환합니다.

