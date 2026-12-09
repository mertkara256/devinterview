# DevInterview: kodlama ajanları için proje notları

Bu dosya, projede kullanılan bütün kodlama ajanlarının ortak giriş noktasıdır. Ayrıntılar `README.md` içinde; bu dosya onun kısa özeti ve çalışma kurallarıdır.

## Amaç ve teknoloji

Tamamen çevrimdışı çalışan Java, OOP, algoritma ve savunma sanayii teknik mülakat hazırlık uygulaması. Açık uçlu sorular otomatik puanlanan küçük kartlara bölünür; pratik, sınav, karışık test, akıllı tekrar ve mülakat modları var.

- Derleme adımı ve bağımlılık olmayan düz HTML, CSS ve JavaScript. `index.html` `file://` adresinden açılır; sunucu, hesap ya da internet gerekmez.
- Klasik `<script>` dosyaları (ES module yok); ağ isteği, CDN ya da telemetri yok. Veriler tarayıcının IndexedDB'sinde.
- Sorular `sorular/*.md` dosyalarında Markdown olarak yazılır; `build.cjs` (Node.js) bunları `assets/bank.js`'ye derler.
- Kontroller Node.js 22.13+, JDK (`javac --release 8`) ve C/C++ derleyicisi (`cc`, `c++`) ister. Uygulamayı açmak için bunlar gerekmez.

## Komutlar

Kurulum yok. Soruları değiştirdikten sonra `node build.cjs` ile bankayı yeniden üret; hatalı soruyu dosya ve satır numarasıyla bildirir ve bankayı değiştirmez.

Kontroller (CI'daki sırayla, repo kökünden):

```bash
node build.cjs --check          # assets/bank.js sorular/ ile güncel mi
node qa/validate-static.cjs     # dosyalar, script sırası, ağ/CDN/module yasağı
node qa/validate-bank.cjs       # soru bankası biçimi, cevapların şıklardan tahmin edilememesi
node qa/validate-engine.cjs     # puanlama motoru
node qa/validate-runtime.cjs    # uygulama davranışı
node qa/validate-java.cjs       # Java kod kartlarını derler ve çıktıları karşılaştırır
node qa/validate-c.cjs          # C/C++ kod kartları
node qa/validate-solutions.cjs  # örnek çözümleri testleriyle çalıştırır
```

Uygulamayı denemek için `index.html`'i Chrome'da aç (ya da canlı sürümü). Bazı tarayıcı eklentileri `file://` adreslerini açamaz; o zaman kullanıcıdan açmasını iste.

## Klasör yapısı

```
index.html        Uygulamanın tek sayfası
assets/app.js     Arayüz ve modlar
assets/engine.js  Puanlama motoru, bölüm önekleri (SECTION_PREFIXES)
assets/storage.js IndexedDB, yedek ve dışa aktarma
assets/bank.js    build.cjs'nin ürettiği soru bankası (elle düzenlenmez)
assets/styles.css Stiller
sorular/          java.md, oop.md, algoritma.md, savunma.md (soruların kaynağı)
build.cjs         Soruları derleyen betik (SECTIONS burada)
qa/               Kontrol betikleri
```

## Soru içeriği kuralları

- Soru biçimi README'deki "Soru ekleme ve düzenleme" bölümünde; ona uy.
- Mevcut bir kartın kimliğini (`J46-01` gibi) değiştirme: ilerleme kayıtları bu kimliklere bağlı.
- Her `Örnek çözüm:` için `qa/validate-solutions.cjs`'ye bir test ekle.
- Bilerek derlenmeyen kod içeren kart eklersen `qa/validate-java.cjs`'deki beklenen hatalar listesine ekle. C/C++ kartlarındaki kod `#include`'larıyla tek başına derlenmeli; kod çıktısı kartlarında `main` olmalı.
- Yeni bölüm için `build.cjs`'deki `SECTIONS` ile `assets/engine.js`'deki `SECTION_PREFIXES` birlikte güncellenir.
- Yanlış şıklar biçimleriyle (uzunluk, işaretlenmiş kod vb.) cevabı ele vermemeli; `validate-bank.cjs` bunun bir kısmını denetler.
- `.gitignore` bütün `*.json` ve `*.csv` dosyalarını dışarıda tutar (kişisel yedekler). Yedek ya da dışa aktarma dosyası commit'leme.

## Dağıtım ve canlı ortam

- Canlı sürüm: https://mertkara256.github.io/devinterview/ (GitHub Pages, `main` dalının kökünden, Jekyll varsayılanıyla). `main`'e her giriş yeniden yayınlar.
- `{{` ya da `{%` içeren bir Markdown dosyası Pages derlemesini bozabilir; o zaman köke `.nojekyll` eklenir.
- `qa.yml` her push'ta ve PR'da bütün kontrolleri çalıştırır; biri düşse de diğerleri çalışır.
- Repo herkese açık.

## Git, commit ve PR biçimi

- Her değişiklik ayrı bir dalda yapılır ve PR ile `main`'e girer (bu düzen bu dosyayla başladı; öncesinde küçük işler doğrudan `main`'e commit'leniyordu).
- Dal adı yapılan işi kısaca anlatsın; dokümanlar için `docs/` öneki (`docs/agents-md`).
- Commit ve PR başlığı İngilizce, büyük harfle başlayan, emir kipinde düz bir cümle; önek yok. Örnek: `Add sample solutions to eight more code-writing questions`.
- Commit gövdesi İngilizce düz yazı, 72 karakterde satır sonu: ne bozuktu ya da eksikti, şimdi ne yapıyor. PR açıklaması aynı üslupta kısa paragraflar; sonunda hangi kontrollerin geçtiği ve tarayıcıda neyin denendiği.
- Commit mesajı, PR metni, kod yorumu ve dokümanlarda yapay zekâ aracı izi olmasın (`Co-Authored-By`, "Generated with" vb.). Dal adlarında araç ya da model adı kullanma. Dosyaları adıyla ekle, `git add .` kullanma.
- Repo iCloud ile eşitlenen bir klasörde: adı " 2" ile biten çakışma kopyaları çıkabilir. Bunları commit'leme; görürsen kullanıcıya bildir.

## "Bitti" tanımı

1. Sorular değiştiyse `node build.cjs` çalıştırıldı ve `assets/bank.js` aynı commit'te.
2. Yukarıdaki sekiz kontrolün hepsi yerelde geçti.
3. Arayüz değiştiyse uygulama Chrome'da açılıp denendi; dar ekran (560 px altı) dahil.
4. PR açık ve QA iş akışı yeşil.

## PR birleştirme politikası

QA iş akışı yeşilse PR'ı sormadan birleştir; kırmızıysa ya da çalışmadıysa birleştirme, kullanıcıya bildir. Birleştirme squash ile yapılır ve dal silinir: `gh pr merge N --squash --delete-branch`. Birleştirme canlı sürümü yeniden yayınlar; yayından sonra sayfanın açıldığını kontrol et.
