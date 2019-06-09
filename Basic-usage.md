Create a Spring Boot web application:
```java
@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```
Configure Charon by creating a `CharonConfigurer` Spring bean:
```java
import static com.github.mkopylec.charon.configuration.CharonConfigurer.charonConfiguration;
import static com.github.mkopylec.charon.configuration.RequestMappingConfigurer.requestMapping;
import static com.github.mkopylec.charon.forwarding.interceptors.rewrite.RequestServerNameRewriterConfigurer.requestServerNameRewriter;

@Configuration
class CharonConfiguration {

    @Bean
    CharonConfigurer charonConfigurer() {
        return charonConfiguration()
                .set(requestServerNameRewriter().outgoingServers("host1:8080", "host2:8081"))
                .add(requestMapping("all requests mapping"));
    }
}
```
When an application is configured like above then every incoming request will be forwarded to _http://host1:8080_ or _http://host2:8081_.

[<< previous](https://github.com/mkopylec/charon-spring-boot-starter/wiki/Installation) | [next >>](https://github.com/mkopylec/charon-spring-boot-starter/wiki/Request-mappings)