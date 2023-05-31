# Logins

사용자가 로그인을 시도합니다.

## Request

### HTTP request

```
POST /api/login
```

### Parameters

이 메소드를 호출할때 파라미터를 제공하지 말아주세요.

### Request body

```js
{
    "id": String,
    "password": String,
}
```
#### Properties

다음 표는 로그인 요청에 나타나는 속성을 정의합니다.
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
            <td>username</td>
            <td>
                <p>
                    <b>String</b> <br />
                    환자가 로그인 할때 사용하는 유저 이름입니다.
                </p>                                  
            </td>
        </tr>
        <tr>        
            <td>password</td>
            <td>
                <p>
                    <b>String</b> <br />
                    유저 이름에 해당하는 비밀번호입니다.
                </p>                                  
            </td>
        </tr>
    </tbody>
</table>


## Response

요청에 성공하면 이 메서드는 ok 상태와 함께 다음 구조의 응답 본문을 반환합니다.

```js
{
    "patientId": Number,
}
```

#### Properties

다음 표는 로그인 결과에 나타나는 속성을 정의합니다.
<table>
    <thead>
        <tr>
            <th colspan=2>Parameters</th>         
        </tr>
    </thead>
    <tbody>     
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
            <td>LoginFailed</td>
            <td>로그인에 실패하였습니다.</td>
        </tr>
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
                    에러 식별 메세지입니다. 예를 들면 로그인 실패시 "LoginFailed"가 반환됩니다.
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

