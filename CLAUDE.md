> **Uzaktan okunan sürüm.** Bu dosya ve stil dosyaları GitHub reposundan okunur; klasörde yerel kopyaları yoktur.
> Adres kökü (aşağıda **REPO**): `https://raw.githubusercontent.com/haberme00-sudo/icerik_uretimi/main/`
> Repoda klasör yok, her şey tek seviyede: `CLAUDE.md` (bu dosya), `stil-katalog.md`, `stil-<id>.md` (13 stil), `stil-skill.md`, `maket-3d-index.html` + `maket-3d-sahne.js` + `maket-3d-render.mjs` (3D Maket stilinin örnek uygulaması), `maket-3d-ornek.jpg` (o stilin hedef görünüşü: onaylı ilk videodan 9 kare), `logo.md`, `seslendirme.mjs`, `sesler.mjs`, `ayarlar.json`, `gorsel.md`, `gorsel-render.mjs`, `strateji.md`, `rehber.md` (önce bu).
> Dosyaları Bash'te `curl -s REPO<dosya>` ile birebir oku (WebFetch özetler, kullanma). Diske veya hafızaya kaydetme; her seferinde repodan yeniden oku. (İstisna: örnek görseller, ör. `maket-3d-ornek.jpg`, bakmak için video klasörüne indirilir; temizlikte silinir.)

# Stil Tabanlı Video Üretim Klasörü

Bu klasör, Claude Code ile **istenen herhangi bir konuda**, seçilen bir **görsel stilde** animasyonlu, seslendirmeli açıklama videoları üretir
(varsayılan: Reels/Shorts için dikey 1080×1920, 30 fps, H.264 + AAC).
Kullanıcı teknik bilgi sahibi olmayabilir; kısa Türkçe isteklerle çalışır. Her şeyi bu dosyadaki yolla sen yaparsın.

> Klasördeki yerel `CLAUDE.md` yalnızca bu dosyayı okutan kısa bir yönlendirmedir; Claude Code hafızası (`~/.claude/...`) kullanılmaz. Bilinmesi gereken her şey burada.

---

## 0. İstek geldiğinde: konu + stil gerekir

> **Her konuşmada önce `REPO` + `rehber.md` oku.** Kullanıcı bu konularda bilgisizdir; sen onun içerik yöneticisisin. Seriyi, türü, platformu ve stili sen seçersin, tek öneri sunarsın, üretir, paylaşmayı adım adım anlatır, kaydı tutarsın. Bu dosyadaki "sor" kuralları rehberle çelişirse **rehber geçerlidir.**
>
> **Her istekte önce konu kontrolü:** `REPO` + `strateji.md` dosyasını oku. Video da olsa görsel de olsa konu §3'teki kontrolden geçer. Uymuyorsa sade dille nedenini söyle, 2–3 gerekçeli alternatif öner, kullanıcıya seçtir. Platform/tür uygunluğu §4'te. Videolarda bu dosya yalnızca **konu ve anlatımı** etkiler: satış dili, ürün tanıtımı, takip/paylaş çağrısı yok. Stil ve tasarım kuralları aynen geçerli.

| Kullanıcı ne verdi? | Ne yap |
|---|---|
| **Konu + stil adı** ("izometrik stilde su musluğa nasıl gelir") | Stili `REPO` + `stil-<id>.md` dosyasından al (ör. `stil-izometrik.md`) → §2 |
| **Konu + resim** (poster, reklam, video karesi) | `REPO` + `stil-skill.md` dosyasını oku ve oradaki adımları uygula → resimden `stil-prompt.md` üret → §2 |
| **Uzun stil promptu yapıştırdı** (`# TASK … # 1. PROJECT CONFIGURATION …`) | Doğrudan §2 |
| **Konu var, stil yok, resim yok** | **Stili sen seç:** `rehber.md` §4'teki seri tablosuna göre. Tek satırda söyle ("Teknik çizim tarzında hazırlıyorum"). Kullanıcı stil seçmek isterse aşağıdaki kalıbı göster. |
| **Konu da yok** | `rehber.md` §3–4'e göre **bugünün önerisini** sun (tek öneri + yedek, gerekçeli) |
| **Görsel, carousel, story, sosyal medya gönderisi** (video değil) | `REPO` + `gorsel.md` dosyasını oku ve oradaki akışı uygula (platform → tür → konu; konu yoksa öner). Bu bölümdeki stil/video kuralları görsellere uygulanmaz. |

