**Description:** Forwards incoming requests asynchronously.
The forwarder does not wait for request forwarding process to finish, it immediately returns HTTP 202 Accepted response to the client.
Separate, configurable thread pool is used to forward the incoming requests.\
**Set by default:** No\
**Configuration API and defaults:**
```java
import static com.github.mkopylec.charon.configuration.CharonConfigurer.charonConfiguration;
import static com.github.mkopylec.charon.forwarding.interceptors.async.AsynchronousForwarderConfigurer.asynchronousForwarder;
import static com.github.mkopylec.charon.forwarding.interceptors.async.ThreadPoolConfigurer.threadPool;

@Configuration
class CharonConfiguration {

    @Bean
    CharonConfigurer charonConfigurer() {
        return charonConfiguration()
                .set(asynchronousForwarder()
                        .set(threadPool().coreSize(3).maximumSize(20)));
    }
}
```