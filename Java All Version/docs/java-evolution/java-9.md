# Java 9 (JDK 9)

## 1. Çıkış yılı

**Eylül 2017**.

## 2. Bu sürümde öne çıkanlar

- **Java Platform Module System (JPMS)** — `module-info.java`, `requires` / `exports` / `opens`.
- **Jigsaw** ile JDK modülerleşmesi; **rt.jar** parçalanması.
- **JShell** — etkileşimli REPL.
- **G1** varsayılan garbage collector (server sınıf makinelerde).
- **private interface methods** — arayüz içi yardımcı metot.
- **`ProcessHandle`** — süreç bilgisi ve ağaç.
- **`StackWalker`** — verimli stack walk.
- **`Optional`**: `stream()`, `ifPresentOrElse`, `or`.
- **`List.of`, `Set.of`, `Map.of`** — kısa immutable koleksiyon fabrikaları.
- **`try-with-resources`**: effectively final değişken ile.

## 3. Önceki sürüme göre farklar (8 → 9)

| Konu | 8 | 9 |
|------|---|---|
| Ambalaj | Classpath düz JAR | Modül yolu opsiyonel |
| Koleksiyon sabitleri | `Collections.unmodifiableList` | `List.of` |
| REPL | Yok | JShell |

## 4. Kod ile açıklama

### 4.1 `module-info.java` (örnek)

```java
module com.example.app {
    requires java.sql;
    exports com.example.api;
}
```

`java.net.http` modülü **Java 11** ile geldi; Java 9 örneğinde `java.sql` veya `java.logging` gibi JDK modülleri kullanılır.

### 4.2 `List.of` / `Map.of`

```java
import java.util.List;
import java.util.Map;

public class ImmutableFactories {
    public static void main(String[] args) {
        List<String> names = List.of("a", "b");
        Map<String, Integer> scores = Map.of("a", 1, "b", 2);
        System.out.println(names.size() + scores.get("a"));
    }
}
```

### 4.3 JShell kullanımı (komut satırı)

```text
jshell> int x = 2 + 3
x ==> 5
```

### 4.4 `ProcessHandle` ile PID

```java
public class PidDemo {
    public static void main(String[] args) {
        long pid = ProcessHandle.current().pid();
        System.out.println(pid);
    }
}
```

## 5. Gerçek hayatta / backend

JPMS, kütüphane yazarları için **strong encapsulation** sağlar; birçok Spring Boot uygulması hâlâ **unnamed module** + classpath ile çalışır. `List.of`/`Map.of` konfigürasyon ve test fixture’larında yaygındır. **Migration**: reflection tabanlı framework’ler için `opens` gerekebilir.

## 6. Mini proje / senaryo

**Senaryo**: İki paketli küçük proje: `api` ve `impl`. `module-info` ile `impl` modülü `api`’yi `requires` eder ve sadece public paketi export eder. Spring olmadan saf JPMS öğrenmek için uygundur.

## 7. Mülakat

**S: `exports` vs `opens`?**  
C: `exports` derleme ve çalışma zamanı erişimi; `opens` reflection için paketi açar.

**S: Classpath ve module-path birlikte mi?**  
C: Evet; unnamed module köprüsü oluşur; karma yapılarda dikkat gerekir.

**S: `List.of` null eleman kabul eder mi?**  
C: Hayır; `NullPointerException`.
