# Java 23 (JDK 23)

## 1. Çıkış yılı

**Eylül 2024**.

## 2. Bu sürümde öne çıkanlar

- **Markdown documentation comments** — `///` ile JavaDoc’u Markdown tarzında yazma (JEP 467).
- **Primitive types in patterns, `instanceof`, and `switch` (preview)** — kutulu tiplerden öte primitif desenler.
- **Module import declarations (preview)** — modül içe aktarma sadeleştirmesi.
- **Compact source files & instance main methods (preview)** — küçük program ergonomisi.
- **Generational Shenandoah** (sürüm notları).
- **ZGC: default generation mode** iyileştirmeleri (JEP takibi).

*Önizleme özelliklerinin tam listesi ve numaraları için JDK 23 release notes kullanın.*

## 3. Önceki sürüme göre farklar (22 → 23)

Dokümantasyon deneyimi ve dil önizlemeleri; GC iyileştirmeleri.

## 4. Kod ile açıklama

### 4.1 Klasik JavaDoc vs Markdown doc (kavram)

```java
/**
 * Kullanıcıyı id ile yükler.
 *
 * @param id kullanıcı kimliği
 * @return kullanıcı kaydı
 */
public record User(long id, String name) {}
```

Java 23+ ile `///` Markdown doc yorumları (ortamınızda etkinse):

```java
public class UserLoader {
    /// Loads a user by **id**.
    ///
    /// - **throws** `IllegalArgumentException` if id ≤ 0
    public User load(long id) {
        if (id <= 0) throw new IllegalArgumentException();
        return new User(id, "demo");
    }

    public record User(long id, String name) {}
}
```

### 4.2 `switch` ile int desenleri (preview — `--enable-preview`)

```java
public class IntPatternSketch {
    public static String bucket(int code) {
        // Preview: switch (code) { case 200 -> ... } benzeri primitif desenler
        return switch (code) {
            case 200 -> "ok";
            case 404 -> "missing";
            default -> "other";
        };
    }
}
```

### 4.3 Modüler olmayan projede basit servis

```java
import java.util.Objects;

public class IdempotencyKey {
    public static String normalize(String raw) {
        Objects.requireNonNull(raw);
        return raw.strip().toLowerCase();
    }
}
```

## 5. Gerçek hayatta / backend

Markdown doc comments, **internal API rehberleri** ve **kütüphane yazarları** için okunabilirliği artırır (render pipeline aracına bağlı). Primitif pattern’ler, **protokol kodları** ve **durum makineleri** için `switch` ergonomisini geliştirir.

## 6. Mini proje / senaryo

**Senaryo**: Küçük bir modül (`module-info.java`) ile `exports` edilen bir `api` paketinde Markdown doc yorumları yazın ve `javadoc` çıktısını inceleyin (JDK 23 toolchain).

## 7. Mülakat

**S: Java 23 LTS mi?**  
C: Hayır; sonraki LTS tipik olarak **Java 25** (takvim Oracle/OpenJDK duyurularına göre güncellenir).

**S: Markdown doc geriye uyumlu mu?**  
C: Yorum formatı yeni; araç zinciri (IDE, javadoc) sürümü önemlidir.

**S: Preview özelliği nasıl derlenir?**  
C: `javac --release 23 --enable-preview ...` ve çalıştırmada `java --enable-preview`.

**S: Kutulu `Integer` switch ile `int` switch farkı (preview bağlamında)?**  
C: Null ve kutulama maliyeti; primitif desenler daha doğrudan olabilir.
