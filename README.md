# 📱 Flutter Mini Katalog Uygulaması

Bu proje, mobil uygulama geliştirme eğitimi kapsamında hazırlanan, temel Flutter bileşenlerini ve navigasyon yapılarını içeren bir katalog uygulamasıdır.

## 👤 Hazırlayan
**İsim Soyisim:** Ebru ÖRDEK ALTUNER  
**Bölüm:** Bilgisayar Programcılığı / Endüstri Mühendisi

## 🚀 Proje Özellikleri
Uygulama, modern bir e-ticaret arayüzü standartlarına uygun olarak aşağıdaki teknik özellikleri barındırmaktadır:

- **GridView Mimarisi:** Ana sayfada ürünlerin yan yana ikili kartlar şeklinde listelenmesi.
- **Dinamik Navigasyon:** Ürün kartlarına tıklandığında `Navigator.push` ile detay sayfasına geçiş.
- **Veri Aktarımı (Route Arguments):** Seçilen ürüne ait bilgilerin (isim, fiyat, açıklama) detay sayfasına taşınması.
- **Kullanıcı Etkileşimi:** "Add to Cart" butonu ile tetiklenen `SnackBar` bildirimleri.
- **Modern UI:** Material 3 standartlarında, banner ve kart tasarımlı arayüz.

## 🛠️ Teknik Gözlemler ve Notlar
Geliştirme sürecinde emülatör üzerinde yapılan testlerde, harici ağlardan çekilen bazı görsel kaynaklarında (`NetworkImage`) HTTP 404 hataları gözlemlenmiştir. 
- Kod mimarisi görselleri render edecek şekilde eksiksiz kurulmuştur.
- Hata yönetimini test etmek adına `errorBuilder` yapıları entegre edilmiştir.
- Üst banner görselinin başarılı şekilde yüklenmesi, uygulamanın ağ erişiminin çalıştığını doğrulamaktadır.

## 📸 Ekran Görüntüleri
<img width="514" height="1171" alt="image" src="https://github.com/user-attachments/assets/9d01c8a8-f78a-4ebd-b0ed-c2fa4547d0a9" />
<img width="526" height="1063" alt="Ekran görüntüsü 2026-03-11 225816" src="https://github.com/user-attachments/assets/418293a1-7b82-4a41-a18e-689ba85d3acc" />


## 📦 Kurulum
Projeyi yerelinizde çalıştırmak için:
1. Depoyu klonlayın: `git clone [REPO_URL]`
2. Bağımlılıkları yükleyin: `flutter pub get`
3. Uygulamayı başlatın: `flutter run`
