# Java 11 (JDK 11)

## 1. Çıkış yılı

**Eylül 2018**. **LTS** sürümü. Java 8’den sonra kurumsal geçişin ana hedeflerinden biri oldu.

## 2. Bu sürümde öne çıkanlar

- **`var` ile yerel tip çıkarımı** (lambda parametrelerinde değil).
- **Yeni HTTP Client** (`java.net.http`) — HTTP/2, async istek, timeout ve builder API.
- **`String` yardımcıları**: `isBlank`, `lines`, `strip`, `repeat`, `transform`.
- **Dosya API**: `readString` / `writeString` (`Files`).
- **`Optional`**: `isEmpty()` eklendi.
- **Nest-based access** — iç sınıf erişim kontrolü bytecode düzeyinde temizlendi.
- **Flight Recorder** üretimde kullanılabilir hale geldi (ticari koşullar Oracle’a göre değişir; OpenJDK dağıtımlarında genelde açıktır).
- **ZGC** deneysel olarak eklendi (sürüm notlarına göre evrim).
- **Java EE / CORBA modülleri kaldırıldı** — Jakarta EE ayrı ekosistem.

## 3. Önceki sürüme göre farklar (10 → 11)

| Konu | 10 | 11 |
|------|----|----|
| HTTP istemcisi | Üçüncü parti / eski `HttpURLConnection` | Standart `HttpClient` |
| String işleme | Manuel trim/blank kontrolü | `isBlank`, `strip` |
| LTS | Hayır | Evet |
| Küçük program çalıştırma | — | `java Hello.java` (tek dosya) kaynak modu |

## 4. Kod ile açıklama

### 4.1 `var` ile okunabilirlik

```java
import java.util.ArrayList;
import java.util.List;

public class VarDemo {
    public static void main(String[] args) {
        var names = new ArrayList<String>();
        names.add("ada");
        List<String> copy = List.copyOf(names); // Java 10+ immutable copy
        for (var n : copy) {
            System.out.println(n);
        }
    }
}
```

**Stil**: `var` aşırı kullanılmamalı; sağ taraf tipi net değilse açık tip yazın.

### 4.2 HTTP Client — senkron GET

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;

public class HttpGet {
    public static void main(String[] args) throws Exception {
        HttpClient client = HttpClient.newBuilder()
            .connectTimeout(Duration.ofSeconds(5))
            .build();
        HttpRequest req = HttpRequest.newBuilder()
            .uri(URI.create("https://httpbin.org/get"))
            .timeout(Duration.ofSeconds(10))
            .GET()
            .build();
        HttpResponse<String> res = client.send(req, HttpResponse.BodyHandlers.ofString());
        System.out.println(res.statusCode());
        System.out.println(res.body().substring(0, Math.min(200, res.body().length())));
    }
}
```

### 4.3 HTTP Client — async

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.util.concurrent.CompletableFuture;

public class HttpAsync {
    public static void main(String[] args) {
        HttpClient c = HttpClient.newHttpClient();
        HttpRequest r = HttpRequest.newBuilder(URI.create("https://httpbin.org/delay/1")).GET().build();
        CompletableFuture<HttpResponse<String>> fut =
            c.sendAsync(r, HttpResponse.BodyHandlers.ofString());
        fut.thenApply(HttpResponse::statusCode).thenAccept(System.out::println).join();
    }
}
```

### 4.4 `Files.readString` / `writeString`

```java
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;

public class FileStrings {
    public static void main(String[] args) throws Exception {
        Path p = Path.of("config", "app.json");
        Files.createDirectories(p.getParent());
        Files.writeString(p, "{\"port\":8080}", StandardCharsets.UTF_8);
        String s = Files.readString(p, StandardCharsets.UTF_8);
        System.out.println(s);
    }
}
```

### 4.5 `String` satırları ve boşluk

```java
public class StringLines {
    public static void main(String[] args) {
        String multiline = "a\n\n b \n";
        multiline.lines()
            .map(String::strip)
            .filter(s -> !s.isBlank())
            .forEach(System.out::println);
    }
}
```

### 4.6 `Optional.isEmpty`

```java
import java.util.Optional;

public class OptEmpty {
    public static void main(String[] args) {
        Optional<String> o = Optional.empty();
        if (o.isEmpty()) {
            System.out.println("yok");
        }
    }
}
```

### 4.7 `HttpRequest` ile özel başlık ve JSON POST

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.nio.charset.StandardCharsets;
import java.time.Duration;

public class HttpPostJson {
    public static void main(String[] args) throws Exception {
        HttpClient c = HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(3)).build();
        String body = "{\"name\":\"ada\"}";
        HttpRequest req = HttpRequest.newBuilder()
            .uri(URI.create("https://httpbin.org/post"))
            .timeout(Duration.ofSeconds(10))
            .header("Content-Type", "application/json")
            .POST(HttpRequest.BodyPublishers.ofString(body, StandardCharsets.UTF_8))
            .build();
        HttpResponse<String> res = c.send(req, HttpResponse.BodyHandlers.ofString());
        System.out.println(res.statusCode());
    }
}
```

## 5. Gerçek hayatta / backend

- **HttpClient**: mikroservisler arası REST çağrısı, webhook teslimi, health check. Resilience4j / retry ile sarılır.  
- **readString/writeString**: küçük konfigürasyon dosyaları, feature flag JSON’u, migration script çıktısı.  
- **LTS**: Spring Boot 2.7+ / 3.x hatlarında Java 11 veya 17 minimum gereksinim olarak sık görülür.

## 6. Mini proje / senaryo

**Proje**: `HttpClient` ile üç harici endpoint’e **paralel** `GET` atıp süreleri ve status kodlarını raporlayan küçük CLI. `CompletableFuture.allOf` kullanın.

**Senaryo**: Log dosyasını `Files.lines` veya `readString` + `lines()` ile okuyup `isBlank` olmayan satırlarda hata sayısı üretin.

## 7. Mülakat

**S: `HttpURLConnection` yerine `HttpClient`?**  
C: Timeout, HTTP/2, async API, daha tutarlı builder tasarımı.

**S: `var` derleme zamanında mı çalışır?**  
C: Evet; tip çıkarımı compiler’a aittir, bytecode’da gerçek tip vardır.

**S: Java 11 modüler mi zorunlu?**  
C: Classpath ile çalışmaya devam edilir; modül (`module-info.java`) isteğe bağlıdır (JPMS Java 9+).

**S: `strip` vs `trim`?**  
C: `trim` yalnızca Unicode boşluk kodlarından bazılarını keser; `strip` Unicode whitespace’e daha uyumludur.

**S: LTS seçiminde Java 11 vs 17?**  
C: Yeşil alan 17; mevcut bağımlılık matrisi (Spring, vendor JDK) karar verir.
