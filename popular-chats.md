#### Получение популярных чатов 

```xml
<iq id='some_id'
    type='get'>
  <query xmlns='urn:xmpp:search_room:tmp'>
    <search>
      <offset>0</offset>
      <limit>2</limit>
      <sort_rating>2</sort_rating>
    </search>
  </query>
</iq>
```

```xml
<iq from="admin@xmpp.evyton.com" type="result" to="admin@xmpp.evyton.com/Alekss" id="some_id">
    <query
        xmlns="urn:xmpp:search_user:tmp">
        <search type="result">
            <result>{"matches":[{"time_last_message":234500000,"time_delete":23400000,"time_create":1422978429,"rating":4,"count_users_all":0,"count_users_online":0,"primary_id":206,"longitude":1,"latitude":2,"name":"cats","description":"\u0417\u0434\u0435\u0441\u044c \u043a\u0443\u0447\u0430 \u043d\u044f\u0448\u043d\u044b\u0445 \u043a\u043e\u0448\u0435\u043a","additional_id":"18","href_avatar":"http:\/\/i.huffpost.com\/gen\/964776\/thumbs\/o-CATS-KILL-BILLIONS-facebook.jpg","type":"100","author":"khirthe","id":206},{"time_last_message":0,"time_delete":0,"time_create":1421744871,"rating":0,"count_users_all":0,"count_users_online":0,"primary_id":45,"longitude":0,"latitude":0,"name":"","description":"","additional_id":"bestmarks","href_avatar":"","type":"","author":"chadd34","id":45}],"total":"17","total_found":"17"}</result>
        </search>
    </query>
</iq>
```

```json
{
    "matches": [
        {
            "time_last_message": 234500000,
            "time_delete": 23400000,
            "time_create": 1422978429,
            "rating": 4,
            "count_users_all": 0,
            "count_users_online": 0,
            "primary_id": 206,
            "longitude": 1,
            "latitude": 2,
            "name": "cats",
            "description": "Здесь куча няшных кошек",
            "additional_id": "18",
            "href_avatar": "http://i.huffpost.com/gen/964776/thumbs/o-CATS-KILL-BILLIONS-facebook.jpg",
            "type": "100",
            "author": "khirthe",
            "id": 206
        },
        {
            "time_last_message": 0,
            "time_delete": 0,
            "time_create": 1421744871,
            "rating": 0,
            "count_users_all": 0,
            "count_users_online": 0,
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
        }
    ],
    "total": "17",
    "total_found": "17"
}
```