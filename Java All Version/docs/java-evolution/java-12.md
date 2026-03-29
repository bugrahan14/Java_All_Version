# Java 12 (JDK 12)

## 1. Çıkış yılı

**Mart 2019**.

## 2. Bu sürümde öne çıkanlar

- **Switch expressions (preview)** — `switch` değer döndürür, `break` yerine `yield` / ok ok sözdizimi.
- **Shenandoah GC** (OpenJDK dağıtımına bağlı kullanılabilirlik).
- **JVM Constants API** (`java.lang.constant`).
- **`CompactNumberFormat`** — “1.2M” gibi kısa sayı formatı.
- **`String`**: `indent`, `transform`, `describeConstable` (Constants API ile ilişkili).

## 3. Önceki sürüme göre farklar (11 → 12)

Dil tarafında **switch expression** önizlemesi; üretimde preview açmadan kullanılmazdı. Kütüphane tarafında sayı/sabit temsil iyileştirmeleri.

## 4. Kod ile açıklama

### 4.1 Switch expression (Java 14+ kesin; 12’de preview hatırlatması)

Java 12’de preview için `--enable-preview` gerekirdi. Modern (14+) örnek:

```java
public class SwitchExpr {
    public static String label(int day) {
        return switch (day) {
            case 1, 2, 3, 4, 5 -> "weekday";
            case 6, 7 -> "weekend";
            default -> "unknown";
        };
    }
}
```

### 4.2 `CompactNumberFormat`

```java
import java.text.CompactNumberFormat;
import java.text.NumberFormat;
import java.util.Locale;

public class CompactFmt {
    public static void main(String[] args) {
        NumberFormat nf = CompactNumberFormat.getCompactNumberInstance(Locale.US, NumberFormat.Style.SHORT);
        System.out.println(nf.format(1_200_000));
    }
}
```

### 4.3 `String.indent`

```java
public class IndentDemo {
    public static void main(String[] args) {
        String block = "  line\n  line2\n";
        System.out.print(block.indent(4));
    }
}
```

## 5. Gerçek hayatta / backend

`CompactNumberFormat` dashboard ve raporlarda okunabilir sayı gösterimi için kullanılır. Switch expression evrimi, **enum durum** ve **parse** sonrası dallanmayı sadeleştirir (sonraki sürümlerde kesinleşti).

## 6. Mini proje / senaryo

**Senaryo**: API yanıtında büyük sayıları locale duyarlı kısaltılmış formatta döndüren küçük yardımcı sınıf yazın (birim test ile birkaç locale).

## 7. Mülakat

**S: Java 12 LTS mi?**  
C: Hayır; 6 aylık sürüm.

**S: Preview özellik üretimde?**  
C: Genelde hayır; API değişebilir.

**S: `yield` ne zaman kullanılır?**  
C: Switch expression blok gövdesinde değer döndürmek için (ok ok `->` kullanılmıyorsa).
