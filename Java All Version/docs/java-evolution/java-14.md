# Java 14 (JDK 14)

## 1. Çıkış yılı

**Mart 2020**.

## 2. Bu sürümde öne çıkanlar

- **`record` (preview)** — veri taşıyıcı sınıflar için kompakt tanım.
- **Pattern matching for `instanceof` (preview)** — `if (o instanceof String s)`.
- **Switch expressions (standard)** — artık dilin kalıcı parçası.
- **Helpful `NullPointerException`** — hangi değişkenin null olduğuna dair mesaj (çoğu durumda).
- **Foreign-Memory Access API (incubator)** — Panama projesi.
- **ZGC** macOS ve Windows’ta kullanılabilirlik genişlemesi (sürüm notları).

## 3. Önceki sürüme göre farklar (13 → 14)

Switch expression **kesinleşti**; `record` ve `instanceof` pattern önizleme olarak olgunlaştı (sonraki sürümlerde kesin).

## 4. Kod ile açıklama

### 4.1 Switch expression (kesin)

```java
public class HttpClass {
    public static String bucket(int code) {
        return switch (code / 100) {
            case 2 -> "success";
            case 4 -> "client_error";
            case 5 -> "server_error";
            default -> "other";
        };
    }
}
```

### 4.2 `instanceof` pattern (Java 16 kesin; 14’te preview)

```java
public class Instanceof14 {
    public static int len(Object o) {
        if (o instanceof String s) {
            return s.length();
        }
        return -1;
    }
}
```

### 4.3 `record` (Java 16 kesin; 14’te preview)

```java
public record UserId(long value) {
    public UserId {
        if (value <= 0) throw new IllegalArgumentException();
    }
}
```

## 5. Gerçek hayatta / backend

Switch expression, **HTTP status**, **enum dışı** kodlar ve **parse** sonuçları için okunabilirlik sağlar. NPE mesajları, loglarda **hızlı kök neden** bulmayı kolaylaştırır.

## 6. Mini proje / senaryo

**Senaryo**: REST controller benzeri bir sınıfta `switch` expression ile HTTP metodu (`GET`/`POST`/…) → handler eşlemesi yapın; yeni metot eklenince `default` davranışını bilinçli seçin.

## 7. Mülakat

**S: Switch expression’da `break` gerekir mi?**  
C: Ok ok `->` kullanımında hayır; geleneksel `case` bloklarında `yield` kullanılır.

**S: Record constructor “compact” nasıl çalışır?**  
C: `record R(int x) { ... }` gövdesi doğrulama için; alan ataması otomatik.

**S: Helpful NPE her zaman tam isim verir mi?**  
C: Tüm senaryolarda garanti değil; fakat çoğu basit zincirde faydalıdır.
