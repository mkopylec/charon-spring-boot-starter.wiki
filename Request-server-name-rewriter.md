**Description:** Defines outgoing servers for incoming requests.
Load balancing can also be configured by the interceptor's API.
Default load balancer randomly chooses the outgoing host.
Custom load balancer can be created by implementing `LoadBalancer` and extending `LoadBalancerConfigurer`.\
**Set by default:** No\
**Configuration API and defaults:**
```java
import static com.github.mkopylec.charon.configuration.CharonConfigurer.charonConfiguration;
import static com.github.mkopylec.charon.forwarding.interceptors.rewrite.RandomLoadBalancerConfigurer.randomLoadBalancer;
import static com.github.mkopylec.charon.forwarding.interceptors.rewrite.RequestServerNameRewriterConfigurer.requestServerNameRewriter;

@Configuration
class CharonConfiguration {

    @Bean
    CharonConfigurer charonConfigurer() {
        return charonConfiguration()
                .set(requestServerNameRewriter()
                        .outgoingServers()
                        .loadBalancer(randomLoadBalancer()));
    }
}
```