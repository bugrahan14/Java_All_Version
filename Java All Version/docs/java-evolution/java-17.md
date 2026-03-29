# Java 17 (JDK 17)

## 1. Çıkış yılı

**Eylül 2021**. **LTS** sürümü. Birçok kurumun Java 11’den bir sonraki durak noktası.

## 2. Bu sürümde öne çıkanlar

- **`sealed` sınıflar ve arayüzler** — kalıtım hiyerarşisini kapalı küme olarak tanımlama (`permits`).
- **`record` kesinleşmiş** durumda (Java 16’da language feature olarak tamamlandı; 17 LTS ile yaygınlaştı).
- **Pattern matching for `switch` (preview)** — Java 17’de üçüncü önizleme; **Java 21’de standart** hale geldi. `instanceof` ile desen eşlemesi Java 16’da kesinleşti.
- **Strong encapsulation of JDK internals** — `--illegal-access` varsayılanı kapatılma yolu (kütüphane uyumu önemli).
- **Foreign Function & Memory API (inkübatör)** öncüleri / Panama projesi evrimi (sürüme göre incubator modüller).
- **macOS AArch64** portu üretim kalitesinde.
- **Floating-point** tutarlılığı için `Math`/`StrictMath` iyileştirmeleri (platform).

*Not*: Switch üzerinde pattern matching’in **tam** ifadesi ve null handling Java 21 ile önemli ölçüde olgunlaştı; 17’de sealed + record ile domain modelleme odağı güçlüdür.

## 3. Önceki sürüme göre farklar (16 → 17)

| Konu | 16 | 17 |
|------|----|----|
| Sealed types | Önizleme aşamasından çıkış | Kalıcı dil özelliği |
| Encapsulation | Uyarılar | Daha sıkı varsayılanlar |
| LTS | Hayır | Evet |

## 4. Kod ile açıklama

### 4.1 `sealed` + `permits` ile kapalı hiyerarşi

```java
public sealed interface Payment permits CardPayment, WirePayment {
    String reference();
}

public final class CardPayment implements Payment {
    private final String ref;
    public CardPayment(String ref) { this.ref = ref; }
    public String reference() { return ref; }
}

public final class WirePayment implements Payment {
    private final String ref;
    public WirePayment(String ref) { this.ref = ref; }
    public String reference() { return ref; }
}
```

### 4.2 `record` ile DTO

```java
public record OrderLine(String sku, int qty, long unitPriceMinor) {
    public long lineTotalMinor() {
        return unitPriceMinor * qty;
    }
}
```

### 4.3 `instanceof` pattern matching (Java 16+)

```java
public class PmInstanceof {
    public static int len(Object o) {
        if (o instanceof String s) {
            return s.length();
        }
        return -1;
    }
}
```

### 4.4 Sealed hiyerarşide `instanceof` (Java 17 — ek bayrak gerekmez)

`switch` üzerinde tür deseni Java 17’de **preview** idi; aynı mantık `instanceof` ile LTS uyumludur:

```java
public class PaymentFee {
    public static int feeCents(Payment p) {
        if (p instanceof CardPayment) {
            return 30;
        }
        if (p instanceof WirePayment) {
            return 10;
        }
        throw new IllegalStateException("tüm alt türler kapsanmalı");
    }
}
```

**Java 21+** ile aynı kod `switch` desenine taşınabilir ve derleyici **exhaustiveness** kontrolünü güçlendirir:

```java
return switch (p) {
    case CardPayment c -> 30;
    case WirePayment w -> 10;
};
```

### 4.5 Pseudo-random API (`SplittableRandom` ile birlikte `RandomGenerator` ailesi)

```java
import java.util.random.RandomGenerator;
import java.util.random.RandomGeneratorFactory;

public class RngDemo {
    public static void main(String[] args) {
        RandomGenerator rng = RandomGeneratorFactory.ofName("L64X256MixRandom").create();
        System.out.println(rng.nextInt(1, 7));
    }
}
```

### 4.6 Text block (Java 15+ kesin) — JSON gövdesi

```java
public class JsonBlock {
    public static String payload() {
        return """
            {
              "event": "order.created",
              "id": "123"
            }
            """;
    }
}
```

### 4.7 Sealed + `record` ile ifade değerlendirme (Java 17 — `instanceof`)

```java
public class ExprEval {
    sealed interface Expr permits Const, Add {}
    record Const(int v) implements Expr {}
    record Add(Expr left, Expr right) implements Expr {}

    public static int eval(Expr e) {
        if (e instanceof Const c) {
            return c.v();
        }
        if (e instanceof Add a) {
            return eval(a.left()) + eval(a.right());
        }
        throw new IllegalStateException();
    }

    public static void main(String[] args) {
        Expr e = new Add(new Const(2), new Add(new Const(3), new Const(4)));
        System.out.println(eval(e));
    }
}
```

İç içe **record desenleri** (`case Add(Const(int x), ...)`) için **Java 21+** bakınız.

## 5. Gerçek hayatta / backend

- **Sealed + record**: ödeme yöntemleri, bildirim kanalları, izin modeli gibi **sınırlı varyantlı** domainlerde `switch` ile güvenli işleme.  
- **Encapsulation**: eski kütüphaneler `sun.misc.Unsafe` veya internal API kullanıyorsa yükseltme projesi gerektirir.  
- **LTS**: Spring Boot 3.x **Java 17 minimum** ile hizalanır.

## 6. Mini proje / senaryo

**Proje**: `sealed interface Event` altında `OrderCreated`, `PaymentCaptured` `record` olayları tanımlayın. Tek bir `handle(Event e)` metodunda önce `instanceof` zinciri ile işleyin; **Java 21+** ile aynı mantığı `switch` desenine taşıyıp exhaustiveness kontrolünü karşılaştırın.

## 7. Mülakat

**S: Sealed class amacı?**  
C: Kalıtımı kontrol listesiyle sınırlamak; pattern matching ve switch exhaustiveness ile güvenli evrim.

**S: `record` immutable mu?**  
C: State final’dır; “shallow” immutability: alan referansı mutable nesneyse içerik değişebilir.

**S: Java 17’de strong encapsulation neyi kırar?**  
C: JDK iç paketlerine reflection; çözüm: public API, migration veya JVM argümanları (geçici, önerilmez).

**S: `switch` expression vs statement?**  
C: Expression değer üretir ve `->` ile yield/`:` ile yield kullanım kuralları vardır.

**S: Neden 11 → 17 sıçraması popüler?**  
C: İki LTS atlama stratejisi; ara sürümler kısa ömürlü.
