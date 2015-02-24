### Изменение данных chat или user

- user jid - username@xmpp.evyton.com
- room jid - chatname@conference.xmpp.evyton.com

- { username , chatname } -> entity identificator
- { xmpp.evyton.com , conference.xmpp.evyton.com } -> entity service

#### 1 шаг 

Запросить vCard 
```xml
<iq to='username@xmpp.evyton.com'
    id='v1'
    type='get'>
  <vCard xmlns='vcard-temp'/>
</iq>
```

Сервер вернет vCard
```xml
<iq id='v1'
    from='username@xmpp.evyton.com'
    type='result'>
  <vCard xmlns='vcard-temp'>
    <FIELD1>data1</FIELD1>
    <FIELD2>data2</FIELD2>
    <FIELD3>data3</FIELD3>
    <FIELD4>data4</FIELD4>
    <FIELD5>data5</FIELD5>
    <FIELD6>data6</FIELD6>
  </vCard>
</iq>
```

#### Шаг 2
Изменить необходимое поле в vcard и отослать на сервер

data1 -> newdata

```xml
<iq id='v1'
    to='username@xmpp.evyton.com'
    type='set'>
  <vCard xmlns='vcard-temp'>
    <FIELD1>newdata</FIELD1>
    <FIELD2>data2</FIELD2>
    <FIELD3>data3</FIELD3>
    <FIELD4>data4</FIELD4>
    <FIELD5>data5</FIELD5>
    <FIELD6>data6</FIELD6>
  </vCard>
</iq>
```

