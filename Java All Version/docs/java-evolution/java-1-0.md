# Java 1.0 (JDK 1.0)

## 1. Çıkış yılı

**Ocak 1996** — Sun Microsystems’in ilk “Java Development Kit” dağıtımı. Pazarlama adı “Java”; platform sürümü **1.0**.

## 2. Bu sürümde öne çıkanlar

- **Dil**: Sınıflar, arayüzler, paketler, istisna modeli (`try` / `catch` / `throws`), çoklu kalıtım yok (tek sınıf + çoklu arayüz).
- **Kütüphane**: `java.lang`, `java.util` (Vector, Hashtable, Stack — eski koleksiyonlar), `java.io`, `java.net`, **AWT** (grafik).
- **Applet** modeli ve güvenlik sandbox’ı (tarayıcı içi çalışma vizyonu).
- **JVM**: Bytecode + “Write once, run anywhere” fikrinin temeli.

## 3. Önceki sürüme göre farklar

Önceki ticari “JDK” yok; bu **ilk** GA sürümüdür. Öncesi Oak/çalışma prototipleri geliştirici dışındaydı.

## 4. Kod ile açıklama

### 4.1 Basit sınıf ve `main` (hâlâ geçerli çekirdek)

```java
public class HelloJDK1 {
    public static void main(String[] args) {
        System.out.println("JDK 1.0 çağından kalma main imzası aynı");
    }
}
```

### 4.2 Eski koleksiyon: `Vector` (1.0’dan gelen API)

```java
import java.util.Vector;

public class OrderIds {
    public static void main(String[] args) {
        Vector ids = new Vector();
        ids.addElement("A-100");
        ids.addElement("B-200");
        for (int i = 0; i < ids.size(); i++) {
            String id = (String) ids.elementAt(i);
            System.out.println(id);
        }
    }
}
```

**Not (modern bakış)**: `Vector` metotları `synchronized` olduğu için tek başına “thread-safe liste” sanılırsa yanlış kullanım yaygındır; bileşik işlemler yine yarış durumuna açıktır.

### 4.3 AWT ile minimal pencere (tarihsel)

```java
import java.awt.Frame;
import java.awt.Label;

public class TinyUi {
    public static void main(String[] args) {
        Frame f = new Frame("JDK 1.0 AWT");
        f.add(new Label("Merhaba"));
        f.setSize(200, 80);
        f.setVisible(true);
    }
}
```

Backend geliştiricide AWT pratikte kullanılmaz; fakat “Java’nın ilk UI katmanı” budur.

## 5. Gerçek hayatta / backend

1996’da kurumsal backend çoğunlukla **C/C++/COBOL** iken Java; **ağ programlama** (`java.net`), **serileştirme** (erken dönem RMI ile birlikte düşünülür) ve **taşınabilir iş mantığı** ile sunucu tarafına yayıldı. Bugün doğrudan JDK 1.0 kullanılmaz; fakat `main` imzası, paketler ve temel OOP akışı aynıdır.

## 6. Mini proje / senaryo

**Senaryo**: “Sipariş numaralarını bellekte tutan mini konsol uygulaması” — `Vector` ile ekleme ve listeleme; sonra aynı mantığı modern projede `ArrayList` ile karşılaştırın (casting ve büyüme stratejisi farkı).

## 7. Mülakat

**S: Java 1.0’da generics var mıydı?**  
C: Hayır. Generics **Java 5** ile geldi; 1.0’da koleksiyonlar ham tip (`Object`) ve cast ile kullanılırdı.

**S: `Vector` neden “eski” sayılır?**  
C: API tarzı (Enumeration, `elementAt`) ve her metotta senkronizasyon maliyeti. Çoğu kodda `ArrayList` + ihtiyaç halinde dışarıdan kilitleme tercih edilir.

**S: JDK ile JRE farkı bu bağlamda ne?**  
C: JDK geliştirme araçlarını (`javac` vb.) içerir; JRE çalıştırma ortamıdır. 1.0 döneminde de dağıtım ayrımı vardı.
