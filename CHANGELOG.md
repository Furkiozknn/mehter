# Değişiklik günlüğü

## v2.2 · Aralık 2026

- **Pratik Modu düzeltmesi:** oyun sırasında HUD'daki «Pratik» düğmesi veya Duraklat → Ayarlar üzerinden Pratik Modu açıp kapatmak artık aktif şarkıyı anında etkiler; şarkı içinde bir kez bile açıldıysa rekor ve rozet kilidi korunur.
- **Kontroller ve menüler:** `Esc` artık Şarkı Seçimi, Kalibrasyon ve Ana Menüden açılan Ayarlar ekranlarını da kapatır; şarkı kartlarındaki ön dinleme düğmesi ikinci tıkta durdurur; Duraklat → Ana Menü dönüşünde ses bağlamı askıda kalmaz.
- **Dokunmatik ve ritim geri bildirimi:** şerit dokunuşlarına pointer capture eklendi, uzun zurna notalarında aktif parlaklık basılı tutulduğu sürece korunur, duraklatmada bırakılan zurna notası devamda kilitli kalmaz; «İyi» vuruşlarda anlık erken/geç ipucu ve Kolay modda 2 şerit bilgisi eklendi.
- **Kalibrasyon ve erişilebilirlik:** ses kapalı/kısıkken kalibrasyonda uyarı gösterilir, aynı vuruşta çift basış filtrelenir; Erişilebilirlik panelindeki sekme oto-duraklatma ve yazı boyutu ölçeği (`--arena-text-scale`) oyuna bağlandı; mobil çentik/alt çubuk için `safe-area-inset` eklendi; eksik TR/EN metinleri tamamlandı.
- **Kararlılık ve performans:** Günün Marşı artık «Son marşların» geçmişine yazılır; Düşük kalite seçiliyse post-processing (bloom/composer) kapatılır; chibi görselleri yüklüyken gizli 3D bando/kalabalık matris güncellemeleri ve gereksiz GLB indirmesi atlanır; kaldırım taşı yüklenince alttaki mozaik mesh/doku serbest bırakılır; HUD yalnızca değer değiştiğinde DOM günceller; `localStorage` derece değerleri güvenli beyaz listeyle işlenir.

## v2.1 · Kasım 2026

- **Yenilikler penceresi:** ana menüde sürüm etiketi (v2.1 · Kasım 2026); tıklayınca bu güncellemenin maddeleri açılır (Türkçe ve İngilizce). `Esc` ile kapanır.
- **Son marşların:** bitirdiğin son 8 marşın (şarkı, zorluk, derece, skor, tarih) yerelde, `arena.mehter.history` anahtarında tutulur ve Yenilikler penceresinde listelenir. Mevcut kayıt anahtarlarına (`arena.mehter.settings`, `.best`, `.best.easy`) dokunulmadı; bot ve `?auto` koşuları geçmişe yazmaz.
- **Tam kombo:** hiç kaçırmadan ve kopmadan biten marş sonuç ekranında «TAM KOMBO» mührü alır ve yeni bir pasaport rozeti (`mehter-fc`) kazandırır. Ruh tükenmez açıkken rozet verilmez.
- **Düzeltme:** ana menü altındaki bağlantı GitHub profiline gidiyordu; artık «Diğer oyunlar» adıyla oyunlar sayfasına gidiyor ve dokunmatik hedefi büyütüldü (17 px yüksekti).
- **Sayfa:** `<title>`, açıklama, Open Graph ve Twitter kartı Türkçeleştirildi (sayfa dili `tr` iken İngilizce kalmıştı); `canonical`, `og:locale`, `theme-color` ve satır içi favicon eklendi; Türkçe 404 sayfası eklendi.
- **Test:** `test/duman.mjs` duman testi eklendi (sayfa açılışı, konsol hatası, oyun başlangıcı, duraklatma, Yenilikler, telefonda taşma, bot koşusu).

## v2.0 · Ekim 2026

Alacakaranlık meydanı, kızıl-altın-koyu yeşil yeniden tasarım; ayrıntı için README.
