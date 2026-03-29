# Java 19 (JDK 19)

## 1. Çıkış yılı

**Eylül 2022**.

## 2. Bu sürümde öne çıkanlar

- **Virtual threads (preview)** — ilk geniş önizleme.
- **Structured concurrency (preview)** — `StructuredTaskScope`.
- **Foreign Function & Memory API (preview)** — Panama.
- **Vector API (fourth incubator)**.
- **Pattern matching for `switch` (third preview)**.
- **`Linux/RISC-V` port** (platform).

## 3. Önceki sürüme göre farklar (18 → 19)

Loom özellikleri önizleme olarak denenebilir hale geldi; üretim için Java 21 LTS beklenir.

## 4. Kod ile açıklama

### 4.1 Virtual thread (preview anı — Java 21’de kesin)

```java
import java.util.concurrent.Executors;

public class VThreadPreview {
    public static void main(String[] args) throws Exception {
        try (var ex = Executors.newVirtualThreadPerTaskExecutor()) {
            ex.submit(() -> System.out.println(Thread.currentThread()));
        }
    }
}
```

Java 19’da derleme/çalıştırma için `--enable-preview` gerekiyordu.

### 4.2 Platform thread vs virtual thread gözlemi (Java 19 preview API)

```java
public class ThreadDump {
    public static void main(String[] args) throws InterruptedException {
        Thread t = Thread.startVirtualThread(() -> {
            try { Thread.sleep(1000); } catch (InterruptedException ignored) {}
        });
        System.out.println(t.isVirtual());
        t.join();
    }
}
```

`Thread.ofVirtual()` fabrikası **Java 21+** ile genişletildi; Java 19 önizlemesinde `startVirtualThread` tipik giriş noktasıdır.

### 4.3 `Future` ile klasik karşılaştırma

```java
import java.util.concurrent.*;

public class ClassicPool {
    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(4);
        Future<Integer> f = pool.submit(() -> 40 + 2);
        System.out.println(f.get(1, TimeUnit.SECONDS));
        pool.shutdown();
    }
}
```

## 5. Gerçek hayatta / backend

Java 19, **Loom denemeleri** için sandbox sürümüydü. Gerçek üretim geçişi çoğunlukla **Java 21** ile yapıldı.

## 6. Mini proje / senaryo

**Senaryo**: Aynı I/O iş yükünü önce platform thread pool ile, sonra virtual thread ile ölçün (thread sayısı, latency, heap). Sonuçları tabloya dökün.

## 7. Mülakat

**S: Virtual thread neden platform thread’den ucuz?**  
C: Stack boyutu ve bloklamada taşıyıcı thread’in verimli yeniden kullanımı (yüksek düzey açıklama).

**S: Java 19 üretimde?**  
C: Kısa ömür; çoğu ekip atlar veya özel ihtiyaç için vendor destekli build kullanır.

**S: Structured concurrency neyi çözer?**  
C: Paralel alt görevlerin yaşam döngüsünü üst göreve bağlamak ve hataları birleştirmek.
