# 🏥 Hastane Randevu Sistemi

Bu proje, hastane süreçlerini dijitalleştirmek amacıyla Nesne Yönelimli Programlama (OOP) prensipleri kullanılarak 
Python ile geliştirilmiş bir randevu ve yönetim sistemidir. Sistem; **Personel**, **Doktor** ve **Hasta** olmak üzere
üç farklı kullanıcı rolü üzerinden hastane iş akışlarını simüle eder. Veriler `.txt` dosyaları üzerinde tutularak kalıcılık sağlanmıştır.

## 🚀 Temel Özellikler

* **Çoklu Kullanıcı Rolleri:** Hasta, Doktor ve Personel için ayrı giriş ekranları ve yetkilendirmeler.
* **Personel Modülü:** Sisteme yeni doktor ekleme ve hastalar tarafından oluşturulan randevuları onaylama/reddetme.
* **Hasta Modülü:** Sisteme kayıt olma, uygun doktorlardan randevu talep etme, aktif randevuları görüntüleme ve iptal etme.
* **Doktor Modülü:** Onaylanmış randevuları görüntüleme, muayene sonrası hastalar için rapor yazma ve randevuyu pasife çekme.
* **Veri Kalıcılığı:** Tüm kullanıcı, randevu ve rapor bilgileri `txtler` klasörü altındaki dosyalarda güvenle saklanır.

## 📂 Proje Yapısı

| Klasör / Dosya | Açıklama |
| :--- | :--- |
| `main.py` | Uygulamanın başlatıldığı ana dosya. |
| `/base_classes/` | Temel sınıfların (Base classes) bulunduğu dizin. |
| `/sub_classes/` | `Hasta`, `Doktor`, `Personel` ve `HastaneSistemi` sınıflarını içeren dizin. |
| `/txtler/` | Veritabanı işlevi gören ve bilgileri saklayan metin dosyaları. |

## 🛠️ Kurulum ve Çalıştırma

Projeyi kendi bilgisayarınızda test etmek için aşağıdaki adımları izleyebilirsiniz:

1. Bu depoyu bilgisayarınıza klonlayın veya `.zip` olarak indirin.
2. Terminal veya komut satırından projenin bulunduğu dizine gidin.
3. Uygulamayı başlatmak için aşağıdaki komutu çalıştırın:
   ```bash
   python main.py

🔑 Sistemi hızlıca test edebilmeniz için halihazırda sisteme kayıtlı olan örnek giriş bilgileri aşağıdadır:

Kullanıcı Rolü     Giriş ID / TC      Şifre
Personel           1980                16
Doktor             111                bariş1
Hasta              12345678900        ekremm34

📋 Örnek Test Senaryosu

Sistemin tüm işlevlerini sırasıyla test etmek için şu akışı izleyebilirsiniz:

Personel Girişi: 1980 ID ve 16 şifresi ile sisteme girip yeni bir doktor kaydı oluşturun.

Hasta Girişi: Ana menüye dönüp test hastası (TC: 12345678900) ile giriş yapın veya yeni hasta kaydı açın.

Randevu Talebi: Hasta menüsünden yeni bir randevu talep edin.

Randevu Onayı: Ana menüden tekrar Personel ekranına dönün, "Bekleyen Randevuları Görüntüle" seçeneği ile hastanın talebini onaylayın.

Doktor Muayenesi: Kayıtlı test doktoru (ID: 111) veya ilk adımda açtığınız doktor hesabıyla giriş yapın.

Raporlama: Randevuları görüntüleyin, hasta için rapor yazın ve randevuyu tamamlayarak pasif duruma getirin. Sonrasında hasta TC'si ile raporların sisteme işlenip işlenmediğini kontrol edebilirsiniz.

