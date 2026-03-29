# Java 13 (JDK 13)

## 1. Çıkış yılı

**Eylül 2019**.

## 2. Bu sürümde öne çıkanlar

- **Text blocks (preview)** — çok satırlı string (`""" ... """`).
- **Switch expression (preview)** evrimi.
- **Dynamic CDS archive** — uygulama çalıştırılarak class-data archive üretimi.
- **`Socket`/`ServerSocket`/`DatagramSocket`** yeniden uygulama adımları (NIO implementasyonu ile uyum).
- **`FileSystems.newFileSystem` overload** kolaylıkları.

## 3. Önceki sürüme göre farklar (12 → 13)

Text blocks önizleme olarak geldi (Java 15’te kesinleşti). Performans ve soket altyapısı modernizasyonu.

## 4. Kod ile açıklama

### 4.1 Text block (Java 15+ kesin sözdizimi; 13’te preview)

```java
public class TextBlock {
    public static String sql() {
        return """
            SELECT id, name
            FROM users
            WHERE active = true
            """;
    }
}
```

### 4.2 `String.formatted` (Java 15+)

```java
public class Formatted {
    public static void main(String[] args) {
        String s = "value=%d".formatted(42);
        System.out.println(s);
    }
}
```

### 4.3 `nio.file` ile geçici dizin

```java
import java.nio.file.Files;
import java.nio.file.Path;

public class TempDir {
    public static void main(String[] args) throws Exception {
        Path dir = Files.createTempDirectory("demo");
        System.out.println(dir);
    }
}
```

## 5. Gerçek hayatta / backend

Text blocks, **SQL migration**, **JSON şablonları**, **OpenAPI snippet** gömme için IDE okunurluğunu artırır. Dinamik CDS, konteyner başlatma süresini iyileştirmek için kullanılabilir.

## 6. Mini proje / senaryo

**Senaryo**: Flyway/Liquibase benzeri düşünün — `resources` altına text block ile yazılmış SQL dosyasını okuyup (veya string olarak tutup) H2’de çalıştıran test harness.

## 7. Mülakat

**S: Text block’ta sondaki satır sonu?**  
C: Girintiler ve newline davranışı kuralları vardır; gereksiz boşluk `\` ile kontrol edilebilir (sürüm kurallarına göre).

**S: CDS nedir?**  
C: Sınıf metaverisini paylaşılan arşivde önbelleğe alarak JVM başlatma süresini kısaltma.

**S: Java 13 güvenlik güncellemesi alır mıydı?**  
C: Kısa ömürlü sürümler; pratikte LTS veya vendor destek takvimi önemlidir.
