#### Получение новых чатов 

```xml
<iq id='some_id'
    type='get'>
  <query xmlns='urn:xmpp:search_room:tmp'>
    <search>
      <offset>0</offset>
      <limit>2</limit>
      <sort_users_date_create>2</sort_users_date_create>
    </search>
  </query>
</iq>
```

```xml
<iq from="admin@xmpp.evyton.com" type="result" to="admin@xmpp.evyton.com/Alekss" id="some_id">
    <query
        xmlns="urn:xmpp:search_user:tmp">
        <search type="result">
            <result>{"matches":[{"time_last_message":0,"time_delete":0,"time_create":1423558514,"rating":0,"count_users_all":0,"count_users_online":0,"primary_id":235,"longitude":0,"latitude":0,"name":"\u0442\u0435\u0441\u0442\u043e \u0410\u043b\u0435\u043a\u0441\u0435\u044f","description":"\u041f\u0440\u043e\u0432\u0435\u0440\u043a\u0438","additional_id":"31","href_avatar":"http:\/\/i.evyton.com\/image\/f5b037db78cc40cb86057d1bbcebd9cb\/xotfrnegta.jpg","type":"","author":"walsh.minnie","id":235},{"time_last_message":0,"time_delete":0,"time_create":1423558178,"rating":0,"count_users_all":0,"count_users_online":0,"primary_id":234,"longitude":0,"latitude":0,"name":"\u0431\u0438\u0437\u043d\u0435\u0441 ","description":"\u0411\u0438\u0437\u043d\u0435\u0441 \u043e\u043f\u0438\u0441\u0430\u043d\u0438\u0435","additional_id":"006","href_avatar":"http:\/\/i.evyton.com\/image\/2f89397eaab74e59a3c6f91d274202c5\/nmrrsvhrry.jpg","type":"","author":"chadd34","id":234}],"total":"17","total_found":"17"}</result>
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
        },
        {
            "time_last_message": 0,
            "time_delete": 0,
            "time_create": 1423558178,
            "rating": 0,
            "count_users_all": 0,
            "count_users_online": 0,
            "primary_id": 234,
            "longitude": 0,
            "latitude": 0,
            "name": "бизнес ",
            "description": "Бизнес описание",
            "additional_id": "006",
            "href_avatar": "http://i.evyton.com/image/2f89397eaab74e59a3c6f91d274202c5/nmrrsvhrry.jpg",
            "type": "",
            "author": "chadd34",
            "id": 234
        }
    ],
    "total": "17",
    "total_found": "17"
}
```