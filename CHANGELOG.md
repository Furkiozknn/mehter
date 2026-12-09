# Değişiklik günlüğü

## v2.4 · Aralık 2026 (Cilalama turu)

- **Devam geri sayımı:** duraklatmadan «Devam» denince şarkı BPM'ine bağlı 3-2-1 sayımı gösterilir; sayım boyunca şarkı saati donuk kalır ve tuşlar nota yargılamaz, böylece geri dönüşte haksız kombo kaybı olmaz. Sayım sırasında `Esc`/`P` ya da sekme değişimi tekrar duraklatır. Ayarlar → «Devam geri sayımı» ile kapatılır (`arena.mehter.cd`); bot/`?auto` koşularında ve şarkının ilk saniyelerinde çıkmaz; azaltılmış harekette animasyonsuz, yüksek karşıtlıkta yüksek kontrastlıdır.
- **Sonuç ekranında «bir sonraki hedef»:** bir üst derece için gereken ek doğruluk yüzdesi (ya da S'te tam kombo için kalan kaçırma sayısı) ve en çok kaçırılan şerit tek satırda gösterilir. Yalnızca gösterimdir; puanlama ve derece eşikleri değişmedi.
- **Şarkı kartında zorluk başına derece:** her kartta Kolay/Normal/Zor için en iyi derece rozeti; oynanmamış zorluklar soluk ve kesikli çerçeveli. Mevcut rekor anahtarları yalnızca okunur.
- **Metinler:** tüm yeni metinler TR ve EN eklendi; sürüm v2.4.

## v2.3 · Aralık 2026 (Oynanış turu)

- **İlk dakika rehberi:** yeni oyuncuya ilk 12 isabete kadar yaklaşan notanın şeridi ve tuşu (dokunmatikte «bu şeride dokun»), ilk 3 zurna notasında «basılı tut» ipucu gösterilir. Yerelde `arena.mehter.tut` anahtarında tutulur; Ayarlar → «İpuçlarını sıfırla» ile yeniden açılır. Bot, `?auto` ve kayıtsız (`?nosave`) koşularda görünmez; yüksek karşıtlık ve azaltılmış hareket ayarlarına uyar.
- **Hızlı yeniden başlatma:** duraklatma ve sonuç ekranında `R`; oyun sırasında kazara basışa karşı 1,5 sn içinde iki kez `R`. Şeride atanmış bir tuş `R` ise o tuş şerit tuşu olarak kalır. Duraklatma ve sonuç ekranında ipucu yazısı eklendi.
- **Hedefler ve kariyer:** 9 kalıcı hedef (bir marşı bitir, S derecesi, 50 ve 100 kombo, tam kombo, dört katman, Zor’da bitir, 6 marşın hepsini bitir, 1000 isabet); tamamlanınca bildirim, ilerleme Yenilikler penceresindeki «Hedeflerin» bölümünde. Yerelde `arena.mehter.career` anahtarında tutulur; Ruh tükenmez açıkken yalnızca marş ve isabet sayacı artar, hedef ilerlemesi yazılmaz. Mevcut kayıt anahtarlarına dokunulmadı; puanlama, denge ve bulmaca üretimi değişmedi.
- **Metinler:** tüm yeni metinler TR ve EN eklendi; sürüm v2.3.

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
