# Files

사용자가 촬영한 영상이나 사진을 업로드 합니다.

## Request

### HTTP request

```
POST /api/files
```

### Parameters

다음 표에는 이 쿼리가 지원하는 매개변수가 나열되어 있습니다. 나열된 모든 매개변수는 쿼리 매개변수입니다.

<table>
    <thead>
        <tr>
            <th colspan=2>Parameters</th>         
        </tr>
    </thead>
    <tbody>
        <tr>
            <th colspan=2>Required parameters </th>         
        </tr>
        <tr>        
            <td>patientId</td>
            <td>
                <p>
                    <b>Number</b> <br />
                    환자의 고유 Id 입니다.
                </p>                                  
            </td>
        </tr>
    </tbody>
</table>

### Request body

```js
{
  "files": [{
    "name": String,
    "data": Base64String
  }] 
}
```

## Response

성공하면 이 메서드는 ok 상태를 반환합니다.

## Errors

요청에 실패하면 응답으로 아래의 오류 메세지를 다음 구조로 반환합니다.

<table>
    <thead>
        <tr>
            <th>오류 유형</th>
            <th>오류 세부정보</th>
            <th>설명</th>
        </tr>
    </thead>
    <tbody>     
        <tr>        
            <td>Bad Request(400)</td>
            <td>PatientIdNotFound</td>
            <td>일치하는 partient Id를 찾을수 없습니다.</td>
        </tr>       
    </tbody>
</table>

```js
{
    "error": String,     
    "message": String,
}
```
#### Properties

다음 표는 오류에 나타나는 속성을 정의합니다.
<table>
    <thead>
        <tr>
            <th colspan=2>Parameters</th>         
        </tr>
    </thead>
    <tbody>     
        <tr>
            <td>error</td>
            <td>
                <p>
                    <b>String</b> <br />
                    에러 식별 메세지입니다. 예를 들면 환자를 찾을수 없을시 "PatientIdNotFound"가 반환됩니다.
                </p>                                  
            </td>
        </tr>
        <tr>        
            <td>message</td>
            <td>
                <p>
                    <b>String</b> <br />
                    에러를 설명하는 메세지입니다.
                </p>                                  
            </td>
        </tr>
    </tbody>
</table>