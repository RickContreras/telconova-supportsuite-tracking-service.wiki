<html>
<body>
<h3>📊 Prometheus + Grafana</h3>
<p>Prometheus se integra a través de Spring Boot Actuator + Micrometer:</p>
<p><strong>No necesitas carpeta nueva</strong>, solo:</p>
<ul>
<li>
<p>Agregar <code inline="">spring-boot-starter-actuator</code> y <code inline="">micrometer-registry-prometheus</code> al <code inline="">pom.xml</code>.</p>
</li>
<li>
<p>Exponer el endpoint <code inline="">/actuator/prometheus</code></p>
</li>
<li>
<p>Crear clase opcional <code inline="">MetricsConfig.java</code> en <code inline="">config/</code> para métricas personalizadas.</p>
</li>
</ul>
<hr>
<h2>🧩 Archivos clave a incluir</h2>
<h3><code inline="">application.yml</code></h3>
<pre><code class="language-yaml">management:
  endpoints:
    web:
      exposure:
        include: "health,info,prometheus"
  metrics:
    export:
      prometheus:
        enabled: true
</code></pre>
<h3><code inline="">MetricsConfig.java</code></h3>
<pre><code class="language-java">@Configuration
public class MetricsConfig {
    
    @Bean
    public Counter avanceRegistradoCounter(MeterRegistry registry) {
        return Counter.builder("tracking.avances.creados.total")
                .description("Total de avances registrados")
                .register(registry);
    }
}
</code></pre>
<p>Puedes usar esta métrica dentro del <code inline="">AvanceService</code>.</p>
<hr>

Algunos links importantes:

* https://docs.spring.io/spring-boot/reference/actuator/index.html
* https://docs.micrometer.io/micrometer/reference/
* Un video de ejemplo: https://www.youtube.com/watch?v=JnO0Oh9J6Iw

</body>
</html>