<h2>✅ Patrones recomendados para <code inline="">tracking-service</code></h2>

Patrón | Descripción y cómo aplicarlo aquí
-- | --
Repository | Encapsula el acceso a datos (JPA, SQL) en interfaces limpias. 👉 AvanceRepository, EvidenciaRepository.
Service Layer | Lógica de negocio central. 👉 AvanceService debería contener validaciones y orquestación.
DTO (Data Transfer Object) | Separa entidad y payload de entrada/salida REST o WS. 👉 AvanceRequestDTO, AvanceResponseDTO.
Event Publisher (Pub/Sub) | Permite emitir eventos como avance.registrado, usando RabbitMQ.
Strategy (opcional) | Para elegir backend de almacenamiento (MinIO, S3, Azure). 👉 StorageService con varias implementaciones.
Mapper | Conversión entre DTO y entidades. 👉 AvanceMapper con MapStruct o manual.
Builder (opcional) | Para construir objetos complejos como AvanceNotification.
Circuit Breaker / Retry | Para evitar fallos cuando usas dependencias externas (S3, RabbitMQ). Usa Resilience4j.
Decorator (opcional) | Para enriquecer funciones como envío de métricas o logs en servicios.


<hr>
<h2>📚 Recursos útiles para implementar este microservicio</h2>
<h3>🏗️ Arquitectura &amp; diseño</h3>
<ul>
<li>
<p>🔗 <a href="https://12factor.net/">12 Factor App</a> – Principios fundamentales para microservicios</p>
</li>
<li>
<p>🔗 <a href="https://developers.redhat.com/articles/best-practices-microservices">Microservices Best Practices - Red Hat</a></p>
</li>
<li>
<p>🔗 <a href="https://microservices.io/">Microservice Patterns by Chris Richardson</a> – Catálogo excelente de patrones y anti-patrones</p>
</li>
</ul>
<hr>
<h3>☕ Spring Boot específico</h3>
<ul>
<li>
<p>🔗 <a href="https://docs.spring.io/spring-boot/docs/current/reference/html/">Spring Boot Reference Guide</a></p>
</li>
<li>
<p>🔗 <a href="https://www.baeldung.com/spring-amqp">RabbitMQ + Spring Boot</a> – Enviar y recibir eventos</p>
</li>
<li>
<p>🔗 <a href="https://www.baeldung.com/spring-websockets-send-message-to-user">Spring Boot + WebSocket + STOMP</a></p>
</li>
<li>
<p>🔗 <a href="https://www.callicoder.com/spring-boot-actuator-metrics-prometheus-grafana/">Spring Boot with Prometheus + Grafana</a></p>
</li>
<li>
<p>🔗 <a href="https://www.baeldung.com/liquibase-refactor-schema-of-java-app">Liquibase Spring Boot Example</a></p>
</li>
</ul>
<hr>
<h3>🧪 Testing</h3>
<ul>
<li>
<p>🔗 <a href="https://www.testcontainers.org/modules/rabbitmq/">Testcontainers for RabbitMQ + PostgreSQL</a></p>
</li>
<li>
<p>🔗 <a href="https://www.baeldung.com/integration-testing-in-spring">MockMvc for REST testing</a></p>
</li>
</ul>
<hr>
<h3>🧰 Observabilidad y métricas</h3>
<ul>
<li>
<p>🔗 <a href="https://micrometer.io/docs/registry/prometheus">Micrometer + Prometheus</a></p>
</li>
<li>
<p>🔗 <a href="https://grafana.com/grafana/dashboards/?search=spring">Grafana Dashboards for Spring Boot</a></p>
</li>
</ul>
<hr>
<h3>📁 Plantillas y boilerplate (open source)</h3>
<ul>
<li>
<p>🔗 <a href="https://github.com/jhipster/jhipster-sample-app">jhipster/jhipster-sample-app</a></p>
</li>
<li>
<p>🔗 <a href="https://github.com/eugenp/tutorials">eugenp/tutorials</a> – Código Baeldung completo</p>
</li>
<li>
<p>🔗 <a href="https://github.com/spring-petclinic/spring-petclinic-microservices">spring-petclinic-microservices</a></p>
</li>
</ul>
<hr>
