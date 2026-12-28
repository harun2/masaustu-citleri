# Sürüm Geçmişi ve Versiyonlama Kuralı — Masaüstü Çitleri

**Mevcut Sürüm:** `1.8.1`

## Versiyonlama Kuralı (Sonraki Güncellemeler İçin)
- Her yeni güncellemede sürüm numarası otomatik olarak artırılır:
  - **Hata düzeltmesi / ince ayar:** Yama sürümü artırılır (`1.4.1` → `1.4.2`).
  - **Yeni özellik:** Minör sürüm artırılır (`1.4.1` → `1.5.0`).
- Sürüm güncellenirken senkron tutulacak dosyalar:
  1. `main.py` → `APP_VERSION`
  2. `installer.iss` → `#define AppVersion`
  3. `CHANGELOG.md` → Mevcut sürüm ve yeni madde
  4. `README.md` → Sürüm rozeti ve indirme bağlantısı
  *(Not: `build.py`, sürüm numarasını `main.py` içindeki `APP_VERSION` değişkeninden otomatik okur ve `.exe` dosya özelliklerine gömer. GitHub yayınında yalnızca `README.md`, `CHANGELOG.md`, `docs/` ve `MasaustuCitleri-Setup-v*.exe` yüklenir; kaynak kod yüklenmez.)*

---

## Sürüm Geçmişi

### v1.8.1
**Türkçe:**
- **Çit İçi Terminal/Kısayol Başlatma Düzeltmesi:** Çit içindeki kısayol ve uygulamalar artık doğrudan Windows Explorer (`explorer.exe`) kabuk bağlamı ve doğru çalışma diziniyle başlatılır; PyInstaller/Python ortam değişkenlerinin alt süreçlere sızması nedeniyle terminal uygulamalarının açılmama sorunu giderildi.
- Explorer COM erişilemediğinde devreye giren temiz ortamlı (`cwd` destekli) yedek başlatma mekanizması eklendi.

**English:**
- **Fixed Launching Terminal Apps & Shortcuts Inside Fences:** Items opened from inside a fence now launch through the Windows Explorer (`explorer.exe`) shell context with the proper working directory, preventing inherited PyInstaller/Python environment variables from breaking terminal apps.
- Added a clean-environment fallback launcher with explicit `cwd` support if Explorer COM is unavailable.

### v1.8.0
**Türkçe:**
- **12 Dil Desteği:** Türkçe, İngilizce, Arapça, Rusça, İspanyolca, Endonezce, Azerice, Felemenkçe, Fransızca, Portekizce, Japonca ve Urduca.
- **Bayrak Simgeli Canlı Değişim & RTL:** Sistem tepsisinden yeniden başlatmadan anlık dil değişimi (Explorer sağ tık dahil); Arapça ve Urduca için RTL düzeni.
- **Kurulum Dili (Setup):** Inno Setup sihirbazında 12 dil seçimi ve ilk açılışta otomatik aktarım.

**English:**
- **12 Languages:** TR, EN, AR, RU, ES, ID, AZ, NL, FR, PT, JA, UR.
- **Flag Switcher & RTL:** Live tray language menu (updates Explorer menus too) with RTL support for Arabic & Urdu.
- **Multi-language Setup:** Language picker during install, applied automatically on first launch.

### v1.7.0
- **Çit İçi Boş Alan Sağ Tık "Sıralama Ölçütü" Menüsü:** Çit içinde boş alana sağ tıklandığında Windows Explorer benzeri **Sıralama ölçütü** (*Ad, Boyut, Öğe türü, Değiştirme tarihi, Eklenme tarihi, Manuel*), **Artan / Azalan** yön seçimi, **Yenile** ve **Dosya Ekle...** menüsü eklendi.
- İsim sıralamasında doğal sayısal sıralama (`dosya2` < `dosya10`) desteği eklendi ve başlık çubuğu sıralama menüsü ile birebir senkronize edildi.

### v1.6.1
- **Açılışta Fare Takılması (Lag) Düzeltmesi:** Masaüstü çift tıklama kancası (`WH_MOUSE_LL`) ana arayüz thread'inden ayrılıp kendi hafif arka plan mesaj döngüsü thread'ine taşındı; böylece açılış ve yoğun ikon yükleme anlarında fare imleci artık kesinlikle takılmaz.
- `.lnk` kısayol hedef çözümlemesi ve ilk ikon grupları tembel (asenkron kademeli) yüklemeye alınarak başlangıç akıcılığı artırıldı.

### v1.6.0
- **Çit İçi Simge Yeniden Adlandırma (Sağ Tık & F2):** Çit içindeki dosya, klasör ve kısayolları sağ tık menüsündeki *"Yeniden Adlandır"* seçeneğiyle veya seçili simgede `F2` tuşuna basarak doğrudan çit içinde yeniden adlandırma desteği eklendi.
- Kısayolların (`.lnk`) uzantısı otomatik korunur; geçersiz Windows karakterleri ve isim çakışmaları güvenli şekilde engellenir; manuel simge sırası korunur.

### v1.5.2
- **Win + D ve Sağ Alt Köşe (Aero Peek / Masaüstünü Göster) Koruması:** Çit pencerelerine `DWMWA_EXCLUDED_FROM_PEEK` özniteliği eklendi; fare sağ alt köşeye götürüldüğünde (Aero Peek) çitler artık kaybolmaz.
- `Win + D` ve görev çubuğu sağ alt köşe tıklaması (`Shell_TrayWnd` + `EVENT_SYSTEM_MINIMIZESTART`) sırasında topmost pencereleri atlayan gelişmiş Z-sırası konumlandırması ile çitlerin masaüstü üzerinde görünür kalması sağlandı.

