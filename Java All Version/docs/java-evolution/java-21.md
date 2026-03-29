# Java 21 (JDK 21)

## 1. Çıkış yılı

**Eylül 2023**. **LTS** sürümü. Virtual threads ve structured concurrency gibi yüksek eşzamanlılık özellikleri bu LTS’in omurgasıdır.

## 2. Bu sürümde öne çıkanlar

- **Virtual threads (Project Loom)** — `Thread.ofVirtual()`, `Executors.newVirtualThreadPerTaskExecutor()`.
- **Structured Concurrency** — `StructuredTaskScope` (API kesinleşmesi sürüm notlarına göre).
- **Record patterns** — `record` ayrıştırma ile pattern matching.
- **Pattern matching for `switch`** — `switch` içinde tür ve kayıt desenleri, null handling iyileştirmeleri.
- **Sequenced collections** — `SequencedCollection`, `SequencedSet`, `SequencedMap` (ilk/son eleman sıralı erişim).
- **String templates (preview)** — JDK 21’de **preview**; `--enable-preview` gerekir, sonraki sürümlerde durum değişebilir.
- **Generational ZGC** (varsayılan ZGC modu evrimi — sürüm notları).
- **Konsol kodlama** ve **main` metodu basitleştirmeleri** (küçük dil ergonomisi — JEP’lere bakın).

## 3. Önceki sürüme göre farklar (20 → 21)

| Konu | 20 | 21 |
|------|----|----|
| Virtual threads | 2. preview | **Kesinleşmiş** platform özelliği |
| LTS | Hayır | Evet |
| Switch pattern | Önizleme evrimi | Üretimde daha olgun kullanım |

## 4. Kod ile açıklama

### 4.1 Virtual thread executor ile yüksek sayıda görev

```java
import java.time.Duration;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.stream.IntStream;

public class VirtualPing {
    public static void main(String[] args) throws InterruptedException {
        try (ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor()) {
            IntStream.range(0, 50_000).forEach(i ->
                pool.submit(() -> {
                    Thread.sleep(Duration.ofMillis(1));
                    if (i % 10_000 == 0) {
                        System.out.println("done " + i);
                    }
                    return null;
                })
            );
        }
    }
}
```

**Backend notu**: bloklayan I/O (JDBC, eski HTTP) sanal iş parçacığı ile ölçeklenebilir; CPU-yoğun iş için platform thread / pool sınırlaması gerekir.

### 4.2 `Thread.startVirtualThread`

```java
public class VThreadStart {
    public static void main(String[] args) throws InterruptedException {
        Thread v = Thread.startVirtualThread(() -> System.out.println(Thread.currentThread()));
        v.join();
    }
}
```

### 4.3 Structured concurrency — iki paralel çağrıyı bir kapsamda birleştirme

```java
import java.util.concurrent.ExecutionException;
import java.util.concurrent.StructuredTaskScope;

public class StructuredFetch {
    record Profile(String name) {}
    record Order(String id) {}

    public static String dashboard(long userId) throws ExecutionException, InterruptedException {
        try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
            var profile = scope.fork(() -> fetchProfile(userId));
            var order = scope.fork(() -> fetchLatestOrder(userId));
            scope.join();
            scope.throwIfFailed();
            return "User=" + profile.get().name() + " Order=" + order.get().id();
        }
    }

    static Profile fetchProfile(long id) { return new Profile("u" + id); }
    static Order fetchLatestOrder(long id) { return new Order("O-9"); }
}
```

### 4.4 Record pattern

```java
public class RecordPattern {
    record Point(int x, int y) {}

    public static int sum(Object o) {
        if (o instanceof Point(int x, int y)) {
            return x + y;
        }
        return 0;
    }
}
```

### 4.5 Sequenced collections

```java
import java.util.ArrayList;
import java.util.SequencedCollection;