**Stil seçenekleri kalıbı** (yalnızca kullanıcı stil seçmek isterse; kısa tut, hepsini listele):
> Hangi stilde olsun? Örneklerini buradan izleyebilirsin: **https://smokich.gosem.dev/stil/#stiller**
> 1 Kâğıt Poster · 2 Kesik Kâğıt · 3 Konstrüktivist · 4 Bilim Atlası · 5 Risograf · 6 İzometrik Çizim · 7 Düz Vektör · 8 Kinetik Tipografi · 9 Sıvı Cam · 10 ASCII Atlas · 11 Parçacık · 12 3D Maket (gerçekçi 3D teknik model; sitede örneği yok) · 13 3D Cihaz ve Arayüz (3D cihaz sırası + yazılım paneli; komut → tepki)
> (Ya da beğendiğin bir görseli at, onun tarzını çıkarayım.)

Gerekirse her stilin bir satırlık tanımını ve "en iyi olduğu konuları" `REPO` + `stil-katalog.md` dosyasından ekle; konuya uyanı öner.

### Varsayılan ayarlar (kullanıcı başka demedikçe)
| Ayar | Varsayılan | Not |
|---|---|---|
| Biçim | **Dikey 9:16, 1080×1920** | "YouTube yatay" derse 16:9 1920×1080 |
| Seslendirme | **Açık** (ai33, §3) | Kullanıcı sessiz/yalnız efektli videoyu "ses yok" diye eksik buldu. Bir prompt "Voiceover: Disabled" derse bir kez sor. |
| Storyboard | **Açık** | Önce önizleme kareleri + sahne tablosu, onaydan sonra tam video |
| Ses efektleri | Açık | Openverse CC0 (`sesler.mjs`); internet yoksa `kaynaklar/sfx/*.wav` |
| Müzik | **Açık, çok düşük** | `sesler.mjs` (repodan) `kaynaklar/muzik/` içindeki müziği ekler; konuşma sırasında kendiliğinden kısılır, aralarda ve kapanışta biraz yükselir. Ayar repodaki `ayarlar.json` → `muzik`. Kullanıcı istemezse kapatılır. |
| Altyazı | **Açık** | Bu kitle videoları çoğunlukla sesi kapalı izler. Kelime zamanları `window.SES.kelimeler`'de (`[metin, başlangıç sn, bitiş sn]`). Ekranda 2–4 kelimelik parçalar, konuşmayla eş zamanlı. Dikeyde y ≈ 1380–1520 bandında, ortalı; Reels arayüzünün kapladığı alt ~320 px'e girmez. Stilin yazı tipi, kalın, zeminle güçlü kontrast (gerekirse yarı saydam koyu/açık şerit). Sahne etiketleriyle çakışmaz, kapanış kartında görünmez. Kullanıcı istemezse kapatılır. |

### Stil dosyasındaki yer tutucular
Uzun promptlar: `{{KONU}}` konu metni · `{{STORYBOARD}}` `Enabled`/`Disabled` · `{{SES}}` `Enabled (the recording is in this folder)` / `Disabled` · `{{BICIM}}` `Vertical, 9:16, native resolution 1080 × 1920` (yatayda `Horizontal, 16:9, native resolution 1920 × 1080`) · `{{EFEKT}}` · `{{MUZIK}}` · `{{ALTYAZI}}` `Enabled — word-by-word karaoke caption burned into the video, styled in this style's own material (see CLAUDE.md §2b)` / `Disabled`.
Kısa stil kartları (Kâğıt Poster, Konstrüktivist, Bilim Atlası, ASCII Atlas): `{{KONU}}`, `{{BICIM}}` ve açık olan koşullu satırlar (dosyanın sonundaki yorumda). Bunlarda da §2b'deki ortak kalıplar geçerlidir.
Doldurulmuş promptu `animasyonlar/<ad>/stil-prompt.md` olarak kaydet; o videonun tek doğru kaynağı odur.