### v1.5.1
- **Temiz 2 Satır Simge İsimleri & Tıklanınca Tam İsim:** Çit içindeki uzun isimli simgelerin 3. satırda yarım kesilmesi giderildi. Simgeler normal durumda en fazla 2 satır (`...` kısaltmalı) olarak görünür; uzun isimli bir simgeye tıklandığında tam dosya adı otomatik olarak tam görünümde açılır.

### v1.5.0
- **Çit Altına Masaüstü Simgesi Gelmemesi:** Masaüstüne yeni dosya veya klasör kaydedildiğinde, ya da çit taşınıp boyutlandırıldığında çitlerin altına düşen masaüstü simgeleri otomatik olarak en yakın boş masaüstü alanına taşınır.
- **Otomatik GitHub Güncelleme Bildirimi:** Uygulama yeni bir sürüm yayınlandığında arka planda GitHub Releases üzerinden denetim yapar, sistem tepsisinden bildirim gösterir ve tek tıkla indirme imkânı sunar. Sistem tepsisi menüsüne **"Güncellemeleri Denetle"** seçeneği eklendi.
- **Klasör İçi Çift Tıklama Koruması:** Windows Explorer klasör pencerelerinde (`CabinetWClass`) işlem yaparken çift tıklandığında masaüstü çitlerinin yanlışlıkla gizlenmesi sorunu giderildi; Quick Hide artık yalnızca gerçek masaüstü ön plandayken ve boş alana çift tıklandığında tetiklenir.
- **Kenar Boyutlandırma İmleç Düzeltmesi:** Çit çerçevesinin kenarından çitin içine geçildiğinde çift yönlü genişletme ok imlecinin takılı kalması hatası giderildi.

### v1.4.2
- **Bu Bilgisayar, Geri Dönüşüm Kutusu, Ağ, Denetim Masası** gibi sistem simgeleri çite gönderildiğinde masaüstündeki orijinalleri otomatik olarak gizlenir (`HideDesktopIcons`) ve masaüstü yenilenir.
- Bu simgeler çitten masaüstüne geri gönderildiğinde veya *Tüm Simgeleri Geri Yükle* çalıştırıldığında orijinalleri masaüstünde otomatik olarak geri görünür hale gelir.

### v1.4.1
- `Folder` ve doğrudan `CLSID` (`Bu Bilgisayar`, `Geri Dönüşüm Kutusu`) sağ tık menüleri eklendi.
- Sağ tık alt menüsüne **"+ Yeni Çit Oluştur ve Gönder"** seçeneği eklendi (çoklu seçimde hepsi aynı yeni çitte toplanır).

### v1.4.0
- Proje geneline sürüm numarası (`1.4.0`), sistem tepsisi **Hakkında** penceresi ve Windows `.exe` / Setup dosya sürüm bilgisi eklendi.
- Sanal sistem simgeleri (`Bu Bilgisayar`, `Geri Dönüşüm Kutusu`, `Ağ`, `Denetim Masası`, `Kullanıcı Dosyaları`) ve disk sürücüleri (`C:\`, `D:\`) için otomatik `.lnk` kısayol oluşturma desteği eklendi.
- Her çit için ayrı **Renk** seçimi (7 hazır cam tonu + özel renk seçici + otomatik yazı kontrastı) ve canlı önizlemeli **Saydamlık** kaydırıcısı ile tepsiden toplu saydamlık ayarı eklendi.

### v1.3.0
- Çit içinden `Del` tuşu ve sağ tık ile onaylı öğe silme (Vault'tan kaldırıp Geri Dönüşüm Kutusu'na taşıma) eklendi.
- Explorer sağ tık menüleri eklendi: **Masaüstü Çitine Gönder** ve boş alandan **Masaüstü Çitleri ile Düzenle** (Dokümanlar, Görseller, Müzikler, Videolar, Programlar, Arşivler).

### v1.2.0
- Çit içinde sürükle-bırak ile **manuel simge sıralama** eklendi.
- Resim dosyaları için orantılı, çerçeveli **küçük resim (thumbnail)** önizleme desteği eklendi.
- Masaüstüne geri taşınan `.lnk` kısayolları için `SHChangeNotify` ikon önbelleği yenileme eklendi.

### v1.1.0
- `QListView` yer tutucu ikon ve ızgara boyutu düzeltildi (simgelerin yarım görünmesi ve 2. satır kesilmesi giderildi).
- `Win + D` / "Masaüstünü Göster" koruması `place_above_desktop` ve `GWLP_HWNDPARENT` ile masaüstü penceresinin hemen üstünde kalacak şekilde düzeltildi.
- Inno Setup (`installer.iss`) kurulum/kaldırma sırasında çalışan uygulamayı otomatik kapatacak şekilde güncellendi.

### v1.0.0
- İlk tam sürüm: yarı saydam çitler, Klasör Portalları, yapışkan hizalama (snapping), akıllı kurallar, hızlı arama, `Quick Hide`, çoklu monitör koruması, `.zip` yedekleme/geri yükleme ve tek `.exe` derlemesi.
