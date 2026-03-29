# Java 7 (JDK 7 — “Dolphin”)

## 1. Çıkış yılı

**Temmuz 2011**.

## 2. Bu sürümde öne çıkanlar

- **`try-with-resources`** — `AutoCloseable` ile otomatik kapanan kaynaklar.
- **Çoklu catch** — `catch (IOException | SQLException e)`.
- **String switch** — `switch` ifadesinde `String` (derleme zamanı string hash tabanlı).
- **Binary literals, underscore in numeric literals** — `0b1010`, `1_000_000`.
- **`java.nio.file` (NIO.2)** — `Path`, `Files`, `WatchService`.
- **`ForkJoinPool`** — paralel görev ayrıştırma.
- **`Objects` yardımcıları** — `requireNonNull` vb.

## 3. Önceki sürüme göre farklar (6 → 7)

| Konu | 6 | 7 |
|------|---|---|
| Kaynak kapatma | Çoğunlukla manuel `finally` | try-with-resources |
| Dosya API | `File` ağırlıklı | `Path` + `Files` |
| Switch | Sayı/enum | + `String` |
| Paralellik | `Executor` yaygın | Fork/Join çerçevesi |

## 4. Kod ile açıklama

### 4.1 try-with-resources

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;

public class ReadLines {
    public static void main(String[] args) throws IOException {
        Path p = Path.of("README.md");
        try (BufferedReader br = Files.newBufferedReader(p, StandardCharsets.UTF_8)) {
            String line;
            while ((line = br.readLine()) != null) {
                System.out.println(line);
            }
        }
    }
}
```

**Not**: `Path.of` Java 11+; Java 7’de `Paths.get("README.md")` kullanın.

```java
import java.nio.file.Paths;
// try (BufferedReader br = Files.newBufferedReader(Paths.get("README.md"), StandardCharsets.UTF_8)) { ... }
```

### 4.2 `Files.walk` ile dizin tarama (Java 8+ stream ile daha kısa; 7’de iterator)

```java
import java.io.IOException;
import java.nio.file.DirectoryStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;

public class ListDir {
    public static void main(String[] args) throws IOException {
        Path dir = Paths.get(".");
        try (DirectoryStream<Path> stream = Files.newDirectoryStream(dir, "*.md")) {
            for (Path entry : stream) {
                System.out.println(entry.getFileName());
            }
        }
    }
}
```

### 4.3 Çoklu catch

```java
public class MultiCatch {
    public static void load() {
        try {
            risky();
        } catch (IllegalArgumentException | IllegalStateException e) {
            throw new RuntimeException("yüklenemedi", e);
        }
    }

    static void risky() {
        throw new IllegalStateException("demo");
    }
}
```

## 5. Gerçek hayatta / backend

try-with-resources, **JDBC `Connection`/`PreparedStatement`**, dosya ingest, geçici dosya işlemleri için üretim standardıdır. NIO.2 ile log rotasyonu izleme, konfigürasyon dosyası izleme (`WatchService`) yapılabilir. Fork/Join, CPU-yoğun paralel hesaplarda (dikkatli kullanım) anlamlıdır; I/O için thread pool daha sık seçilir.

## 6. Mini proje / senaryo

**Senaryo**: CSV dosyasını satır satır okuyup bellekte `Map<String, Long>` ile “ürün kodu → satış adedi” toplayan küçük batch. `BufferedReader` + try-with-resources kullanın; hatalı satırları loglayıp devam edin.

## 7. Mülakat

**S: try-with-resources hangi arayüzü kullanır?**  
C: `AutoCloseable` (checked exception için `close()` throws Exception).

**S: String switch nasıl çalışır?**  
C: Derleyici `hashCode`/`equals` tabanlı `switch` desugaring üretir; `null` case dikkat.

**S: NIO.2 `File` yerine `Path` neden?**  
C: Daha tutarlı API, sembolik link, dosya sistemi sağlayıcı soyutlaması.
