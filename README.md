# Avukatlık Web Sitesi

Kuzeniniz için modern ve profesyonel bir avukatlık web sitesi.

## Özellikler

- ✅ Modern ve responsive tasarım
- ✅ Kuzeninizin fotoğrafı saydam arka plan olarak
- ✅ Eğitim hayatı ve deneyimler sayfası
- ✅ Hizmet alanları
- ✅ İletişim formu
- ✅ Mobil uyumlu
- ✅ SEO dostu

## Kurulum

1. **Fotoğraf Ekleme:**
   - Kuzeninizin fotoğrafını `avukat-foto.jpg` adıyla klasöre ekleyin
   - Fotoğraf boyutu: En az 1920x1080px önerilir
   - Format: JPG, PNG veya WebP

2. **Kişiselleştirme:**
   - `index.html` dosyasında `[İsim]` yerine kuzeninizin adını yazın
   - `[X]` yerine deneyim yılını yazın
   - `[Üniversite adı]` yerine üniversite adını yazın
   - İletişim bilgilerini güncelleyin

3. **Saydamlık Ayarı:**
   - `styles.css` dosyasında `opacity: 0.1;` değerini değiştirin
   - 0.1 = %10 görünürlük
   - 0.2 = %20 görünürlük
   - 0.05 = %5 görünürlük

## Dosya Yapısı

```
avukatlık-web/
├── index.html          # Ana sayfa
├── hakkimda.html       # Hakkımda sayfası
├── hizmetler.html      # Hizmetler sayfası (oluşturulacak)
├── iletisim.html       # İletişim sayfası (oluşturulacak)
├── styles.css          # CSS stilleri
├── script.js           # JavaScript
├── avukat-foto.jpg     # Kuzeninizin fotoğrafı
└── README.md           # Bu dosya
```

## Kullanım

1. Dosyaları web sunucusuna yükleyin
2. Veya yerel olarak `index.html` dosyasını tarayıcıda açın

## Özelleştirme

### Renk Değiştirme
`styles.css` dosyasında şu renkleri değiştirebilirsiniz:
- Ana renk: `#667eea`
- İkincil renk: `#764ba2`
- Metin rengi: `#2c3e50`

### Fotoğraf Saydamlığı
```css
body::before {
    opacity: 0.1; /* Bu değeri değiştirin */
}
```

### İçerik Güncelleme
- Tüm HTML dosyalarında `[İsim]` yerine gerçek ismi yazın
- Deneyim yıllarını güncelleyin
- Eğitim bilgilerini düzenleyin
- İletişim bilgilerini ekleyin

## Teknik Detaylar

- **HTML5** - Modern semantik yapı
- **CSS3** - Flexbox ve Grid layout
- **JavaScript** - Mobil menü ve animasyonlar
- **Font Awesome** - İkonlar
- **Google Fonts** - Inter font ailesi

## Responsive Tasarım

- Mobil cihazlar için optimize edilmiş
- Tablet ve desktop uyumlu
- Hamburger menü (mobil)
- Esnek grid sistemi

## SEO Optimizasyonu

- Meta description etiketleri
- Semantic HTML yapısı
- Alt etiketleri (fotoğraflar için)
- Sayfa başlıkları optimize edilmiş

## İletişim

Herhangi bir sorunuz için iletişime geçebilirsiniz.

---

**Not:** Bu web sitesi statik HTML/CSS/JavaScript kullanılarak oluşturulmuştur. Backend gerektirmez.