public class SequencedDemo {
    public static void main(String[] args) {
        SequencedCollection<String> dq = new ArrayList<>();
        dq.addFirst("mid");
        dq.addFirst("head");
        dq.addLast("tail");
        System.out.println(dq.getFirst() + " .. " + dq.getLast());
    }
}
```

### 4.6 Switch + null (Java 21)

```java
public class SwitchNull {
    static String classify(String s) {
        return switch (s) {
            case null -> "nil";
            case "" -> "empty";
            default -> "text";
        };
    }
}
```

### 4.7 String templates (preview — JDK 21)

```java
public class TemplatesPreview {
    public static void main(String[] args) {
        // Derleme: javac --enable-preview --release 21 TemplatesPreview.java
        // java --enable-preview TemplatesPreview
        int x = 21;
        // String s = STR."Java \{x}";  // preview API — ortamınızda etkinleştirin
        System.out.println("Preview STR kullanımı için --enable-preview gerekir");
    }
}
```

*(Gerçek `STR."\{x}"` kullanımı proje derleyici ayarına bağlıdır; burada yorum satırı ile işaretlendi.)*

### 4.8 `ScopedValue` ile istek bağlamı (Java 21)

```java
import java.util.concurrent.ScopedValue;
import java.util.concurrent.StructuredTaskScope;

public class RequestScope {
    private static final ScopedValue<String> REQUEST_ID = ScopedValue.newInstance();

    public static String handle(String rid) throws Exception {
        return ScopedValue.where(REQUEST_ID, rid).call(() -> {
            try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
                var a = scope.fork(RequestScope::readId);
                scope.join();
                scope.throwIfFailed();
                return "ctx=" + a.get();
            }
        });
    }

    private static String readId() {
        return REQUEST_ID.get();
    }

    public static void main(String[] args) throws Exception {
        System.out.println(handle("req-42"));
    }
}
```

`ThreadLocal` yerine alt görevlere güvenli biçimde değer aktarımı için **ScopedValue** tercih edilir (sanal iş parçacıkları ile birlikte düşünülür).

## 5. Gerçek hayatta / backend

- **Sanal iş parçacığı**: servlet konteyneri veya Spring ile bloklayan JDBC kullanan tipik istek işleyicilerinde **daha az thread tüketimi** hedeflenir (pool boyutu ile oynamadan daha çok eşzamanlı istek).  
- **Structured concurrency**: mikroservis çağrılarını tek iş biriminde toplayıp **iptal yayılımı** ve hata yönetimini basitleştirir.  
- **Record pattern + sealed**: event sourcing veya domain event işlemede güvenli dallanma.

## 6. Mini proje / senaryo

**Proje**: `HttpClient` ile 200 URL’ye sırayla değil, sanal iş parçacığı başına bir istek atıp süre ölçen basit yük aracı. Sonuçları `longAdder` ile sayın.

**Senaryo**: “Sipariş oluşturma” akışında `StructuredTaskScope` ile paralel olarak stok kontrolü + fraud skoru çağrısı; biri başarısızsa diğerini iptal edin (`ShutdownOnFailure`).

## 7. Mülakat

**S: Virtual thread = daha hızlı CPU mu?**  
C: Hayır; amaç çoğunlukla **ölçeklenebilirlik** ve bloklayan I/O’da thread maliyetini düşürmek.

**S: Pinning nedir?**  
C: Senkronize blok veya bazı native çağrılar sanal iş parçacığını taşıyıcı platform thread’e “kilit”leyebilir; bu durumda verim düşer.

**S: Structured concurrency faydası?**  
C: Alt görevlerin yaşam süresini üst kapsama bağlama, iptal ve hata birleştirme.

**S: `Executor.newVirtualThreadPerTaskExecutor()` try-with-resources neden?**  
C: `ExecutorService` `AutoCloseable`; `close` bekleyen görevleri yönetir (API sözleşmesine göre `shutdown` benzeri).

**S: String templates üretimde?**  
C: Preview ise riskli; LTS üretiminde preview özellikler genelde kapalı tutulur veya sonraki kesin sürüme beklenir.
