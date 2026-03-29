# Java 18 (JDK 18)

## 1. Çıkış yılı

**Mart 2022**.

## 2. Bu sürümde öne çıkanlar

- **UTF-8 varsayılan charset** — `Charset.defaultCharset()` ve dosya API’leri tutarlı şekilde UTF-8 (platform locale’den bağımsız varsayılan).
- **Simple Web Server** — `jwebserver` komutu ve `com.sun.net.httpserver` ile hızlı statik dosya sunumu (geliştirme amaçlı).
- **Code snippets in Java API documentation (JEP 416)** — `@snippet` ile dokümantasyon içi örnekler (kalıcı iyileştirme yolu).
- **Foreign Function & Memory API (incubator)** evrimi.
- **Pattern matching for `switch` (preview)**.

## 3. Önceki sürüme göre farklar (17 → 18)

UTF-8 varsayılanı, Windows’ta “garip encoding” sınıf hatalarını azaltır. Basit HTTP sunucusu ile mock/statik test hızlanır.

## 4. Kod ile açıklama

### 4.1 Varsayılan charset gözlemi

```java
import java.nio.charset.Charset;

public class DefaultCharset {
    public static void main(String[] args) {
        System.out.println(Charset.defaultCharset());
    }
}
```

Java 18+’da çoğu ortamda `UTF-8` görülür.

### 4.2 `Files.readString` ile UTF-8 metin

```java
import java.nio.file.Files;
import java.nio.file.Path;

public class ReadUtf8 {
    public static void main(String[] args) throws Exception {
        Path p = Path.of("note.txt");
        if (Files.exists(p)) {
            System.out.println(Files.readString(p));
        }
    }
}
```

### 4.3 Basit HTTP sunucu (API iskeleti — geliştirme)

```java
import com.sun.net.httpserver.HttpServer;
import java.io.OutputStream;
import java.net.InetSocketAddress;
import java.nio.charset.StandardCharsets;

public class TinyServer {
    public static void main(String[] args) throws Exception {
        HttpServer server = HttpServer.create(new InetSocketAddress(8080), 0);
        server.createContext("/health", ex -> {
            byte[] msg = "ok".getBytes(StandardCharsets.UTF_8);
            ex.sendResponseHeaders(200, msg.length);
            try (OutputStream os = ex.getResponseBody()) {
                os.write(msg);
            }
        });
        server.start();
        System.out.println("http://localhost:8080/health");
    }
}
```

**Not**: `com.sun.net.httpserver` üretimde genelde Spring Boot, Jetty, Undertow tercih edilir.

## 5. Gerçek hayatta / backend

UTF-8 varsayılanı, **log dosyası**, **config**, **CSV** taşınabilirliğini artırır. `jwebserver` ile frontend build çıktısını hızlıca servis etmek mümkündür.

## 6. Mini proje / senaryo

**Senaryo**: `HttpServer` ile `/metrics` endpoint’inde sabit Prometheus formatında metin dönen mini servis yazın; gerçek metrikler için Micrometer kullanımına köprüleyin.

## 7. Mülakat

**S: UTF-8 varsayılanı neyi bozabilir?**  
C: Eski Windows uygulamaları locale’ye güveniyorsa beklenmedik karakterler; migration’da test gerekir.

**S: `com.sun` paketi stabil mi?**  
C: JDK modülünde; yine de API seviyesinde “standart” çerçeve tercih edilir.

**S: Java 18 LTS mi?**  
C: Hayır.
