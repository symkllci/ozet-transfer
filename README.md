# Özet Transfer

Ankara ve Bodrum merkezli VIP transfer şirketi GO OZET GROUP için iki dilli web sitesi. Ziyaretçiler hizmetleri ve araç filosunu inceliyor, kısa bir form doldurup WhatsApp'tan fiyat istiyor.

**Canlı site: [ozetgroup.com](https://www.ozetgroup.com)**

![Hızlı rezervasyon formunun olduğu ana sayfa](home.png)

> Bu repo projeyi tanıtır. Site bir müşteriye ait olduğu için kaynak kod gizlidir.

## Amaç

Şirketin internette bir vitrine ve müşterilerin hızlıca teklif isteyebileceği bir yola ihtiyacı vardı. Site, uzun bir iletişim formu yerine yolculuk bilgilerini hazır bir WhatsApp mesajına çeviriyor.

## Neler içeriyor?

- **Hızlı rezervasyon formu:** nereden, nereye, tarih, saat ve yolcu sayısı bir WhatsApp mesajına dönüşüyor
- **Adres önerileri:** açık kaynaklı Photon servisi, yazarken konumu tamamlıyor
- **İki dil:** Türkçe ve İngilizce sayfalar
- **WhatsApp destek penceresi:** fiyat, rezervasyon ve havalimanı transferi için hazır mesajlar
- **Hizmet ve filo sayfaları:** havalimanı, şehirler arası, kurumsal ve düğün transferleri ile mevcut araçlar
- **Uyumlu tasarım:** telefon, tablet ve bilgisayarda çalışıyor

## Ekran görüntüleri

| Hizmetler | Araç filosu |
|---|---|
| ![Hizmetler sayfası](services.png) | ![Araç filosu sayfası](fleet.png) |

| Hakkımızda |
|---|
| ![Hakkımızda sayfası](about.png) |

## Kullanılan teknolojiler

| Alan | Teknoloji |
|---|---|
| Backend | ASP.NET Core MVC, C# |
| Ön yüz | Razor, HTML, CSS, JavaScript, Bootstrap, jQuery |
| Adres arama | Photon API |
| Barındırma | Windows hosting, Plesk, Let's Encrypt |

## Nasıl çalışıyor?

```
Rezervasyon formu → adres önerileri (Photon) → hazır mesaj → WhatsApp
```

## Çözdüğüm sorunlar

- **Bootstrap iki kez yükleniyordu:** Fazla olanı kaldırdım, sayfalar daha az kod indiriyor.
- **İlk görsel yavaş açılıyordu:** Ana görsel artık WebP ve önce yükleniyor. Aşağıdaki görseller gerekene kadar bekliyor.

## Sonuçlar

26 Aralık 2026'da Google PageSpeed Insights ile ölçüldü. Puanlar zamanla değişebilir.

| Kategori | Mobil | Masaüstü |
|---|---|---|
| Performans | 95 | 100 |
| Erişilebilirlik | 95 | 95 |
| En iyi uygulamalar | 100 | 100 |
| SEO | 100 | 100 |

## Yazar

**Şeyma Kelleci** tarafından geliştirildi. Tasarım, şirket için özelleştirdiğim ücretsiz bir Bootstrap temasıyla başladı.

[Portfolyo](https://seymakelleci.com) · [LinkedIn](https://www.linkedin.com/in/seymakelleci) · [GitHub](https://github.com/symkllci)

## Lisans ve notlar

Bu, GO OZET GROUP için yapılmış ticari bir projedir. Kaynak kod, müşteri bilgileri ve sunucu ayarları gizlidir, burada paylaşılmaz. Marka adı, logo ve görseller şirkete aittir.
