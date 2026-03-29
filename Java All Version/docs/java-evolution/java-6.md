# Java 6 (JDK 6 — “Mustang”)

## 1. Çıkış yılı

**Aralık 2006**.

## 2. Bu sürümde öne çıkanlar

- **Scripting** (`javax.script`) — JSR 223 ile JVM’de script motorları (Rhino vb.).
- **Derleyici API** (`javax.tools.JavaCompiler`) — programatik derleme.
- **JDBC 4.0** — sürücü yükleme kolaylıkları, `RowSet` iyileştirmeleri.
- **Annotations on types** (JSR 308 öncüleri bazıları 7/8’e kaydı; 6’da bazı pluggable annotation processing iyileştirmeleri).
- Performans: GC iyileştirmeleri, görsel ve masaüstü API’ler (Swing) cilası.
- **Web Services** metadata ile ilgili JAX-WS/JAXB ekosistemi ile uyumlu sürüm.

## 3. Önceki sürüme göre farklar (5 → 6)

Büyük dil değişikliği sınırlı; ağırlık **kütüphane**, **performans** ve **kurumsal entegrasyon** (JDBC 4, web services).

## 4. Kod ile açıklama

### 4.1 Script engine ile mini ifade (Rhino / Nashorn sonradan)

```java
import javax.script.ScriptEngine;
import javax.script.ScriptEngineManager;
import javax.script.ScriptException;

public class ScriptEval {
    public static void main(String[] args) throws ScriptException {
        ScriptEngine engine = new ScriptEngineManager().getEngineByName("javascript");
        if (engine == null) {
            System.out.println("JavaScript engine yok (JDK 15+ Nashorn kaldırıldı)");
            return;
        }
        Object r = engine.eval("1 + 2");
        System.out.println(r);
    }
}
```

**Not**: Modern JDK’da Nashorn yok; örnek tarihsel/ortam bağımlıdır.

### 4.2 `@Override` ile güvenli implementasyon

```java
import java.util.AbstractList;
import java.util.List;

public class SingleList<T> extends AbstractList<T> {
    private final T value;

    public SingleList(T value) {
        this.value = value;
    }

    @Override
    public T get(int index) {
        if (index != 0) throw new IndexOutOfBoundsException();
        return value;
    }

    @Override
    public int size() {
        return 1;
    }
}
```

### 4.3 JDBC 4: `Class.forName` bazen gerekmez (DataSource tercih)

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class Jdbc6Style {
    public static Connection connect(String url) throws SQLException {
        return DriverManager.getConnection(url);
    }
}
```

## 5. Gerçek hayatta / backend

Java 6 uzun süre kurumsal **“stabilite”** sürümü olarak kaldı. Birçok uygulama **app server** (Tomcat 6/7 dönemi) ile bu JVM’de çalıştı. Bugün yeni proje için Java 6 hedeflemek **güvenlik ve kütüphane uyumu** açısından önerilmez.

## 6. Mini proje / senaryo

**Senaryo**: `JavaCompiler` API ile diskteki küçük bir `.java` dosyasını derleyip classpath’e yükleyen “plugin yükleme” iskeleti (dikkat: güvenlik sandbox şart — üretimde imzalı modül/plugin modeli düşünülür).

## 7. Mülakat

**S: Java 6 neden uzun yaşadı?**  
C: Kurumsal onay süreçleri, app server sertifikasyonları ve “çalışıyorsa dokunma” kültürü.

**S: Scripting JVM’de neden riskli?**  
C: Kullanıcı girdisi ile dinamik kod çalıştırmak güvenlik ve determinizm riski oluşturur.

**S: JDBC 4’ün pratik faydası?**  
C: Servis sağlayıcı mekanizması ile sürücü keşfi kolaylaşır; yine de connection pool (HikariCP vb.) üretim standardıdır.
