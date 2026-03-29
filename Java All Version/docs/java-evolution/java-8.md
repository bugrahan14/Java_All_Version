# Java 8 (JDK 8 — “Spider”)

## 1. Çıkış yılı

**Mart 2014**. Sonradan **LTS** olarak konumlandı; birçok kurum yıllarca Java 8’de kaldı.

## 2. Bu sürümde öne çıkanlar

- **Lambda ifadeleri** ve **method references** — fonksiyonel stil, `java.util.function` paketi.
- **Stream API** — koleksiyonlar üzerinde bildirimsel pipeline (`filter`, `map`, `reduce`, `collect`).
- **`java.time`** (JSR-310) — `Instant`, `ZonedDateTime`, `Duration`; `Date`/`Calendar` yerine modern tarih/saat.
- **`Optional<T>`** — null güvenli API tasarımı (dikkatli kullanım şart).
- **Default ve static metotlar arayüzde** — kütüphane evrimi için geriye uyum.
- **`CompletableFuture`** geliştirmeleri — asenkron zincirleme.
- **Paralel stream** — `parallelStream()` (yanlış kullanım maliyetli olabilir).
- **PermGen kaldırıldı**, **Metaspace** (JVM).

## 3. Önceki sürüme göre farklar (7 → 8)

| Konu | 7 | 8 |
|------|---|---|
| Koleksiyon işleme | Döngü + manuel akümülasyon | Stream + Collector |
| Tarih/saat | `java.util.Date` ağırlıklı | `java.time` |
| Davranış parametreleştirme | Anonim sınıf | Lambda |
| API evrimi | Arayüze metot eklemek kırıcıydı | `default` metot |

## 4. Kod ile açıklama

### 4.1 Lambda ve method reference

```java
import java.util.Arrays;
import java.util.List;
import java.util.function.Predicate;

public class Lambdas {
    public static void main(String[] args) {
        List<String> names = Arrays.asList("ada", "bob", "cara");
        names.stream()
            .filter(s -> s.length() > 3)
            .map(String::toUpperCase)
            .forEach(System.out::println);
        Predicate<String> notBlank = s -> !s.trim().isEmpty();
        System.out.println(notBlank.test("x"));
    }
}
```

Java 11+ için `String::isBlank` kullanılabilir; Java 8’de `trim().isEmpty()` yaygındır.

### 4.2 Stream: gruplama ve özet (backend raporlama)

```java
import java.util.Arrays;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

public class SalesReport {
    static class Row {
        private final String country;
        private final long amount;
        Row(String country, long amount) {
            this.country = country;
            this.amount = amount;
        }
        String country() { return country; }
        long amount() { return amount; }
    }

    public static void main(String[] args) {
        List<Row> rows = Arrays.asList(
            new Row("TR", 100),
            new Row("DE", 200),
            new Row("TR", 50)
        );
        Map<String, Long> byCountry = rows.stream()
            .collect(Collectors.groupingBy(Row::country, Collectors.summingLong(Row::amount)));
        System.out.println(byCountry);
    }
}
```

Java 16+ ile aynı veri `record Row(String country, long amount) {}` ile kısaltılabilir.

### 4.3 `java.time` ile anlık ve bölge

```java
import java.time.Instant;
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;

public class TimeApi {
    public static void main(String[] args) {
        Instant now = Instant.now();
        ZonedDateTime istanbul = now.atZone(ZoneId.of("Europe/Istanbul"));
        DateTimeFormatter fmt = DateTimeFormatter.ISO_OFFSET_DATE_TIME;
        System.out.println(fmt.format(istanbul));
    }
}
```

### 4.4 `Optional` ile servis dönüşü

```java
import java.util.Collections;
import java.util.HashMap;
import java.util.Map;
import java.util.Optional;

public class UserService {
    private final Map<Long, String> db;

    public UserService() {
        Map<Long, String> m = new HashMap<>();
        m.put(1L, "alice");
        db = Collections.unmodifiableMap(m);
    }

    public Optional<String> findEmail(long id) {
        return Optional.ofNullable(db.get(id));
    }

    public String emailOrGuest(long id) {
        return findEmail(id).orElse("guest@local");
    }
}
```

