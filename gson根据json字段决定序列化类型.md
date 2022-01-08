典型场景：
response中有个字段type，决定返回的具体对象类型。
gson中可以使用JsonDeserializer简单处理这个问题
例子如下：
```
public class NotionParentDeserializer implements JsonDeserializer<NotionParent> {
    @Override
    public NotionParent deserialize(JsonElement json, Type typeOfT, JsonDeserializationContext context) throws JsonParseException {
        JsonObject jsonObject = json.getAsJsonObject();
        JsonElement jsonType = jsonObject.get("type");
        if (jsonType == null) {
            return new NotionParent();
        }
        String type = jsonType.getAsString();
        NotionParent.NotionParentType notionParentType= NotionParent.NotionParentType.valueOf(type);
        switch (notionParentType){
            case DATABSE:return new NotionDatabaseParent();
            case PAGE:return new NotionPageParent();
            case WORKSPACE:return new NotionWorkspaceParent();
        }
        return new NotionParent();
    }
}
```

然后在gson对象创建的时候注册
```        
        GsonBuilder gsonBuilder = new GsonBuilder();
        gsonBuilder.registerTypeAdapter(NotionParent.class, new NotionParentDeserializer());

```