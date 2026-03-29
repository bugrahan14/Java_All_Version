# Java 15 (JDK 15)

## 1. Çıkış yılı

**Eylül 2020**.

## 2. Bu sürümde öne çıkanlar

- **`record` (second preview)** / dil özelliği olarak olgunlaşma yolunda.
- **`sealed` types (preview)** — kapalı kalıtım.
- **Text blocks (standard)** — çok satırlı string kesinleşti.
- **Hidden classes** — framework’lerin dinamik sınıf üretimi için.
- **Shenandoah GC** üretim desteği (kullanılan build’e bağlı).
- **ZGC** iyileştirmeleri.
- **Foreign-Memory Access API** ikinci inkübatör.

## 3. Önceki sürüme göre farklar (14 → 15)

Text blocks **kesin**; sealed/record önizleme evrimi. JVM tarafında hidden classes.

## 4. Kod ile açıklama

### 4.1 Text block (kesin)

```java
public class JsonTemplate {
    public static String user(long id) {
        return """
            {
              "id": %d,
              "type": "user"
            }
            """.formatted(id);
    }
}
```

### 4.2 `String.stripIndent` / `translateEscapes`

```java
public class StripIndent {
    public static void main(String[] args) {
        String s = """
                hello
                world
                """.stripIndent();
        System.out.println(s);
    }
}
```

### 4.3 `record` (Java 16’da kesin; 15’te preview notu)

```java
public record Point(int x, int y) {}
```

## 5. Gerçek hayatta / backend

Text blocks, **OpenAPI örnekleri**, **Grafana/Prometheus sorgu şablonları**, **HTML e-posta** gövdeleri için kullanılır. Hidden classes, bytecode üreten ORM/proxy kütüphaneleri için önemlidir (uygulama geliştirici nadiren doğrudan dokunur).

## 6. Mini proje / senaryo

**Senaryo**: Elasticsearch sorgusunu text block içinde tutup `formatted` ile parametre enjekte eden küçük repository metodu yazın (SQL injection benzeri risk için parametreleri doğru kaçışla bağlayın).

## 7. Mülakat

**S: Text block’ta `%` ve JSON birlikte?**  
C: `formatted` kullanımında `%` özeldir; gerçek `%` için `%%` veya farklı birleştirme stratejisi.

**S: Hidden class nedir?**  
C: Framework’ün oluşturduğu, doğrudan reflection ile keşfedilmesi kısıtlı dinamik sınıflar için JVM desteği.

**S: Sealed class amacı?**  
C: Alt sınıf kümesini kapalı tutarak exhaustive pattern matching ve güvenli modelleme.