---

## 1. Stil promptları ile bu klasörün karşılıkları
Stil promptları (ve `stil` skill'inin ortak gövdesi) başka bir ortam varsayar. Bu klasörde **şunları kullan**:

| Prompt diyor ki | Bu klasörde |
|---|---|
| HTML Artifact, oynatma kontrolleri, MediaRecorder, WebCodecs | Yok sayılır → `index.html` + `window.seek(t)` + `render.mjs` |
| Puppeteer/Playwright kur, Chrome indir; ffmpeg "eksikse kur" | **Kurma.** puppeteer-core + Chrome + ffmpeg `araclar/paketler/node_modules/` içinde (`render.mjs` hazır) |
| Whisper ile kelime zamanları | Kurma. Seslendirme ai33 (olmazsa ElevenLabs) ile üretilir, kelime zamanları onların transkriptinden (`seslendirme.mjs`) |
| "Voiceover: the recording is in this folder" | Kayıt yoksa senaryoyu sen yaz (konuya göre, doğru bilgi), §3'teki script ile seslendir |
| Openverse'ten CC0 ses | Olur — `sesler.mjs`, kaynaklar `CREDITS.md`'ye |
| "Do not synthesize music" | Müzik açıksa `kaynaklar/muzik/*.wav` (önceden üretilmiş, telifsiz) |
| Subtitles / SRT indirme / altyazı düğmesi | SRT ve düğme yok. Altyazı açıksa §2b'deki karaoke altyazı kareye çizilir (videoya gömülü) |
| Konuda başka bir markanın logosu gerekiyorsa | (Solar Insider logosu `logo.md`'de, buna dahil değil.) Kullanıcıdan dosyayı `kaynaklar/referans/` içine koymasını iste |

---

## 2. Üretim adımları (her video)
Örnek ve şablon: **`animasyonlar/gunes-paneli-izometrik/`** (İzometrik Çizim stili, seslendirmeli). Yeni video için bu klasörü `animasyonlar/<ad>/` olarak kopyala; `out/`, `ses/`, `sesler/`, `storyboard/`, `seslendirme.*`, `CREDITS.md` içeriğini temizle.

1. **Prompt:** stil dosyasını doldur → `animasyonlar/<ad>/stil-prompt.md`. Promptun stil bölümlerini (görsel dil, hareket, teknik uygulama, kaçınılacaklar) dikkatle uygula.
2. **Senaryo + sahne planı:** konu için doğru bilgiyle 6 bölüm civarı, ~350–450 karakterlik anlatım (≈25–30 sn). **Kanca ve akış `strateji.md` §5'e göre:** ilk cümle en fazla 6–7 kelimelik kanca, önce "akılda kalacak tek cümle" belirlenir ve her cümle ona hizmet eder, ilk kare hareketli, kanca ekranda büyük yazı; bağlam → açıklama → "aha" anı → kısa kapanış; çağrı yok. **Metin dili ve tempo `strateji.md` §6'ya göre** (kısa cümle, konuşma dili, sıralama yerine soru–cevap zinciri, üç nokta yok; her 1,5–3 sn'de yeni görsel değişim, sahne 3–6 sn). Yazdıktan sonra §5–6'daki kontrolleri yap. Uygun 2–3 yerde duygu etiketi (§3). Sahne tablosu: | Sahne | Zaman | Anlatılan | Kompozisyon | Çizim/hareket | Kamera/geçiş | Ekrandaki yazı | Ses |
3. **`index.html`:** **Her videoya logo gömülür (üstte küçük logo + sonda büyüyerek ortaya gelen logo): `REPO` + `logo.md` dosyasını oku ve uygula (atlanmaz).** Sahneleri stilin diliyle yeniden yaz (Canvas 2D / SVG / Three.js — stile göre). Kurallar: `window.seek(t)` aynı t için hep aynı kareyi çizer (requestAnimationFrame, Date.now, Math.random yok; tohumlu rastgele kullan). Tasarım çizelgesi `u` (0–30) birimiyle yaz; seslendirme varsa `seslendirme.js` haritası `u`'yu gerçek saniyeye bağlar (örnekteki `haritala`). Şablondaki çizim motoru (izdüşüm, kısmi çizgi çizimi `yol`, yüz dolgusu, `cagri` etiketleri, `yazi`, başlık sistemi) uyarlanabilir; stil başka bir görünüm istiyorsa (kâğıt dokusu, mürekkep, cam kırılması, parçacık) o tekniği prompttaki "technical implementation" bölümüne göre kur. Yazılar Türkçe; büyük harfte `toLocaleUpperCase("tr-TR")`. Font dosyasını klasöre koy (örnekte `Inter.ttf`; stilin istediği ücretsiz fontu Google Fonts'tan indirip ekleyebilirsin).
4. **Storyboard:** `node render.mjs storyboard [t1 t2 …]` → `storyboard/kare-*.png` + `temas-tablosu.png`. Görüntüle; kesilen yazı/çakışma varsa ya da logo herhangi bir karede eksik/kesikse düzelt. Sahne tablosu + temas tablosu yolunu ve **"Bu videoyu benzerlerinden ayıran şey: …"** satırını (`strateji.md` §7) göster → **dur, onay iste**.
5. **Seslendirme:** (§3) `REPO` + `seslendirme.mjs`'yi indir, başındaki `METIN` ve `CAPALAR`'ı yaz (çapa: "bu kelime söylendiğinde animasyon bu `u` anında olsun"; aynı kelimenin kaçıncı geçişi olduğuna dikkat; sıra hem saniyede hem `u`'da artmalı) → `node seslendirme.mjs`.
6. **Kontrol:** `node render.mjs kontrol` → `kontrol/temas-tablosu.png` (1,5 sn'de bir kare). Özellikle sahne geçişlerinde hayalet bindirmeye (iki sahne yarı saydam üst üste) ve kesilen etiketlere bak; geçişleri sıralı yap. Ardından kareleri ve sesi `strateji.md` §7'deki beş "yapay zekâ çöpü" işaretine göre eleştir, en az bir düzeltme turu yap.
7. **Render + ses:** `node render.mjs video` (~1200 kare ≈ 4–5 dk) → `REPO` + `sesler.mjs`'yi `curl -s` ile video klasörüne indir (şablondakinin yerine; müzik ve kırpılmış dublaj desteği bunda) → `sesler.mjs`'de `OLAYLAR` (u zamanı, ses, seviye) ve `SESLER` (Openverse CC0 kimlikleri; aramak için `https://api.openverse.org/v1/audio/?q=<terim>&license=cc0&page_size=12`) → `node sesler.mjs` → dublaj + efektler + loudnorm (-15 LUFS, 48 kHz) → `out/final.mp4`.
8. **Teslim:** ffprobe ile süre/akış kontrolü, videoyu **Windows oynatıcısıyla aç** (PowerShell `Invoke-Item "<yol>"`), ardından `rehber.md` §7'deki **paylaşım paketi**ni ver (kopyalanacak gönderi metni + adım adım paylaşma; metin `animasyonlar/<ad>/metin.md`'ye de yazılır) ve `rehber.md` §6'daki kayda satır ekle. Sonra `rehber.md` §8'e göre **temizlik onayı** iste. Onay gelirse video ve metni `teslim/` klasörüne taşı, çalışma klasörünü (kodlar, doldurulmuş promptlar, ara dosyalar) sil. Şablon klasörüne asla dokunma.

Komutları `animasyonlar/<ad>/` içinde, `../../araclar/node/node.exe <script>` ile çalıştır (veya Bash'te `export PATH="<kök>/araclar/node:$PATH"`).

**3D Maket stili (Three.js/WebGL) farklı başlar:** şablon klasörü yine kopyalanır, ama `index.html`, `render.mjs` ve sahne kodu repodan gelir: `REPO` + `maket-3d-index.html` → `index.html`, `maket-3d-sahne.js` → `sahne.js`, `maket-3d-render.mjs` → `render.mjs` (`curl -s` ile). Bu render scripti yerel bir sunucu açar (Three.js modülleri file:// ile yüklenmez) ve WebGL için SwiftShader kullanır. Kütüphane ve font hazırlığı `stil-maket-3d.md`'nin "Notes" bölümünde. `maket-3d-sahne.js` çalışan bir örnektir (kiremit çatıya panel montajı): motoru koru, sahneyi konuya göre yeniden yaz. Bu stilde video çizimi daha uzun sürer (~1000 kare ≈ 10–20 dk).

---

## 2b. Ortak anlatım kalıpları (tüm stiller)
Kullanıcı beğendiği bir reel'deki bu anlatım kalıplarının **her stilde** kullanılmasını istedi (2026-11-18). Görünüş stilden gelir; kalıp ortaktır. Stil promptu bunlarla çelişirse (ör. "Subtitles: Disabled"), bu bölüm kazanır; `logo.md` ve `strateji.md` ise bu bölümden önce gelir. Çalışan örnek: `maket-3d-sahne.js` (`altyazi`, `baslik`, `kameraKur`, `yol` fonksiyonları).

1. **Karaoke altyazı.** Varsayılan ayarlardaki altyazı kuralına ek olarak: anahtar kelimeler (sayı, malzeme, ana kavram; öbek başına en çok 2) söylendiği anda stilin vurgu rengiyle ~0,2 sn'de soldan sağa dolan bir kutuyla işaretlenir. Görünüşü stilden: kâğıt stillerinde kesik kâğıt şerit, risografta üst baskı mürekkebi, cam stilinde buzlu cam plaka, ASCII'de ters video karakter bloğu, parçacıkta ışıyan alt çizgi vb. Transkript yazım hatalarını (düşen şapka "Rüzgar", ünsüz değişimi "kiremite") küçük bir düzeltme tablosuyla ekranda düzelt; çapa kelimesi ise transkriptteki yazımla eşleşmeli. Kinetik Tipografi'de altyazı ayrı bir şerit değil, sahnedeki tipografinin kendisi olabilir; yine de söylenen kelimeyle eşzamanlı vurgu olmalı.
2. **İki satırlı başlık.** Her sahnenin üstünde küçük bir giriş satırı (soru/bağlam: "Önce kanca:", "Rüzgâr kaldırınca"; numaralı "ADIM 1, 2, 3" kalıbı değil, bkz. `strateji.md` §7) ve altında kalın, tek fikirli kısa başlık (≤ 18 karakter, en çok 2 satır). İkisi aynı blok; sahne değişince eskisi kısa bir çıkışla gider, yenisi gelir (iki başlık asla üst üste karışmaz). Font/renk stilden: giriş satırı stilin ikincil yüzü (italik serif, el yazısı, mono…), başlık stilin ana yüzü. Dikeyde blok logonun altından (y ≥ 200 px) başlar. Görüntü başlığın altına girmesin: gerekirse başlık arkasına zemin renginde yumuşak bir perde.
3. **Hiç durmayan kamera, kelimede kesme.** Her sahnede kamera/kompozisyon yavaşça kayar (yaklaşma %5–12, hafif dönüş/pan); tamamen donuk kare yok. Sahne geçişleri, ilgili kelimenin söylendiği ana (çapalar) denk gelen sert kesme ya da hızlı "içine dalma"dır; iki sahnenin yarı saydam üst üste bindiği geçiş yok.
4. **Gizliyi aç, yolu çiz.** "Bir şey nereden nereye gider / ne neyi taşır" anlatılırken örten katmanlar saydamlaşır, kesit açılır ya da sökülür; sonra yol, durak durak kendini çizen tek renkli bir çizgiyle gösterilir ve her durağa kısa bir etiket gelir. Stilin malzemesiyle: kâğıtta kesik çizgi/iplik, risografta üst baskı şerit, izometrikte kendini çizen akış çizgisi, parçacıkta akan ışık, camda kırılan ışık hattı.

---

## 3. Seslendirme — önce ai33, olmazsa ElevenLabs
- **Script repoda:** her videoda `REPO` + `seslendirme.mjs` dosyasını `curl -s` ile video klasörüne indir (şablondaki eski `seslendirme.mjs`'nin yerine), başındaki `METIN` ve `CAPALAR`'ı yaz, çalıştır. Ses, hız, sağlayıcı sırası ve süre sınırı repodaki `ayarlar.json`'dan okunur; script onu kendisi çeker. Yerel `ayarlar.json` kullanılmaz.
- **Sıra:** önce **ai33** denenir. ai33 isteğe `yanitSn` (15 sn) içinde yanıt vermezse, işi kabul edip sesi `uretimSn` (5 dk) içinde hazırlamazsa ya da hata verirse otomatik olarak **doğrudan ElevenLabs API**'ye geçilir (aynı ses `IuRRIAcbQK5AQk1XevPj`, model `eleven_v3`). Hangi sağlayıcının kullanıldığı ve kalan kredi çıktıda yazar.
- **Anahtarlar yalnızca kullanıcının bilgisayarında**, proje kökündeki `.env`: `AI33_API_KEY=...` ve `ELEVENLABS_API_KEY=...` (kullanıcının kendi ElevenLabs hesabı, ücretli plan gerekir — ücretsiz plan kütüphane seslerini API'de kullandırmaz). `ELEVENLABS_API_KEY` yoksa ve gerekiyorsa kullanıcıdan iste, `.env`'ye yaz. **Asla** yazdırma, sohbete, dokümana, koda veya repoya koyma.
- Hızı veya sesi değiştirmek aynı metinli videoları yeniden seslendirtir (kredi) — önce sor.
- Türkçe metni **Node fetch** ile gönder (script öyle yapar; Windows'ta curl komut satırı Türkçe karakteri bozar).
- Duygu etiketleri: `[curious]` soru/kanca · `[excited]` şaşırtıcı an · `[whispers]` sır · `[sighs]` · `[laughs]`. Cümle başına; seslendirilmez, transkriptte görünmez. **`[softly]` ve üç nokta (…) kullanma**: tempoyu düşürüp uzun duraklama yaratıyor (kullanıcı videoları sıkıcı buldu). Tonlamayı soru ve ünlem işaretiyle ver.
- **Duraklama kırpma:** script kelimeler arasındaki uzun sessizlikleri kendiliğinden kısaltır (`ayarlar.json` → `duraklama`; cümle sonu 0,28 sn, cümle içi 0,15 sn). Ham kayıt `ses/dublaj-ham.mp3`, videoda kullanılan `ses/dublaj.mp3`. Bu işlem kredi harcamaz.
- Maliyet: ~500 karakter ≈ 650–750 ai33 kredisi; ElevenLabs'te yaklaşık karakter başına 1 kredi. Metin + ayarlar değişmezse script yeniden seslendirmez.
- Script `seslendirme.js`'ye `window.SES = { sure, harita, onGecikme, kapanis, kelimeler }` yazar. `kelimeler` = `[metin, başlangıç sn, bitiş sn]` (video zamanında; altyazı için). `kapanis` = `[başlangıç, bitiş]` saniye: logo kapanış kartının zamanı (`logo.md`). Son sahne `u = 30`'da biter, kart onun ardından gelir.
- Transkript bazen iki kelimeyi birleştirir ("trafo da" → "Trafoda"); çapa seçerken buna dikkat.

---

## 4. Ortam (taşınabilir — sisteme hiçbir şey kurma)
- Node 24 → `araclar/node/` (Windows x64)
- puppeteer-core, Remotion (yalnızca Chrome indirmesi ve ffmpeg için) → `araclar/paketler/node_modules/`
- Görüntüsüz Chrome → `araclar/paketler/node_modules/.remotion/chrome-headless-shell/win64/chrome-headless-shell-win64/chrome-headless-shell.exe`
- ffmpeg/ffprobe → `araclar/paketler/node_modules/@remotion/compositor-win32-x64-msvc/` (libx264, aac, adelay, amix, loudnorm var; **glob, xstack, testsrc yok** — temas tablosu tarayıcıda yapılır). Sistem ffmpeg'i ve Python **olmayabilir**, kullanma.
- Yeni npm paketi gerekirse yalnızca `araclar/paketler/` içine (`npm install --save-exact`).
- `ortam.cmd`: kullanıcı için PATH ayarlı terminal.
- Mac/Linux'ta `araclar/node` ve Chrome çalışmaz: oradaki Node ile `cd araclar/paketler && npm ci && npx remotion browser ensure`; scriptlerdeki Chrome/ffmpeg yolları platforma göre değişir.

## 5. Her işte geçerli
- **Bilgi doğru olmalı.** Uydurma rakam/iddia yok; emin değilsen yazma ya da "temsilî" diye etiketle.
- **Kendi kareni kontrol et:** render sonrası kareleri görüntüle; çakışan yazı, taşan etiket, boş kare, hayalet geçiş bırakma.
- Kullanıcı "ses yok" derse: önce videoyu VS Code içinde mi açtığını sor (VS Code önizlemesi AAC sesi çalmaz).
- Kısa, sade Türkçe ile konuş; teknik ayrıntıyı kullanıcı sormadıkça anlatma.

## 6. Klasör haritası
```
CLAUDE.md                yalnızca bu uzak kılavuzu okutan kısa yönlendirme
README.md                kullanıcı için başlangıç kılavuzu
(repoda) stil-katalog.md, stil-<id>.md, stil-skill.md   13 stil + katalog + resimden stil çıkarma adımları — ilk 11'in kaynağı: https://smokich.gosem.dev/stil/#stiller
(repoda) maket-3d-index.html, maket-3d-sahne.js, maket-3d-render.mjs   3D Maket stilinin örnek uygulaması (§2)
(repoda) logo.md          her videoya gömülen Solar Insider logosu + yerleşim kuralları
.env                     AI33_API_KEY, ELEVENLABS_API_KEY (gizli, yalnızca bu bilgisayarda)
(repoda) ayarlar.json + seslendirme.mjs   seslendirme ayarları ve scripti (yerel ayarlar.json kullanılmaz)
animasyonlar/<ad>/       her video: stil-prompt.md, index.html, render.mjs, seslendirme.mjs, sesler.mjs, out/final.mp4
gorseller/<tarih>_<ad>/  her görsel/carousel: index.html, gorsel-render.mjs, out/*.png, out/carousel.pdf, metin.md
teslim/<tarih>_<ad>/     temizlikten sonra kalan bitmiş içerik (video ya da görseller + metin.md); çalışma klasörleri silinir
(repoda) gorsel.md, gorsel-render.mjs   görsel/carousel/story kuralları (Solarinsider, site teması) + render scripti
(repoda) strateji.md      içerik stratejisi, konu kontrolü, platform uygunluğu (video + görsel)
kaynaklar/referans/      kullanıcının verdiği görseller
kaynaklar/muzik, sfx/    kodla üretilmiş telifsiz müzik ve efektler
icerikler/               paylaşım metinleri, performans kaydı
araclar/node/            taşınabilir Node.js
araclar/paketler/        Chrome, ffmpeg, puppeteer-core (node_modules)
ortam.cmd                PATH ayarlı terminal
```
