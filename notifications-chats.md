#### Обновления чатов 

```xml
<iq id='some_id'
    type='get'>
  <query xmlns='urn:xmpp:search_notification:tmp'>
    <search>
      <offset>0</offset>
      <limit>2</limit>
      <user>walsh.minnie</user>
      <phrase>нннннн</phrase>
    </search>
  </query>
</iq>
```

```xml
<iq from="admin@xmpp.evyton.com" type="result" to="admin@xmpp.evyton.com/Alekss" id="some_id">
    <query
        xmlns="urn:xmpp:search_notification:tmp">
        <search type="result">
            <result>[{"time_last_message":0,"time_delete":0,"time_create":1422978630,"rating":0,"count_users_all":0,"count_users_online":0,"primary_id":208,"longitude":0,"latitude":0,"name":"\u043d\u043d\u043d\u043d\u043d\u043d","description":"\u0443\u0443\u0443\u0443\u0443\u043a","additional_id":"20","href_avatar":"","type":"","author":"khirthe","id":208,"room":"20"}]</result>
        </search>
    </query>
</iq>
```

```json
[
    {
        "time_last_message": 0,
        "time_delete": 0,
        "time_create": 1422978630,
        "rating": 0,
        "count_users_all": 0,
        "count_users_online": 0,
        "primary_id": 208,
        "longitude": 0,
        "latitude": 0,
        "name": "нннннн",
        "description": "ууууук",
        "additional_id": "20",
        "href_avatar": "",
        "type": "",
        "author": "khirthe",
        "id": 208,
        "room": "20"
    }
]
```