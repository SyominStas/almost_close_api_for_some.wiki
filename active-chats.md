#### Получение активных чатов 

```xml
<iq id='some_id'
    type='get'>
  <query xmlns='urn:xmpp:search_room:tmp'>
    <search>
      <offset>0</offset>
      <limit>2</limit>
      <sort_users_online>2</sort_users_online>
    </search>
  </query>
</iq>
```

```xml
<iq from="admin@xmpp.evyton.com" type="result" to="admin@xmpp.evyton.com/Alekss" id="some_id">
    <query
        xmlns="urn:xmpp:search_user:tmp">
        <search type="result">
            <result>{"matches":[{"time_last_message":0,"time_delete":0,"time_create":1421744871,"rating":0,"count_users_all":0,"count_users_online":1,"primary_id":45,"longitude":0,"latitude":0,"name":"","description":"","additional_id":"bestmarks","href_avatar":"","type":"","author":"chadd34","id":45},{"time_last_message":0,"time_delete":0,"time_create":1422959256,"rating":0,"count_users_all":0,"count_users_online":0,"primary_id":199,"longitude":0,"latitude":0,"name":"some thing for vcard tests","description":"","additional_id":"0","href_avatar":"","type":"","author":"khirthe","id":199}],"total":"17","total_found":"17"}</result>
        </search>
    </query>
</iq>
```

```json
{
    "matches": [
        {
            "time_last_message": 0,
            "time_delete": 0,
            "time_create": 1421744871,
            "rating": 0,
            "count_users_all": 0,
            "count_users_online": 1,
            "primary_id": 45,
            "longitude": 0,
            "latitude": 0,
            "name": "",
            "description": "",
            "additional_id": "bestmarks",
            "href_avatar": "",
            "type": "",
            "author": "chadd34",
            "id": 45
        },
        {
            "time_last_message": 0,
            "time_delete": 0,
            "time_create": 1422959256,
            "rating": 0,
            "count_users_all": 0,
            "count_users_online": 0,
            "primary_id": 199,
            "longitude": 0,
            "latitude": 0,
            "name": "some thing for vcard tests",
            "description": "",
            "additional_id": "0",
            "href_avatar": "",
            "type": "",
            "author": "khirthe",
            "id": 199
        }
    ],
    "total": "17",
    "total_found": "17"
}
```