# Java 16 (JDK 16)

## 1. Çıkış yılı

**Mart 2021**.

## 2. Bu sürümde öne çıkanlar

- **`record` (standard)** — dil özelliği olarak kesinleşti.
- **Pattern matching for `instanceof` (standard)**.
- **Foreign-Linking API (incubator)** — native çağrı köprüsü (Panama).
- **Vector API (incubator)** — SIMD benzeri vektörleştirme (kuluçka).
- **Unix-domain socket channels** — `java.nio.channels` ile Unix domain soketleri.
- **`Stream.toList()`** — kısa collectors alternatifi.
- **Strong encapsulation** varsayılanları sıkılaştı (JDK içlerine erişim).

## 3. Önceki sürüme göre farklar (15 → 16)

Record ve instanceof pattern **kesin**; yeni I/O yetenekleri ve performans API’leri inkübatörde.

## 4. Kod ile açıklama

### 4.1 `record`

```java
public record Customer(String id, String email) {}
```

### 4.2 `instanceof` pattern

```java
public class Dispatch {
    public static String asText(Object o) {
        if (o instanceof Integer i) return "int:" + i;
        if (o instanceof String s) return "str:" + s;
        return "other";
    }
}
```

### 4.3 `stream().toList()`

```java
import java.util.List;
import java.util.stream.Stream;

public class ToList16 {
    public static void main(String[] args) {
        List<String> xs = Stream.of("a", "b").toList();
        System.out.println(xs);
    }
}
```

### 4.4 Unix-domain socket (Linux/macOS)

```java
import java.net.StandardProtocolFamily;
import java.net.UnixDomainSocketAddress;
import java.nio.channels.SocketChannel;
import java.nio.file.Path;

public class UnixSocketSketch {
    public static void main(String[] args) throws Exception {
        Path p = Path.of("/var/run/demo.sock");
        try (SocketChannel ch = SocketChannel.open(StandardProtocolFamily.UNIX)) {
            ch.connect(UnixDomainSocketAddress.of(p));
        }
    }
}
```

## 5. Gerçek hayatta / backend

Unix-domain soketleri, **sidecar** veya **local reverse proxy** ile konuşan konteynerlerde düşük gecikme için kullanılır. `toList()` mikro okunurluk kazandırır; immutable liste döner (değiştirilemez).

## 6. Mini proje / senaryo

**Senaryo**: `Stream` ile JDBC’den okunan satırları `toList()` ile `List<Row>` yapın; servis katmanına immutable liste verin.

## 7. Mülakat

**S: `Collectors.toUnmodifiableList()` vs `Stream.toList()`?**  
C: `toList()` daha kısa; JDK 16+’da yaygın.

**S: Record ile Lombok `@Value`?**  
C: Record dil desteği; Lombok bağımlılığı ve farklı semantikler olabilir.

**S: Unix-domain vs TCP localhost?**  
C: Dosya sistemi adresi; firewall bypass ve düşük overhead (platforma bağlı).
