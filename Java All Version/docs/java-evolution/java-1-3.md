# Java 1.3 (JDK 1.3)

## 1. Çıkış yılı

**Mayıs 2000**.

## 2. Bu sürümde öne çıkanlar

- **HotSpot JVM** dağıtımda öne çıkar (performans odaklı varsayılan VM yoluna giden süreç).
- **`java.lang.StrictMath`** — taşınabilir matematik.
- **Jar indexing**, sınıf yükleyici iyileştirmeleri.
- **CORBA / RMI-IIOP** ile ilgili API’lerde genişleme (kurumsal entegrasyon).
- Koleksiyon ve util tarafında küçük eklemeler (`Collections` yardımcıları 1.2’de başlamıştı; 1.3’te ek metotlar).

## 3. Önceki sürüme göre farklar (1.2 → 1.3)

Büyük dil değişikliği yok; ağırlık **JVM performansı**, kütüphane cilası ve kurumsal dağıtık teknolojilerde uyumluluk.

## 4. Kod ile açıklama

### 4.1 `Collections.sort` ile sıralama (1.2+ API, 1.3 ile yaygın kullanım)

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class SortUsers {
    public static void main(String[] args) {
        List names = new ArrayList();
        names.add("Zoe");
        names.add("Amy");
        Collections.sort(names);
        System.out.println(names);
    }
}
```

### 4.2 `StrictMath` ile deterministik hesap

```java
public class PortableMath {
    public static void main(String[] args) {
        double x = StrictMath.pow(2.0, 10.0);
        System.out.println(x);
    }
}
```

### 4.3 Çoklu kaynak kapatma (1.3’te try-with-resources yok — manuel)

```java
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStream;

public class ManualClose {
    public static void dump(String path) throws IOException {
        InputStream in = null;
        try {
            in = new FileInputStream(path);
            int b;
            while ((b = in.read()) != -1) {
                System.out.write(b);
            }
        } finally {
            if (in != null) {
                in.close();
            }
        }
    }
}
```

## 5. Gerçek hayatta / backend

1.3 dönemi, **J2EE** (servlet, JSP, EJB) büyümesi ile çakışır. Sunucu tarafında performans için **HotSpot** kritik önemdedir. Bugün doğrudan 1.3 hedeflemek yoktur; fakat **manuel kaynak yönetimi** ve **sıralama** kalıpları sonraki sürümlerde aynı fikirlerle devam eder.

## 6. Mini proje / senaryo

**Senaryo**: Büyük bir metin dosyasını bayt bayt okuyup stdout’a yazan küçük araç. `finally` ile akışı kapatın. Sonra Java 7+ ile `try-with-resources` versiyonunu yazıp satır sayısı ve hata riskini karşılaştırın.

## 7. Mülakat

**S: HotSpot nedir?**  
C: JIT derleme ve profil tabanlı optimizasyon yapan JVM uygulaması; “sıcak” kod yollarını makine koduna çevirir.

**S: `Math` vs `StrictMath`?**  
C: `StrictMath` IEEE 754 kurallarına daha sıkı uyum için; tam sayı taşınabilirliği gereken hesaplarda tercih edilebilir.

**S: try-with-resources hangi sürümde geldi?**  
C: **Java 7**.
