Charon also provides an API for setting custom configuration properties.
The set properties can be read in any request forwarding interceptor via `HttpRequestExecution` API.
For example:
```java
import static com.github.mkopylec.charon.configuration.CharonConfigurer.charonConfiguration;
import static com.github.mkopylec.charon.forwarding.CustomConfigurer.custom;

@Configuration
class CharonConfiguration {

    @Bean
    CharonConfigurer charonConfigurer() {
        return charonConfiguration()
                .set(custom()
                        .set("integer-property", 666));
    }
}
```
```java
class CustomInterceptor implements RequestForwardingInterceptor {

    @Override
    public <http-response> forward(HttpRequest request, HttpRequestExecution execution) {
        int property = execution.getCustomProperty("integer-property");
        ...
    }
    
    ...
}
```

[<< previous](https://github.com/mkopylec/charon-spring-boot-starter/wiki/HTTP-client) | [next >>](https://github.com/mkopylec/charon-spring-boot-starter/wiki/Examples)