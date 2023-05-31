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

