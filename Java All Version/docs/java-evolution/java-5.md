# Java 5 (JDK 5 — “Tiger”)

## 1. Çıkış yılı

**Eylül 2004**.

## 2. Bu sürümde öne çıkanlar

- **Generics** — tip güvenli koleksiyonlar, derleme zamanı kontrolü.
- **Enumeration types (`enum`)** — tip güvenli sabitler.
- **Annotations** — `@Override`, `@Deprecated`, meta-annotation’lar; framework’lerin temeli.
- **Varargs** — `void log(String fmt, Object... args)`.
- **Autoboxing / unboxing** — `int` ↔ `Integer`.
- **For-each** döngüsü — `for (String s : list)`.
- **`java.util.concurrent`** — `ExecutorService`, `CountDownLatch`, `ConcurrentHashMap` vb.
- **Static import**.

## 3. Önceki sürüme göre farklar (1.4 → 5)

| Konu | 1.4 | 5 |
|------|-----|---|
| Koleksiyonlar | Ham tip + cast | Generics |
| Sabit kümeleri | `public static final int` | `enum` |
| Framework metadata | XML / konvansiyon | Annotations |
| Eşzamanlılık | `synchronized` ağırlıklı | `java.util.concurrent` |

## 4. Kod ile açıklama

### 4.1 Generics + for-each

```java
import java.util.ArrayList;
import java.util.List;

public class GenericOrders {
    public static void main(String[] args) {
        List<String> ids = new ArrayList<String>();
        ids.add("O-1");
        ids.add("O-2");
        for (String id : ids) {
            System.out.println(id.toUpperCase());
        }
    }
}
```

### 4.2 `enum` ile durum makinesi

```java
public enum OrderState {
    NEW, PAID, SHIPPED;

    public boolean canCancel() {
        return this == NEW || this == PAID;
    }
}

public class Order {
    private OrderState state = OrderState.NEW;

    public void cancel() {
        if (!state.canCancel()) {
            throw new IllegalStateException("İptal edilemez: " + state);
        }
        state = OrderState.NEW; // örnek: basit geri alma
    }
}
```

### 4.3 `ExecutorService` ile görev gönderme (Java 5 — lambda yok)

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public class PoolPing {
    public static void main(String[] args) throws InterruptedException {
        ExecutorService pool = Executors.newFixedThreadPool(4);
        for (int i = 0; i < 8; i++) {
            final int task = i;
            pool.submit(new Runnable() {
                public void run() {
                    System.out.println("task " + task + " " + Thread.currentThread().getName());
                }
            });
        }
        pool.shutdown();
        pool.awaitTermination(5, TimeUnit.SECONDS);
    }
}
```

Java 8+ ile aynı mantık lambda ile kısaltılabilir; üretimde ise genelde `Executor` yapılandırması ve kapanış politikası önemlidir.

## 5. Gerçek hayatta / backend

Spring, Hibernate, JAX-RS ve test framework’leri **annotation** ve **generics** üzerine kuruludur. `ExecutorService` ile servlet dışında arka plan işleri, rapor üretimi, webhook teslimi gibi görevler yönetilir.

## 6. Mini proje / senaryo

**Senaryo**: `ConcurrentHashMap<String, Integer>` ile “endpoint → saniyede istek sayacı” tutan basit sayaç; periyodik olarak konsola yazdıran bir thread. (İleride `LongAdder` ve metrik kütüphaneleri ile geliştirilebilir.)

## 7. Mülakat

**S: Type erasure nedir?**  
C: Generics bilgisi çalışma zamanında JVM tarafından çoğunlukla silinir; bytecode’da ham tipler kalır. Bu yüzden `new T()` veya primitive için `List<int>` yazılamaz.

**S: `enum` neden güvenlidir?**  
C: Sabitler tek örnek (singleton benzeri), `switch` ile exhaustiveness (Java 21+ ile gelişir) ve serileştirme davranışı kontrol edilebilir.

**S: `ConcurrentHashMap` segment locking (eski) hakkında?**  
C: Eski sürümlerde segment; modern sürümlerde farklı iç yapı — fikir: tam tablo kilidi yerine daha ince granülerlik.
