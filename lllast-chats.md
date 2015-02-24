#### Недавнии чаты

```xml
<iq id='some_id'
    type='get'>
  <query xmlns='urn:xmpp:recently_room:tmp'>
    <search>
      <offset>0</offset>
      <limit>10</limit>
      <user>walsh.minnie</user>
    </search>
  </query>
</iq>
```

```xml
<iq from="admin@xmpp.evyton.com" type="result" to="admin@xmpp.evyton.com/Alekss" id="some_id">
    <query
        xmlns="urn:xmpp:recently_room:tmp">
        <search type="result">
            <result>[{"count":0,"room":"29"},{"time_last_message":0,"time_delete":0,"time_create":1423558514,"rating":0,"count_users_all":0,"count_users_online":0,"primary_id":235,"longitude":0,"latitude":0,"name":"\u0442\u0435\u0441\u0442\u043e \u0410\u043b\u0435\u043a\u0441\u0435\u044f","description":"\u041f\u0440\u043e\u0432\u0435\u0440\u043a\u0438","additional_id":"31","href_avatar":"http:\/\/i.evyton.com\/image\/f5b037db78cc40cb86057d1bbcebd9cb\/xotfrnegta.jpg","type":"","author":"walsh.minnie","id":235,"count":1,"room":"31"},{"time_last_message":0,"time_delete":0,"time_create":1423557908,"rating":0,"count_users_all":0,"count_users_online":0,"primary_id":233,"longitude":0,"latitude":0,"name":"\u0431\u0438\u0437\u043d\u0435\u0441 ","description":"\u0411\u0438\u0437\u043d\u0435\u0441 \u043e\u043f\u0438\u0441\u0430\u043d\u0438\u0435","additional_id":"30","href_avatar":"http:\/\/i.evyton.com\/image\/2f89397eaab74e59a3c6f91d274202c5\/nmrrsvhrry.jpg","type":"","author":"walsh.minnie","id":233,"room":"30"},{"count":0,"room":"28"},{"count":0,"room":"%d0%b0%d0%bb%d0%b5%d0%ba%d1%81%d0%b5%d0%b9"},{"time_last_message":0,"time_delete":0,"time_create":1423054311,"rating":0,"count_users_all":0,"count_users_online":0,"primary_id":212,"longitude":0,"latitude":0,"name":"New Room From the wall","description":"","additional_id":"22","href_avatar":"","type":"","author":"walsh.minnie","id":212,"room":"22"},{"time_last_message":0,"time_delete":0,"time_create":1423044602,"rating":0,"count_users_all":0,"count_users_online":0,"primary_id":210,"longitude":342,"latitude":652,"name":"cats","description":"\u0417\u0434\u0435\u0441\u044c \u043a\u0443\u0447\u0430 \u043d\u044f\u0448\u043d\u044b\u0445 \u043a\u043e\u0448\u0435\u043a","additional_id":"1","href_avatar":"http:\/\/i.huffpost.com\/gen\/964776\/thumbs\/o-CATS-KILL-BILLIONS-facebook.jpg","type":"","author":"khirthe","id":210,"room":"1"},{"time_last_message":0,"time_delete":0,"time_create":1422959256,"rating":0,"count_users_all":0,"count_users_online":0,"primary_id":199,"longitude":0,"latitude":0,"name":"some thing for vcard tests","description":"","additional_id":"0","href_avatar":"","type":"","author":"khirthe","id":199,"room":"0"},{"count":0,"room":"10"},{"count":0,"room":"4"}]</result>
        </search>
    </query>
</iq>
```

```json
[
    {
        "count": 0,
        "room": "29"
    },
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
        "id": 235,
        "count": 1,
        "room": "31"
    },
    {
        "time_last_message": 0,
        "time_delete": 0,
        "time_create": 1423557908,
        "rating": 0,
        "count_users_all": 0,
        "count_users_online": 0,
        "primary_id": 233,
        "longitude": 0,
        "latitude": 0,
        "name": "бизнес ",
        "description": "Бизнес описание",
        "additional_id": "30",
        "href_avatar": "http://i.evyton.com/image/2f89397eaab74e59a3c6f91d274202c5/nmrrsvhrry.jpg",
        "type": "",
        "author": "walsh.minnie",
        "id": 233,
        "room": "30"
    },
    {
        "count": 0,
        "room": "28"
    },
    {
        "count": 0,
        "room": "%d0%b0%d0%bb%d0%b5%d0%ba%d1%81%d0%b5%d0%b9"
    },
    {
        "time_last_message": 0,
        "time_delete": 0,
        "time_create": 1423054311,
        "rating": 0,
        "count_users_all": 0,
        "count_users_online": 0,
        "primary_id": 212,
        "longitude": 0,
        "latitude": 0,
        "name": "New Room From the wall",
        "description": "",
        "additional_id": "22",
        "href_avatar": "",
        "type": "",
        "author": "walsh.minnie",
        "id": 212,
        "room": "22"
    },
    {
        "time_last_message": 0,
        "time_delete": 0,
        "time_create": 1423044602,
        "rating": 0,
        "count_users_all": 0,
        "count_users_online": 0,
        "primary_id": 210,
        "longitude": 342,
        "latitude": 652,
        "name": "cats",
        "description": "Здесь куча няшных кошек",
        "additional_id": "1",
        "href_avatar": "http://i.huffpost.com/gen/964776/thumbs/o-CATS-KILL-BILLIONS-facebook.jpg",
        "type": "",
        "author": "khirthe",
        "id": 210,
        "room": "1"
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
        "id": 199,
        "room": "0"
    },
    {
        "count": 0,
        "room": "10"
    },
    {
        "count": 0,
        "room": "4"
    }
]
```