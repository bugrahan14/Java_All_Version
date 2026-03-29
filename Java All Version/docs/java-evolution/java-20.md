# Java 20 (JDK 20)

## 1. Çıkış yılı

**Mart 2023**.

## 2. Bu sürümde öne çıkanlar

- **Virtual threads (second preview)**.
- **Structured concurrency (second preview)**.
- **Scoped values (incubator)** — thread-local alternatif fikri.
- **Record patterns (second preview)**; **Pattern matching for `switch` (fourth preview)**.
- **Foreign Function & Memory API (second preview)**.
- **Vector API (fifth incubator)**.

## 3. Önceki sürüme göre farklar (19 → 20)

Önizlemeler olgunlaştı; **Java 21** ile birçok özellik kesinleşti.

## 4. Kod ile açıklama

### 4.1 Scoped values (API inkübatör / preview — ortam değişkeni)

```java
// Örnek kavramsal — tam API sürüme göre değişti; Java 21+ ile ScopedValue kesinleşti.
public class ScopedSketch {
    public static void main(String[] args) {
        System.out.println("ScopedValue: request-id gibi bağlamı sanal iş parçacıklarına güvenle taşımak için");
    }
}
```

### 4.2 Virtual thread + JDBC uyarısı

```java
import java.util.concurrent.Executors;

public class JdbcVirtualNote {
    public static void main(String[] args) {
        try (var ex = Executors.newVirtualThreadPerTaskExecutor()) {
            ex.submit(() -> {
                // Driver bloklayıcı olabilir — çoğu senaryoda sorun değil; pin durumlarını izleyin
                System.out.println("query...");
            });
        }
    }
}
```

### 4.3 `ThreadLocal` maliyeti hatırlatması

```java
public class ThreadLocalCost {
    private static final ThreadLocal<String> CTX = ThreadLocal.withInitial(() -> "default");

    public static void main(String[] args) {
        CTX.set("req-1");
        try {
            System.out.println(CTX.get());
        } finally {
            CTX.remove();
        }
    }
}
```

## 5. Gerçek hayatta / backend

Java 20, **21 öncesi pilot** sürümü. Scoped values, yüksek eşzamanlılıkta thread-local temizliği ve bağlam taşıma sorunlarına çözüm arar.

## 6. Mini proje / senaryo

**Senaryo**: Basit servlet benzeri pipeline’da her istek için `ThreadLocal` ile correlation id taşıyın; sonra aynı id’yi Java 21 `ScopedValue` ile yeniden modelleyin (örnek blog notu yazın).

## 7. Mülakat

**S: ThreadLocal neden virtual thread ile tartışmalı?**  
C: Çok fazla thread-local veya yanlış temizlik bellek/performans sorunları; ScopedValue daha kontrollü model sunar.

**S: Preview API stabil mi?**  
C: Hayır; major sürümler arasında değişebilir.

**S: Java 20 ile 21 farkı üretim için?**  
C: 21 LTS; 20 kısa ömür.
