添加okhttp的日志拦截器
<dependency>
            <groupId>com.squareup.okhttp3</groupId>
            <artifactId>logging-interceptor</artifactId>
            <version>3.14.9</version>
        </dependency>
版本和Retrofit中引入的okhttp版本保持一致
```
    HttpLoggingInterceptor logInterceptor = new HttpLoggingInterceptor();
        logInterceptor.setLevel(HttpLoggingInterceptor.Level.BODY);
 OkHttpClient okHttpClient = new OkHttpClient.Builder()
                .addInterceptor(logInterceptor).build()

 retrofit = new Retrofit.Builder().client(okHttpClient) .baseUrl(baseUrl)
                .build();
```