<html>
<body>
<ul>
<li>
<p>Cambiar de proveedor sin tocar el core del sistema.</p>
</li>
<li>
<p>Escribir pruebas más fácilmente (incluso locales con MinIO).</p>
</li>
<li>
<p>Cumplir con el principio <strong>Open/Closed</strong> y la <strong>Inversión de Dependencias</strong> (SOLID).</p>
</li>
</ul>
<hr>
<h2>✅ ¿Qué debes hacer?</h2>
<h3>1. <strong>Definir una interfaz común</strong></h3>
<p>Define una interfaz como <code inline="">StorageService</code> que tenga métodos genéricos como:</p>
<pre><code class="language-java">public interface StorageService {
    String upload(File file, String path);
    InputStream download(String fileKey);
    void delete(String fileKey);
}
</code></pre>
<hr>
<h3>2. <strong>Implementaciones específicas</strong> en subpaquetes:</h3>
<pre><code class="language-bash">storage/
├── StorageService.java              # Interfaz común
├── model/
│   └── UploadedFile.java            # Metadata del archivo
├── s3/
│   └── S3StorageService.java
├── azure/
│   └── AzureBlobStorageService.java
├── minio/
│   └── MinioStorageService.java
</code></pre>
<blockquote>
<p>Cada clase implementa la interfaz usando el SDK del proveedor correspondiente.</p>
</blockquote>
<hr>
<h3>3. <strong>Inyección condicional por configuración</strong></h3>
<p>Usa <code inline="">@ConditionalOnProperty</code> en cada implementación:</p>
<pre><code class="language-java">@Service
@ConditionalOnProperty(name = "storage.provider", havingValue = "s3")
public class S3StorageService implements StorageService {
    // implementación usando AWS SDK
}
</code></pre>
<p>En <code inline="">application.yml</code>:</p>
<pre><code class="language-yaml">storage:
  provider: s3 # o azure, o minio
</code></pre>
<hr>
<h3>4. <strong>Usar la interfaz donde lo necesites</strong></h3>
<p>Por ejemplo, en <code inline="">EvidenciaService</code>:</p>
<pre><code class="language-java">@Service
@RequiredArgsConstructor
public class EvidenciaService {

    private final StorageService storageService;

    public String guardarArchivo(MultipartFile archivo) {
        return storageService.upload(archivo, "avances/");
    }
}
</code></pre>
<hr>
<h2>🧠 Bonus: puedes incluso usar <code inline="">strategy pattern</code> explícitamente</h2>
<p>Si algún día necesitas <strong>elegir en tiempo de ejecución el backend</strong>, podrías usar un <code inline="">StorageStrategyFactory</code>.</p>
<hr>
<h2>📦 Dependencias necesarias por backend</h2>

Proveedor | Dependencia Maven
-- | --
AWS S3 | software.amazon.awssdk:s3
Azure Blob | com.azure:azure-storage-blob
MinIO | io.minio:minio

</body>
</html>