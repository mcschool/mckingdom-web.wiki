## Javaでサーバーにリクエストを投げる
```
JsonObject obj = new JsonObject();
obj.addProperty("uuid", event.getPlayer().getUniqueId().toString());
obj.addProperty("name", event.getPlayer().getDisplayName());
JsonObject response = req.post("/api/game/players", obj);
System.out.println(response);
```

responseに↓みたいなデータが入っている(場合)
```
{
  "created_at":"Sat, 27 Jul 2019 16:35:55 GMT",
  "email":null,
  "id":2,
  "last_login_at":"Wed, 31 Jul 2019 15:12:57 GMT",
  "login_count":6,
  "name":"keigos503",
  "password":null,
  "pvp_max_kill_streaks":0,
  "pvp_total_kills":0,
  "role":null,
  "updated_at":"Sat, 27 Jul 2019 16:35:55 GMT",
  "uuid":"b969cfed-a46a-4802-a7b0-7870f2dfa718"
}
```

ログインカウントを取得する場合
```
int loginCount = Integer.parseInt(response.get("login_count").toString());
System.out.println(loginCount);
```

名前を取得する場合
```
String name = response.get("name");
System.out.println(name);
```