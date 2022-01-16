思路参考：https://ejin66.github.io/2018/12/19/gson-enum.html
大佬使用的是kotlin，而且对string的处理有点问题。
修改思路有两种，一种是直接反射拿getCode方法，invoke，但是这个属于软约束了。
另一种是定义一个接口，让所有enum都实现，然后强制类型变化，在调用接口的getCode方法。
代码：
```
public class EnumTypeAdapterFactory implements TypeAdapterFactory {
    @Override
    public <T> TypeAdapter<T> create(Gson gson, TypeToken<T> typeToken) {
        if (!typeToken.getRawType().isEnum()) {
            return null;
        }
        Map<Object, String> map = new HashMap<>();
        Arrays.stream(typeToken.getRawType().getEnumConstants()).forEach(e -> {
            CommonEnum tt = (CommonEnum) e;
            map.put(tt, tt.getCode());
        });
        return new TypeAdapter<T>() {
            @Override
            public void write(JsonWriter jsonWriter, T t) throws IOException {
                if (t == null) {
                    return;
                }
                jsonWriter.value(map.get(t));
            }

            @Override
            public T read(JsonReader jsonReader) throws IOException {
                if (jsonReader.peek() == JsonToken.NULL) {
                    jsonReader.nextNull();
                    return null;
                } else {
                    String source = jsonReader.nextString();
                    for (Map.Entry<Object, String> entry : map.entrySet()) {
                        if (entry.getValue().equals(source)) {
                            return (T) entry.getKey();
                        }
                    }
                    return null;
                }
            }
        };
    }
}

```