**Üretim notu**: `Optional` alan tipi veya JSON DTO alanı olarak genelde kullanılmaz; **dönüş tipi** ve ara hesaplarda kullanılır.

### 4.5 Arayüzde `default` metot

```java
public interface Logger {
    void log(String msg);

    default void logError(String msg) {
        log("ERROR: " + msg);
    }
}
```

### 4.6 `CompletableFuture` ile zincir

```java
import java.util.concurrent.CompletableFuture;

public class AsyncChain {
    public static void main(String[] args) {
        CompletableFuture.supplyAsync(() -> 21)
            .thenApply(x -> x * 2)
            .thenAccept(System.out::println)
            .join();
    }
}
```

### 4.7 Paralel stream uyarısı

```java
import java.util.stream.IntStream;

public class ParallelCaveat {
    public static void main(String[] args) {
        // Kötü örnek: paylaşılan mutable state
        int[] sum = new int[1];
        IntStream.range(0, 10_000).parallel().forEach(i -> sum[0] += i);
        System.out.println("Yanlış olabilir: " + sum[0]);
    }
}
```

Doğru yaklaşım: `reduce` veya `LongAdder`.

```java
long s = IntStream.range(0, 10_000).parallel().asLongStream().sum();
```

### 4.8 `Collectors.joining` ile CSV benzeri çıktı

```java
import java.util.Arrays;
import java.util.stream.Collectors;

public class Joining {
    public static void main(String[] args) {
        String line = Arrays.asList("TR", "DE", "FR").stream()
            .map(String::toUpperCase)
            .collect(Collectors.joining(","));
        System.out.println(line);
    }
}
```

### 4.9 `ZonedDateTime` ile SLA penceresi

```java
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.time.temporal.ChronoUnit;

public class SlaWindow {
    public static void main(String[] args) {
        ZonedDateTime start = ZonedDateTime.now(ZoneId.of("Europe/Istanbul"));
        ZonedDateTime end = start.plusHours(4);
        long minutes = ChronoUnit.MINUTES.between(start, end);
        System.out.println("Pencere dakika: " + minutes);
    }
}
```

## 5. Gerçek hayatta / backend

- **Stream/Collector**: REST cevabı için DTO dönüşümü, filtreleme, rapor satırları üretimi.  
- **`java.time`**: veritabanı `timestamp with time zone`, SLA pencereleri, cron benzeri zamanlama.  
- **Lambda + Optional**: Spring Data projection, validation öncesi dönüşümler.  
- **CompletableFuture**: mikroservis çağrılarını (dikkat: bloklamayan I/O ile birlikte düşünmek gerekir) paralelleştirme — genelde reactive stack veya virtual thread (Java 21) ile yeniden değerlendirilir.

## 6. Mini proje / senaryo

**Proje**: “Sipariş listesini `Stream` ile filtreleyip ülkeye göre ciro üreten konsol raporu” + aynı veriyi `java.time` ile “son 24 saat” penceresinde filtreleyen basit mantık (örnek `Instant` alanları ile).

**Ek senaryo**: JDBC ile çekilen `ResultSet`’i `ArrayList`’e doldurup Stream ile map’leme (küçük veri için; büyük veride veritabanı tarafında agregasyon).

## 7. Mülakat

**S: Stream “lazy” mi?**  
C: Ara işlemler tembeldir; terminal işlem (`collect`, `forEach`) çalıştığında pipeline yürür.

**S: `Optional.get()` neden kötü ün kazandı?**  
C: Boşsa exception; `orElse`, `orElseGet`, `orElseThrow` tercih edilir.

**S: Paralel stream ne zaman mantıklı?**  
C: Büyük, bağımsız, CPU-yoğun işlemler ve uygun fork/join bölünme; küçük listelerde veya I/O’da genelde hayır.

**S: Lambda ile anonim sınıf farkı (teknik)?**  
C: Lambda `this` bağlamı ve serileştirme/anonim sınıf davranışı farklı olabilir; arayüz tek soyut metot SAM şartı.

**S: Metaspace nedir?**  
C: Sınıf metaverisi için native bellek; PermGen yerine geldi (Java 8+).
