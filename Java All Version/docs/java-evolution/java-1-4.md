# Java 1.4 (JDK 1.4)

## 1. Çıkış yılı

**Şubat 2002**.

## 2. Bu sürümde öne çıkanlar

- **`assert` anahtar kelimesi** — tasarım-by-contract tarzı iddialar (varsayılan kapalı; `-ea` ile açılır).
- **Regular expressions**: `java.util.regex` (`Pattern`, `Matcher`).
- **NIO (New I/O)**: `java.nio`, `ByteBuffer`, `Channel`, `Selector` — bloklamayan I/O temeli.
- **Logging API**: `java.util.logging`.
- **XML işleme**: JAXP (DOM/SAX), sonra eklerle büyüdü.
- **Chained exceptions** — `Throwable#getCause`.

## 3. Önceki sürüme göre farklar (1.3 → 1.4)

| Konu | 1.3 | 1.4 |
|------|-----|-----|
| Assert | Yok | Var |
| Regex | Yok | `java.util.regex` |
| Yüksek performans I/O | Klasik stream ağırlıklı | Channels + buffers |
| Loglama | Yaygın olarak log4j vb. | JDK içi JUL |

## 4. Kod ile açıklama

### 4.1 `assert` kullanımı

```java
public class PriceAssert {
    public static double discount(double price, double rate) {
        assert price >= 0 : "price negatif olamaz";
        assert rate >= 0 && rate <= 1 : "rate 0-1 aralığında olmalı";
        return price * (1 - rate);
    }

    public static void main(String[] args) {
        System.out.println(discount(100, 0.2));
    }
}
```

Çalıştırırken: `java -ea PriceAssert` (assertions enabled).

### 4.2 Regex ile e-posta kabaca doğrulama

```java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

public class EmailProbe {
    private static final Pattern P = Pattern.compile("^[\\w.+-]+@[\\w.-]+\\.[A-Za-z]{2,}$");

    public static boolean ok(String s) {
        Matcher m = P.matcher(s);
        return m.matches();
    }

    public static void main(String[] args) {
        System.out.println(ok("a@b.co"));
    }
}
```

### 4.3 NIO `FileChannel` ile dosyadan okuma (1.4+)

```java
import java.io.RandomAccessFile;
import java.nio.ByteBuffer;
import java.nio.channels.FileChannel;

public class NioRead {
    public static void main(String[] args) throws Exception {
        RandomAccessFile raf = new RandomAccessFile("README.md", "r");
        try {
            FileChannel ch = raf.getChannel();
            ByteBuffer buf = ByteBuffer.allocate(1024);
            int read = ch.read(buf);
            System.out.println("Okunan bayt: " + read);
        } finally {
            raf.close();
        }
    }
}
```

## 5. Gerçek hayatta / backend

- **Regex**: log satırı ayrıştırma, basit validasyon, yapılandırma kontrolleri.  
- **NIO**: yüksek eşzamanlı socket sunucuları (ör. `Selector`); bugün Netty gibi kütüphaneler bu fikirleri soyutlar.  
- **JUL**: bazı kütüphaneler hâlâ köprülenir; çoğu projede SLF4J + Logback/Log4j2 kullanılır.

## 6. Mini proje / senaryo

**Senaryo**: Erişim log dosyasından satır satır IP adresi çıkaran küçük araç: `Pattern` ile IP yakalama, eşsiz IP’leri `HashSet`’te toplama. Bu, backend’de “basit analitik” ön işleme örneğidir.

## 7. Mülakat

**S: Assert üretimde açılmalı mı?**  
C: Tartışmalı; çoğu ekip `-ea` kullanmaz veya assert’i sadece testlerde çalıştırır. Kritik doğrulamalar için genelde açık `if` + anlamlı istisna tercih edilir.

**S: NIO ile klasik `InputStream` farkı?**  
C: Buffer ve kanal modeli; çoklu bağlantıda `Selector` ile tek thread’de çok socket yönetme imkânı.

**S: Chained exception faydası?**  
C: Kök nedeni (`cause`) koruyarak üst katmana sarılmış istisnalarda hata ayıklamayı kolaylaştırır.
