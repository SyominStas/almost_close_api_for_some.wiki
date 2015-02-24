### Получение популярных поисковых запросов

```xml
<iq id='some_id'
    type='get'>
    <query
        xmlns='urn:xmpp:get_populary_query_by_rooms:tmp'>
        <search>
            <offset>0</offset>
            <limit>2</limit>
        </search>
    </query>
</iq>
```
ответ
```xml
<iq from="admin@xmpp.evyton.com" type="result" to="admin@xmpp.evyton.com/Alekss" id="some_id">
    <query
        xmlns="urn:xmpp:get_populary_query_by_rooms:tmp">
        <search type="result">
            <item>Алекc</item>
            <item>Алек</item>
        </search>
    </query>
</iq>
```