# Java 1.2 (JDK 1.2 — “Java 2 Platform”)

## 1. Çıkış yılı

**Aralık 1998**. Pazarlama olarak **“Java 2”** dönemi başlar; dil sürüm numarası **1.2** kalır.

## 2. Bu sürümde öne çıkanlar

- **Java Collections Framework**: `List`, `Map`, `Set` arayüzleri; `ArrayList`, `HashMap`, `HashSet`, `Iterator`.
- **Swing** (`javax.swing`) — AWT’ye göre zengin bileşen seti.
- **`strictfp`** — kayan nokta taşınabilirliği için.
- **Ref Java 2 security policy** genişlemeleri.
- JIT ve performans iyileştirmeleri (platform).

## 3. Önceki sürüme göre farklar (1.1 → 1.2)

| Konu | 1.1 | 1.2 |
|------|-----|-----|
| Koleksiyonlar | Vector, Hashtable ağırlıklı | Birleşik Collections API |
| Zengin UI | AWT | Swing eklenir |
| Iterator | Enumeration ağırlıklı | `Iterator` deseni |

## 4. Kod ile açıklama

### 4.1 `ArrayList` ve `Iterator` (Collections çağı)

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class CollectionsBasics {
    public static void main(String[] args) {
        List names = new ArrayList();
        names.add("Ada");
        names.add("Bob");
        for (Iterator it = names.iterator(); it.hasNext(); ) {
            String n = (String) it.next();
            System.out.println(n);
        }
    }
}
```

### 4.2 `HashMap` ile basit önbellek

```java
import java.util.HashMap;
import java.util.Map;

public class UserCache {
    public static void main(String[] args) {
        Map cache = new HashMap();
        cache.put(1L, "alice@example.com");
        cache.put(2L, "bob@example.com");
        System.out.println(cache.get(1L));
    }
}
```

### 4.3 Swing ile minimal form (tarihsel)

```java
import javax.swing.JFrame;
import javax.swing.JButton;

public class TinySwing {
    public static void main(String[] args) {
        JFrame f = new JFrame("JDK 1.2+ Swing");
        f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        f.getContentPane().add(new JButton("OK"));
        f.setSize(220, 80);
        f.setVisible(true);
    }
}
```

## 5. Gerçek hayatta / backend

Collections Framework, servlet tabanlı web ve erken kurumsal uygulamalarda **DTO listeleri**, **önbellek**, **oturum verisi** için standart hale geldi. Swing çoğunlukla masaüstü / iç araçlarda kaldı; backend’de asıl miras **List/Map** soyutlamasıdır.

## 6. Mini proje / senaryo

**Senaryo**: `HashMap` ile “kullanıcı id → son giriş zamanı (ms)” tutan in-memory servis. İki thread aynı anda güncellerse ne olur? (Cevap: `HashMap` thread-safe değil; sonra `ConcurrentHashMap` veya dış kilitleme öğrenilir.)

## 7. Mülakat

**S: `Hashtable` ile `HashMap` farkı (klasik soru)?**  
C: `Hashtable` null anahtar/değer kabul etmez ve metotları senkronized; `HashMap` null’a izin verir (tek null key) ve varsayılan olarak senkronize değildir.

**S: Fail-fast iterator ne demek?**  
C: Yapısal değişiklik sırasında `ConcurrentModificationException` fırlatabilen iterator davranışı (çoğu standart koleksiyonda).

**S: “Java 2” ile “Java 1.2” aynı mı?**  
C: Pazarlama adı vs. sürüm numarası; platform 1.2 ile birlikte “Java 2” markası kullanıldı.
