# Java 1.1 (JDK 1.1)

## 1. Çıkış yılı

**Şubat 1997**.

## 2. Bu sürümde öne çıkanlar

- **İç sınıflar (inner classes)** — UI ve olay dinleyicilerinde yoğun kullanım.
- **JavaBeans** konvansiyonları (getter/setter, `Serializable` ile bileşen modeli).
- **JDBC** — SQL ile veritabanı erişimi için standart API.
- **RMI (Remote Method Invocation)** — dağıtık nesne çağrıları.
- **Reflection** — çalışma zamanında sınıf/metot inceleme.
- AWT geliştirmeleri; **Unicode 2.0** desteği.

## 3. Önceki sürüme göre farklar (1.0 → 1.1)

| Alan | 1.0 | 1.1 |
|------|-----|-----|
| JDBC | Yok | Var |
| RMI | Yok | Var |
| İç sınıf | Yok | Var |
| Reflection | Sınırlı / yok | Genişletildi |

## 4. Kod ile açıklama

### 4.1 İç sınıf ile olay dinleyici (klasik desen)

```java
import java.awt.Frame;
import java.awt.Button;
import java.awt.event.ActionListener;
import java.awt.event.ActionEvent;

public class InnerListener {
    public static void main(String[] args) {
        Frame f = new Frame("1.1 inner class");
        Button b = new Button("Tıkla");
        b.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                System.out.println("Tıklandı");
            }
        });
        f.add(b);
        f.setSize(200, 100);
        f.setVisible(true);
    }
}
```

*(Java 1.1’de anonim iç sınıf kullanımı yaygınlaştı; lambda yok — lambda Java 8.)*

### 4.2 JDBC ile basit sorgu (API iskeleti)

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.Statement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class JdbcSketch {
    public static void main(String[] args) throws SQLException, ClassNotFoundException {
        Class.forName("org.h2.Driver"); // örnek: modern sürücü; 1.1'de sürücü adı farklı olurdu
        Connection conn = DriverManager.getConnection("jdbc:h2:mem:test", "sa", "");
        Statement st = conn.createStatement();
        ResultSet rs = st.executeQuery("SELECT 1");
        if (rs.next()) {
            System.out.println(rs.getInt(1));
        }
        conn.close();
    }
}
```

**Pratik not**: `DriverManager` + `Statement` deseni eğitim için anlaşılır; üretimde **try-with-resources (Java 7+)** ve **PreparedStatement** tercih edilir.

### 4.3 Reflection ile sınıf adını okuma

```java
public class ReflectName {
    public static void main(String[] args) {
        System.out.println(ReflectName.class.getName());
    }
}
```

## 5. Gerçek hayatta / backend

**JDBC**, kurumsal Java’nın omurgası oldu: servlet + JDBC ile dinamik web, ardından EJB/J2EE ekosistemi. **RMI**, dağıtık nesne için kullanıldı; sonra HTTP/REST ve mesaj kuyrukları ile birlikte düşünüldü. Bugün RMI birçok yeşil alan projede yerini **HTTP/gRPC** ve **Kafka** gibi protokollere bıraktı.

## 6. Mini proje / senaryo

**Senaryo**: H2 veya PostgreSQL’e bağlanıp tek tablodan `SELECT` yapan küçük konsol uygulaması. Kaynakları `try-finally` ile kapatın; ardından aynı kodu Java 7+ `try-with-resources` ile yeniden yazıp farkı not edin.

## 7. Mülakat

**S: JDBC’de `Statement` ile `PreparedStatement` farkı?**  
C: `PreparedStatement` parametre bağlar, SQL injection riskini azaltır ve çoğu sürücüde plan önbelleği ile daha verimli olabilir.

**S: İç sınıf neden eklendi?**  
C: Olay tabanlı UI ve kapsülleme: dış sınıfın özel alanlarına erişen, isim çakışmasını azaltan yapılar.

**S: RMI’nin dezavantajı?**  
C: Güvenlik duvarı / NAT, sürüm uyumu, serileştirme kırılganlığı; modern sistemlerde genelde HTTP tabanlı API’ler tercih edilir.
