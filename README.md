[![Okul Giriş · Bir kart, farklı okuyucular](assets/kapak.jpg)](https://www.hikmetkarsen.com/projeler/okul)

[English](README.en.md)　·　[Nasıl yapıldı? ↗](https://www.hikmetkarsen.com/projeler/okul)　·　[Hikmet Karsen](https://github.com/karsenhikmet)

# Bir kart, farklı okuyucular

Okul girişlerini izlemek için geliştirilen sistem, kapıdaki cihazları okul yönetiminin kullandığı panele bağlamayı hedefliyor. Müdür, güvenlik ve yönetici rollerinin erişimi ayrı tanımlanıyor.

**Node.js · PostgreSQL · TypeScript**

## Aynı kart neden iki farklı numara verir?

Bir okuyucu kart numarasını onluk sayı olarak iletirken diğeri baytları ters sırada okuyabilir. Sistem her okuyucunun tanımlı biçimini kullanır. Baştaki sıfırları koruyarak tek bir kart numarası üretir. Böylece eşleştirme cihazın gösterimine bağlı kalmaz.

## Sistem mimarisi

```mermaid
flowchart TD
    A["Kart okuyucu"] -.-> B["Kapı programı"] -.-> C["Node.js sunucusu"]
    C --> D[("Okula ait kayıtlar")]
    C -.-> E["Yetkili panel"]
```

Kesik çizgiler planlanan veya incelemedeki bağlantıları gösterir. İnternet kesilirse kayıtların kapıda sıraya alınması ve eksik kayıtlar ulaşana kadar devamsızlık listesinin geçici olarak gösterilmesi planlanıyor.

## Proje durumu

Okul ayrımı, roller, iki adımlı giriş altyapısı ve kart dönüşümü hazır. Giriş ekranları ve öğrenci arama incelemede. Gerçek okuyucu, kamera ve geçiş kaydıyla uçtan uca kullanım planlanıyor.

*Bu repo projenin teknik tanıtımını içerir. Uygulama kaynak kodu gizlidir.*

---

Diğer projeler　·　[Ord](https://github.com/karsenhikmet/Ord-Showcase) · [SeaPMS](https://github.com/karsenhikmet/SeaPMS-Showcase)　·　[İletişim](mailto:hikmet@hikmetkarsen.com)
