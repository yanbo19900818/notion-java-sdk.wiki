gson默认对enum的处理比较糟糕，直接使用的name。
但是通常大家都需要将json中的value转化为enum的code或者value。
gson中比较快的做法，是使用@SerializedName
例如：
```

```