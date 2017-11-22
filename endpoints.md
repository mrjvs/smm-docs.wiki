# endpoints

Here is a list of all smm endpoints that we decided to document.

***

#### <https://account.nintendo.net/v1/api/provider/nex_token/@me?game_server_id=00003200>
**description**

Gets smm server host, pass, port, pid and token.

**headers**

```
Authorization: Bearer <ACCESS TOKEN>
X-Nintendo-Platform-ID: <UNKOWN ORIGIN>
X-Nintendo-Device-Type: <UNKOWN ORIGIN>
X-Nintendo-Device-ID: <UNKOWN ORIGIN>
X-Nintendo-Serial-Number: <SYSTEM SERIAL CODE>
X-Nintendo-System-Version: 0230
X-Nintendo-Region: <UNKOWN ORIGIN>
X-Nintendo-Country: <REGION CODE>
Accept-Language: en
X-Nintendo-Client-ID: <UNKOWN ORIGIN>
X-Nintendo-Client-Secret: <UNKOWN ORIGIN>
Accept: */*
X-Nintendo-FPD-Version: 0000
X-Nintendo-Environment: L1
X-Nintendo-Title-ID: 0005001010001C00
X-Nintendo-Unique-ID: 0001C
X-Nintendo-Application-Version: 0000
```
**Response**

```XML
    <nex_token>
        <host>HOST IP</host>
        <nex_password>NEX PASSWORD</nex_password>
        <pid>...</pid>
        <port>SERVER PORT</port>
        <token>AUTH TOKEN</token>
   </nex_token>
```
**notes**
1.  access token gotten from another endpoint

***

#### <https://account.nintendo.net/v1/api/oauth20/access_token/generate>
**description**

Gets access token and its refresh token

**headers**

```
X-Nintendo-Platform-ID: <UNKNOWN ORIGIN>
X-Nintendo-Device-Type: <UNKNOWN ORIGIN>
X-Nintendo-Device-ID: <UNKNOWN ORIGIN>
X-Nintendo-Serial-Number: <DEVICE SERIAL NUMBER>
X-Nintendo-System-Version: <UNKNOWN ORIGIN>
X-Nintendo-Region: <UNKNOWN ORIGIN>
X-Nintendo-Country: <COUNTRY CODE>
Accept-Language: en
X-Nintendo-Client-ID: <UNKNOWN ORIGIN>
X-Nintendo-Client-Secret: <UNKNOWN ORIGIN>
X-Nintendo-FPD-Version: 0000
X-Nintendo-Environment: L1
X-Nintendo-Title-ID: 0005001010001C00
X-Nintendo-Unique-ID: 0001C
X-Nintendo-Application-Version: 0000
X-Nintendo-Device-Cert: <UNKNOWN ORIGIN>
Content-type: application/x-www-form-urlencoded
```

**params**

POST
```
grant_type=password
user_id=<USERNAME NNID>
password=<PASSWORD NNID HASH>
password_type=hash
```

**Response**

```XML
<OAuth20>
    <access_token>
        <token>ACCESS TOKEN</token>
        <refresh_token>REFRESH TOKEN</refresh_token>
        <expires_in>EXPIRES TIME</expires_in>
    </access_token>
</OAuth20>
```

**notes**

1.  access token is used to access other endpoints

***

#### <https://account.nintendo.net/v1/api/provider/service_token/@me>

**description**

gets service token

**headers**

```
X-Nintendo-Platform-ID: <UNKNOWN ORIGIN>
X-Nintendo-Device-Type: <UNKNOWN ORIGIN>
X-Nintendo-Device-ID: <UNKNOWN ORIGIN>
X-Nintendo-Serial-Number: <DEVICE SERIAL NUMBER>
X-Nintendo-System-Version: <UNKNOWN ORIGIN>
X-Nintendo-Region: <UNKNOWN ORIGIN>
X-Nintendo-Country: <COUNTRY CODE>
Accept-Language: en
X-Nintendo-Client-ID: <UNKNOWN ORIGIN>
X-Nintendo-Client-Secret: <UNKNOWN ORIGIN>
X-Nintendo-FPD-Version: 0000
X-Nintendo-Environment: L1
X-Nintendo-Title-ID: 0005001010001C00
X-Nintendo-Unique-ID: 0001C
X-Nintendo-Application-Version: 0000
```

**params**

GET
```
client_id=<CLIENT ID>
```

**Response**

```XML
<service_token>
    <token>SERVICE TOKEN</token>
</service_token>
```

***

#### <https://d2sno3mhmk1ekx.cloudfront.net/10.WUP_AMAJ_datastore/ds/1/data/00000900000-00045>
**description**

gets event course list

**params**

POST
```
Expires=<TIME IT EXPIRES>
Signature=<UNKNOWN ORIGIN>
Key-Pair-Id=<UNKNOWN ORIGIN>
```

**Response**

responds with `content-type: binary/octet-stream`
its an ASH0 file

***

#### <https://d2sno3mhmk1ekx.cloudfront.net/10.WUP_AMAJ_datastore/ds/1/data/000........-00001>
**description**

gets a course, contains images and course itself. replace dots in url with course id. (short id, not visible in client)

**params**

POST
```
Expires=<TIME IT EXPIRES>
Signature=<UNKNOWN ORIGIN>
Key-Pair-Id=<UNKNOWN ORIGIN>
```

**Response**

responds with `content-type: binary/octet-stream`
its an ASH0 file

***

#### <https://wup-ama.app.nintendo.net/api/v1/playlist>
**description**

Gets list of bookmarks

**headers**

```
X-Nintendo-ServiceToken: <SERVICE TOKEN>
```

**Response**

```XML
<root>
    <courses>
        <course>
            <id>COURSE ID</id>
        </course>
    </courses>
</root>
```

**notes**

1. service token returned by another endpoint