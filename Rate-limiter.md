**Description:** Applies [rate limiting](https://en.wikipedia.org/wiki/Rate_limiting) to request forwarding process.
Check [here](https://resilience4j.github.io/resilience4j/#_ratelimiter) for detailed information about rate limiter configuration.
Charon will collect rate limiter's metrics if a `MeterRegistry` is provided to the rate limiter's configuration.\
**Set by default:** No\
**Configuration API and defaults:**
```java
import static com.github.mkopylec.charon.configuration.CharonConfigurer.charonConfiguration;
import static com.github.mkopylec.charon.forwarding.interceptors.resilience.RateLimiterConfigurer.rateLimiter;
import static io.github.resilience4j.ratelimiter.RateLimiterConfig.custom;

@Configuration
class CharonConfiguration {

    @Bean
    CharonConfigurer charonConfigurer() {
        return charonConfiguration()
                .set(rateLimiter()
                        .configuration(custom().timeoutDuration(ZERO).limitRefreshPeriod(ofSeconds(1)).limitForPeriod(100))
                        .meterRegistry(null));
    }
}
```