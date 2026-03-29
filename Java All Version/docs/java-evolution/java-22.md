# Java 22 (JDK 22)

## 1. Çıkış yılı

**Mart 2024**.

## 2. Bu sürümde öne çıkanlar

- **Stream gatherers (preview)** — `Stream` üzerinde özel orta işlemler tanımlama.
- **Structured concurrency (preview)** — API ince ayarı (Java 21’deki ile birlikte düşünün; JEP sürümlerine göre farklar).
- **Region pinning for G1** — JNI ile etkileşimde performans iyileştirmesi.
- **Statements before `super(...)` (preview)** — constructor gövdesinde esneklik.
- **Unnamed variables & patterns** — `_` ile kullanılmayan bağlamalar.
- **Foreign Function & Memory API** ve **Vector API** önizleme/inkübatör evrimi (JEP listesine bakın).

## 3. Önceki sürüme göre farklar (21 → 22)

21 LTS’ten sonra ilk özellik sürümü; yeni önizlemeler ve JVM iyileştirmeleri.

## 4. Kod ile açıklama

### 4.1 Unnamed variable (Java 22+ — JEP 456; `--enable-preview` gerekebilir)

```java
import java.util.List;

public class Unnamed {
    public static void main(String[] args) {
        List<String> items = List.of("a", "b", "c");
        for (String _ : items) {
            System.out.print(".");
        }
        System.out.println();
    }
}
```

*(Kullanılmayan döngü değişkeni `_` ile gürültü azaltılır; toolchain sürümünüze göre derleyici bayraklarını kontrol edin.)*

### 4.2 Stream ile klasik gruplama (gatherers öncesi)

```java
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

public class GroupClassic {
    public static void main(String[] args) {
        record Row(String k, int v) {}
        List<Row> rows = List.of(new Row("a", 1), new Row("a", 2), new Row("b", 3));
        Map<String, Integer> sum = rows.stream()
            .collect(Collectors.groupingBy(Row::k, Collectors.summingInt(Row::v)));
        System.out.println(sum);
    }
}
```

### 4.3 Basit performans gözlemi — `StringBuilder`

```java
public class Concat {
    public static String build(int n) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < n; i++) {
            sb.append(i).append(',');
        }
        return sb.toString();
    }
}
```

## 5. Gerçek hayatta / backend

Stream gatherers, **özel pencereleme**, **batching** ve **backpressure benzeri** akış işlemlerinde kütüphane yazarlarına esneklik verir. Unnamed patterns, **exception handling** ve **switch** içinde gürültüyü azaltır.

## 6. Mini proje / senaryo

**Senaryo**: Büyük bir log stream’ini satır satır okuyup her **1000 satırda** bir özet istatistik üreten bir “gatherer benzeri” mantık yazın (Java 22 öncesi: manuel buffer; sonrası: gatherer API’sini deneyin).

## 7. Mülakat

**S: Java 22 LTS mi?**  
C: Hayır.

**S: Gatherers neyi `collect`ten farklı kılar?**  
C: Orta akışta durumlu, özel tüketim stratejileri tanımlamayı hedefler (preview).

**S: Üretimde preview açmak?**  
C: Riskli; upgrade’de kırılma olabilir.
