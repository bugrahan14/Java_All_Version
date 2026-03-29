# Java 10 (JDK 10)

## 1. Çıkış yılı

**Mart 2018**.

## 2. Bu sürümde öne çıkanlar

- **`var` ile yerel tip çıkarımı** (lambda parametrelerinde kullanılamaz).
- **Application Class-Data Sharing (CDS)** iyileştirmeleri — daha hızlı başlangıç.
- **Graal ile uyumlu** çalışmaların öncüleri (VM tarafı).
- **`Optional.orElseThrow()`** — `get()` yerine tercih edilen isim.
- **`copyOf` koleksiyonları** — `List.copyOf`, `Set.copyOf`, `Map.copyOf` (unmodifiable kopya).
- **Thread-local handshakes** — GC ve profil için düşük maliyetli duraklatma.

## 3. Önceki sürüme göre farklar (9 → 10)

| Konu | 9 | 10 |
|------|---|-----|
| Yerel tip çıkarımı | Yok | `var` |
| Immutable copy | `List.of` var | Var olan koleksiyondan `copyOf` |

## 4. Kod ile açıklama

### 4.1 `var`

```java
import java.util.HashMap;
import java.util.Map;

public class Var10 {
    public static void main(String[] args) {
        var map = new HashMap<String, Integer>();
        map.put("k", 1);
        for (var e : map.entrySet()) {
            System.out.println(e.getKey() + "=" + e.getValue());
        }
    }
}
```

### 4.2 `List.copyOf`

```java
import java.util.ArrayList;
import java.util.List;

public class CopyOfDemo {
    public static void main(String[] args) {
        var src = new ArrayList<String>();
        src.add("a");
        List<String> frozen = List.copyOf(src);
        src.add("b");
        System.out.println(frozen);
    }
}
```

### 4.3 `Optional.orElseThrow`

```java
import java.util.Optional;

public class OrElseThrow10 {
    public static void main(String[] args) {
        String s = Optional.of("x").orElseThrow();
        System.out.println(s);
    }
}
```

## 5. Gerçek hayatta / backend

`var` kod okunurluğunu artırabilir veya azaltabilir; **API sınırında** (public metot imzası) kullanılamaz. `copyOf` ile dışarıya verilen koleksiyonları **sızıntıyı önlemek** için dondurmak yaygındır.

## 6. Mini proje / senaryo

**Senaryo**: Servis katmanı `List<Order>` döndürürken iç listeyi `List.copyOf` ile sararak çağıranın `clear()` ile verinizi bozmasını engelleyin.

## 7. Mülakat

**S: `var` runtime’da `Object` mi olur?**  
C: Hayır; derleyici gerçek tipi üretir.

**S: `List.of` ile `List.copyOf` farkı?**  
C: `of` yeni sabit liste üretir; `copyOf` mevcut koleksiyondan okuma yapıp unmodifiable kopya verir.

**S: Java 10 LTS mi?**  
C: Hayır; üretimde çoğu ekip LTS (8, 11, 17, 21) tercih eder.
