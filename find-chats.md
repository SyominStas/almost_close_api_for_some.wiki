#### Поиск по чатам

```xml
<iq id='some_id'
    type='get'>
  <query xmlns='urn:xmpp:search_room:tmp'>
    <search>
      <offset>0</offset>
      <limit>2</limit>
      <phrase>Алексея</phrase>
    </search>
  </query>
</iq>
```

```xml
<iq from="admin@xmpp.evyton.com" type="result" to="admin@xmpp.evyton.com/Alekss" id="some_id">
<query xmlns="urn:xmpp:search_user:tmp">
<search type="result">
<result>{"matches":[{"time_last_message":0,"time_delete":0,"time_create":1423558514,"rating":0,"count_users_all":0,"count_users_online":0,"primary_id":235,"longitude":0,"latitude":0,"name":"\u0442\u0435\u0441\u0442\u043e \u0410\u043b\u0435\u043a\u0441\u0435\u044f","description":"\u041f\u0440\u043e\u0432\u0435\u0440\u043a\u0438","additional_id":"31","href_avatar":"http:\/\/i.evyton.com\/image\/f5b037db78cc40cb86057d1bbcebd9cb\/xotfrnegta.jpg","type":"","author":"walsh.minnie","id":235}],"total":"1","total_found":"1"}</result>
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
            "time_create": 1423558514,
            "rating": 0,
            "count_users_all": 0,
            "count_users_online": 0,
            "primary_id": 235,
            "longitude": 0,
            "latitude": 0,
            "name": "тесто Алексея",
            "description": "Проверки",
            "additional_id": "31",
            "href_avatar": "http://i.evyton.com/image/f5b037db78cc40cb86057d1bbcebd9cb/xotfrnegta.jpg",
            "type": "",
            "author": "walsh.minnie",
            "id": 235
        }
    ],
    "total": "1",
    "total_found": "1"
}
```