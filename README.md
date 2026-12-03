![ornekgorsel](image/image.png)

# 🎓 Takdir Teşekkür Hesaplayıcı

Lise öğrencilerinin ders notlarından ağırlıklı dönem ortalamasını hesaplamasını sağlayan, HTML, CSS ve JavaScript ile geliştirilmiş bir web uygulamasıdır. Seçilen sınıf ve bölüme göre dersleri listeler; girilen notlara göre ders ortalamalarını ve genel ortalamayı hesaplar.

> Uygulamanın belge ve sınıf geçme mesajları yalnızca genel ortalama eşiklerine dayanır. Devamsızlık, başarısız dersler ve diğer koşullar değerlendirilmez; sonuçlar resmî belge veya sınıf geçme kararı değildir.

## ✨ Özellikler

- 9, 10, 11 ve 12. sınıf seçimi.
- Dört farklı bölüm için tanımlı ders listeleri.
- Her ders için iki yazılı ve iki performans notu girişi.
- Seçilen derslere uygulamalı sınav ve proje notu ekleme.
- Notlar değiştikçe ders ortalamalarını güncelleme.
- Ders saatlerine göre ağırlıklı genel ortalama hesaplama.
- Ders saatlerini 1–10 arasında değiştirme.
- Doğrudan ortalama girerek dört temel not alanını otomatik doldurma.
- Mobil ekranlar için uyarlanmış tasarım.
- Canvas tabanlı kar yağışı animasyonu.

## 🏫 Desteklenen Bölümler

| Bölüm | Sınıflar |
| --- | --- |
| Bilişim Teknolojileri | 9, 10, 11, 12 |
| Elektrik-Elektronik | 9, 10, 11, 12 |
| Kimya Teknolojileri | 9, 10, 11, 12 |
| Makine ve Tasarım Teknolojileri | 9, 10, 11, 12 |

Dersler ve varsayılan haftalık ders saatleri kod içerisinde tanımlıdır. Kullanımdan önce okulunuzun ders programıyla karşılaştırmanız önerilir.

## 🛠️ Kullanılan Teknolojiler

- **HTML:** Sayfa yapısı ve not giriş alanları.
- **CSS:** Görsel tasarım, geçişler ve mobil uyumluluk.
- **JavaScript:** Derslerin oluşturulması ve hesaplamalar.
- **Canvas API:** Kar yağışı animasyonu.

Uygulamanın hesaplama işlevleri için sunucu, veritabanı veya paket kurulumu gerekmez. Sayfada ayrıca Google Analytics betikleri bulunur.

## 🚀 Çalıştırma

1. Projeyi bilgisayarınıza indirin.
2. `index.html` dosyasını modern bir web tarayıcısıyla açın.
3. Sınıfınızı ve bölümünüzü seçerek hesaplamaya başlayın.

HTML, uygulamaya ait CSS ve hesaplama kodları `index.html` içerisinde yer alır.

## 📝 Kullanım

1. **Sınıfınızı seçin.**
2. **Bölümünüzü seçin.**
3. Derslerin yazılı ve performans notlarını **0–100** aralığında girin.
4. Ders saatlerini kontrol edin.
5. Varsa uygulamalı sınav ve proje notu için ilgili dersi seçip notunuzu girin.
6. **Genel Hesapla** düğmesine basın.

**Ort. Gir** alanına bir değer girildiğinde ilgili dersin iki yazılı ve iki performans notu bu değerle doldurulur. O derse uygulamalı sınav veya proje notu da eklenmişse ders ortalaması bunlarla birlikte yeniden hesaplanır.

**Home** düğmesi sayfayı yenileyerek başlangıç ekranına döndürür. Girilen notlar kalıcı olarak saklanmaz.

## 🧮 Hesaplama Mantığı

### Ders Ortalaması

Bir derse girilen geçerli sayısal notların aritmetik ortalaması alınır. Boş not alanları hesaba katılmaz. Seçilen derse ait uygulamalı sınav ve proje notları da eşit ağırlıkla eklenir.

```text
Ders ortalaması = Girilen notların toplamı / Girilen not sayısı
```

### Genel Ortalama

Ders ortalamaları, seçilen haftalık ders saatleriyle ağırlıklandırılır. Ortalaması bulunmayan dersler toplam ağırlığa dahil edilmez.

```text
Genel ortalama = Σ(Ders ortalaması × Ders saati) / Σ(Ders saati)
```

### Uygulamanın Gösterdiği Sonuçlar

| Genel ortalama | Gösterilen mesaj |
| --- | --- |
| 85 ve üzeri | Takdir Belgesi |
| 70 ve üzeri, 85’ten düşük | Teşekkür Belgesi |
| 50 ve üzeri, 70’ten düşük | Sınıfı geçtiniz |
| 50’den düşük | Sınıfta kaldınız |

Bu tablo mevcut kodun davranışını açıklar.

## 📌 Mevcut Sınırlamalar

- Eksik ders notlarıyla hesaplama yapılabildiğinden sonuç, tüm derslerin dönem ortalamasını yansıtmayabilir.
- Ders listeleri otomatik güncellenmez; kod içinden düzenlenmelidir.
- Bazı 12. sınıf programlarında 11 saatlik ders tanımlansa da ders saati seçicisi en fazla 10 değerini destekler. Bu dersler için seçeneklerin genişletilmesi gerekir.
- 11. sınıf Makine programı Bilişim programıyla aynı ders listesini içerir; 11. sınıf Kimya programında İngilizce iki kez tanımlanmıştır.
- Girilen notlar sayfa yenilendiğinde kaybolur.

## 👤 Geliştirici

Ensar Demircan