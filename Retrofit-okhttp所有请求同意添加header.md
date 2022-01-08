# Retrofit/okhttp所有请求同意添加header

retrofit添加httpheader的方式主要有三种

1、接口维度静态添加

在调用的接口上添加`@Headers注解`，例如：

```jsx
@Headers("Cache-Control: max-age=640000")
@GET("widget/list")
Call<List<Widget>> widgetList();

@Headers({
    "Accept: application/vnd.github.v3.full+json",
    "User-Agent: Retrofit-Sample-App"
})
@GET("users/{username}")
Call<User> getUser(@Path("username") String username);
```

2、动态添加

入参作为header:

```jsx
@GET("widget/list")
Call<List<Widget>> widgetList(@Header("token")String token);

```

入参批量设置header

```jsx

@GET("widget/list")
Call<List<Widget>> widgetList(@HeaderMap Map<String, String> headers);
```

3、全局添加header

okhttpclient使用拦截器添加header，然后用构造出来的okhttpclient添加

```jsx
OkHttpClient okHttpClient = new OkHttpClient.Builder().addInterceptor(new Interceptor() {
            @Override
            public Response intercept(Chain chain) throws IOException {
                Request request = chain.request().newBuilder().addHeader("token", Token).build();
                return chain.proceed(request);
            }
        }).build();
retrofit = new Retrofit.Builder().client(okHttpClient)
                .baseUrl(baseUrl)
                .build();
```