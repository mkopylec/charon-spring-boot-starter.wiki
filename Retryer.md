**Description:** Retries request forwarding process under the configured circumstances.
Check [here](https://resilience4j.github.io/resilience4j/#_retry) for detailed information about retryer configuration.
Charon will collect retryer's metrics if a `MeterRegistry` is provided to the retryer's configuration.\
**Set by default:** No\
**Configuration API and defaults:**
```java
import static com.github.mkopylec.charon.configuration.CharonConfigurer.charonConfiguration;
import static com.github.mkopylec.charon.forwarding.interceptors.resilience.RetryerConfigurer.retryer;
import static io.github.resilience4j.retry.RetryConfig.custom;

@Configuration
class CharonConfiguration {

    @Bean
    CharonConfigurer charonConfigurer() {
        return charonConfiguration()
                .set(retryer()
                        .configuration(custom().waitDuration(ofMillis(10)).retryOnResult(result -> ((HttpResponse) result).getStatusCode().is5xxServerError()).retryOnException(throwable -> true))
                        .meterRegistry(null));
    }
}
```