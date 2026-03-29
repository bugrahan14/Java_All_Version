# Java Sürüm Evrimi (1.0 → 23)

Bu klasör, JDK’nın kronolojik gelişimini yazılım mühendisi perspektifinden özetler. Her dosya tek bir sürüme aittir: çıkış tarihi, öne çıkan özellikler, önceki sürüme göre farklar, kod örnekleri, backend kullanımı, mini senaryo ve mülakat notları.

## LTS ve sürüm modeli

**Uzun süre desteklenen (LTS)** sürümler: **8, 11, 17, 21**. Kurumsal backend projeleri genelde LTS’e sabitlenir veya LTS’ten LTS’e yükseltilir.

Java **9** ile birlikte **6 ayda bir** özellik sürümü modeli geldi; LTS dışındaki sürümler kısa ömürlüdür ve üretimde “her sürüme atlama” yerine LTS geçişi yaygındır.

```mermaid
flowchart LR
  subgraph lts [LTS_surumleri]
    j8[Java8_2014]
    j11[Java11_2018]
    j17[Java17_2021]
    j21[Java21_2023]
  end
  j8 --> j11 --> j17 --> j21
```

## Kronoloji (özet)

| Sürüm | Yaklaşık GA | Not |
|-------|-------------|-----|
| [Java 1.0](java-1-0.md) | Ocak 1996 | İlk JDK |
| [Java 1.1](java-1-1.md) | Şubat 1997 | İç sınıflar, JDBC, RMI |
| [Java 1.2](java-1-2.md) | Aralık 1998 | “Java 2”, Collections, Swing |
| [Java 1.3](java-1-3.md) | Mayıs 2000 | HotSpot varsayılan |
| [Java 1.4](java-1-4.md) | Şubat 2002 | Assert, regex, NIO (java.nio) |
| [Java 5](java-5.md) | Eylül 2004 | Generics, annotations, enum |
| [Java 6](java-6.md) | Aralık 2006 | Scripting, derleyici API |
| [Java 7](java-7.md) | Temmuz 2011 | try-with-resources, fork/join |
| [Java 8](java-8.md) | Mart 2014 | **LTS**, lambda, Stream, java.time |
| [Java 9](java-9.md) | Eylül 2017 | Modül sistemi (JPMS) |
| [Java 10](java-10.md) | Mart 2018 | `var`, paralel GC iyileştirmeleri |
| [Java 11](java-11.md) | Eylül 2018 | **LTS**, HttpClient, `var` genişlemesi |
| [Java 12](java-12.md) | Mart 2019 | Switch ifadesi (önizleme) |
| [Java 13](java-13.md) | Eylül 2019 | Metin blokları (önizleme) |
| [Java 14](java-14.md) | Mart 2020 | `record` önizleme, pattern matching önizleme |
| [Java 15](java-15.md) | Eylül 2020 | Çoklu sealed sınıf önizlemesi, metin blokları |
| [Java 16](java-16.md) | Mart 2021 | `record` kesinleşti, foreign linker inkübatör |
| [Java 17](java-17.md) | Eylül 2021 | **LTS**, sealed, PM switch, macOS AArch64 |
| [Java 18](java-18.md) | Mart 2022 | UTF-8 varsayılan, basit web sunucusu |
| [Java 19](java-19.md) | Eylül 2022 | Virtual threads önizleme, structured concurrency önizleme |
| [Java 20](java-20.md) | Mart 2023 | Virtual threads 2. önizleme, scoped values önizleme |
| [Java 21](java-21.md) | Eylül 2023 | **LTS**, virtual threads kesin, structured concurrency |
| [Java 22](java-22.md) | Mart 2024 | Stream gatherers önizleme, 22 özellik |
| [Java 23](java-23.md) | Eylül 2024 | Markdown doc comments, primitive types in patterns önizleme |

Tarihler yayıncı duyurularına göre yuvarlanmıştır; kesin tarih için [OpenJDK JDK Updates](https://openjdk.org/projects/jdk/) sayfalarına bakın.

## İndeks — dosyalar

- [java-1-0.md](java-1-0.md) · [java-1-1.md](java-1-1.md) · [java-1-2.md](java-1-2.md) · [java-1-3.md](java-1-3.md) · [java-1-4.md](java-1-4.md)
- [java-5.md](java-5.md) · [java-6.md](java-6.md) · [java-7.md](java-7.md)
- [java-8.md](java-8.md) · [java-9.md](java-9.md) · [java-10.md](java-10.md) · [java-11.md](java-11.md)
- [java-12.md](java-12.md) · [java-13.md](java-13.md) · [java-14.md](java-14.md) · [java-15.md](java-15.md) · [java-16.md](java-16.md)
- [java-17.md](java-17.md) · [java-18.md](java-18.md) · [java-19.md](java-19.md) · [java-20.md](java-20.md)
- [java-21.md](java-21.md) · [java-22.md](java-22.md) · [java-23.md](java-23.md)

## Okuma önerisi

1. **1.0–1.4**: Tarihsel bağlam ve API kökleri.  
2. **5–7**: Kurumsal Java kalıplarının temeli.  
3. **8, 11, 17, 21**: Güncel backend ekosisteminin beklentileri; bu dosyalar daha ayrıntılı yazılmıştır.
