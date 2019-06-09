**Description:** Applies a [circuit breaker](https://en.wikipedia.org/wiki/Circuit_breaker) design pattern to request forwarding process.
Check [here](https://resilience4j.github.io/resilience4j/#_circuitbreaker) for detailed information about circuit breaker configuration.
Charon will collect circuit breaker's metrics if a `MeterRegistry` is provided to the circuit breaker's configuration.\
**Set by default:** No\
**Configuration API and defaults:**
```java
import static com.github.mkopylec.charon.configuration.CharonConfigurer.charonConfiguration;
import static com.github.mkopylec.charon.forwarding.interceptors.resilience.CircuitBreakerConfigurer.circuitBreaker;
import static io.github.resilience4j.circuitbreaker.CircuitBreakerConfig.custom;

@Configuration
class CharonConfiguration {

    @Bean
    CharonConfigurer charonConfigurer() {
        return charonConfiguration()
                .set(circuitBreaker()
                        .configuration(custom().recordExceptions(Throwable.class))
                        .meterRegistry(null));
    }
}
```