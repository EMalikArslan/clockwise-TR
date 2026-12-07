# Clockwise: kendin yap akıllı duvar saati (Türkçe uyarlama)

Bir ESP32 kartı ve 64x64 RGB LED matris panelle yapılan, saatini Wi-Fi üzerinden kendisi ayarlayan, temaları ("saat yüzü") değiştirilebilen açık kaynak duvar saati.

Bu depo, Jonathas Amaral Barbosa'nın ([@jnthas](https://github.com/jnthas)) geliştirdiği [jnthas/clockwise](https://github.com/jnthas/clockwise) projesinin çatalıdır. Ayar sayfası ve ekrandaki durum yazıları Türkçeye çevrildi, varsayılan saat dilimi Türkiye yapıldı ve bu Türkçe belge eklendi. Özgün proje ve tüm emeği yazarına aittir.

![Clockwise logosu](https://github.com/jnthas/clockwise/blob/gh-pages/static/images/clockwise_logo.png "Clockwise")

Yapmak için gerekenler:

- 64x64 RGB LED matris panel (HUB75 ya da HUB75E)
- ESP32 geliştirme kartı
- 5 V 3 A güç kaynağı
- Jumper kablolar

Montajı kolaylaştırmak isteyenler için özgün projenin yazarı, Elecrow ile birlikte hazırladığı [WiseShield-32 kitini](https://www.elecrow.com/clockwise-diy-kit.html) de sunuyor. Bağlantı özgün projeye aittir; bu çatalın satışla bir ilgisi yoktur.

## Bu uyarlamada ne değişti?

Çatal, özgün projenin 8 Kasım 2026 tarihli `9cd4b27` durumundan (sürüm 1.4.4) alındı. Değişikliklerin hepsi 7 Aralık 2026 tarihlidir.

| Ne | Durum |
| --- | --- |
| Ayar sayfası | Türkçe (varsayılan) ve İngilizce. Üst çubuktaki bağlantıyla değişir, seçim tarayıcıda hatırlanır. |
| LED ekrandaki durum yazıları | Türkçe: `WIFI ARANIYOR`, `WIFI KURULUMU: AP`, `WIFI HATASI`, `NTP SUNUCUSU` |
| Varsayılan saat dilimi | `Europe/Istanbul` (özgün projede `America/Sao_Paulo`) |
| Belge | Bu dosya (`README.tr.md`) |
| PlatformIO platform sürümü | `espressif32@7.1.3` olarak sabitlendi. Sabit olmadığında yeni kurulum 9.0.0 sürümünü alıyor ve LED matris kitaplığı derlenmiyor (`driver/i2s.h` bulunamıyor). 7.1.3, özgün projenin 1.4.4 yayınını derlediği sürümdür. |
| Derleme denetimi | Yazılımı aşağıdaki B yolundaki adımlarla derleyen bir GitHub Actions iş akışı eklendi (`platformio-build.yml`); özgün ESP-IDF iş akışı elle de başlatılabiliyor. |
| Saat yüzleri, Wi-Fi kurulum sayfası, seri port iletileri | Değişmedi, İngilizce |
| Saat, ekran sürme ve ağ kodu | Değişmedi |

Ekrandaki yazılar büyük harfle ve Türkçeye özgü harf kullanmadan yazıldı, çünkü saatin küçük yazı tipinde (Picopixel) yalnızca temel Latin harfleri var.

### Sınama durumu

Bilgisayarda yapılan denetimler:

- Ayar sayfası, cihazın web sunucusunu taklit eden bir sunucuyla Chrome'da iki dilde açıldı. Kartlar, kaydetme istekleri ve pin okuma çalıştı; İngilizce kipte kartlar özgün sayfayla birebir aynı çıktı.
- Durum yazıları projenin kendi yazı tipi verisiyle ölçüldü: en uzunu 64 pikselin 61'ini kaplıyor, hiçbiri satır atlamıyor.
- Değişen başlık dosyaları bilgisayarda derlendi.

Derleme: yazılım GitHub Actions üzerinde ESP32 için iki yolla derlendi: PlatformIO ile (aşağıdaki B yolundaki adımlar, saat yüzü `cw-cf-0x01`) ve ESP-IDF 4.4.4 ile. Güncel sonuç deponun [Actions sekmesindedir](https://github.com/EMalikArslan/clockwise-TR/actions).

**Gerçek kartta ve LED panelde henüz denenmedi.** Denerseniz sonucu [sorun kaydı](https://github.com/EMalikArslan/clockwise-TR/issues) olarak yazmanız çok işe yarar.

## Özellikler

- Değiştirilebilir temalarla ("saat yüzü") gerçek zamanlı saat
- Web tabanlı ayar sayfası
- Açık kaynak donanım ve yazılım
- Farklı devre kartlarıyla ya da yalnızca kabloyla kurulabilir
- Topluluğun geliştirdiği bir proje

## Hızlı başlangıç

### 1. Gerekli donanım

| Parça | Not |
| --- | --- |
| 64x64 RGB LED matris panel (HUB75/HUB75E) | P2.5 ya da P3 önerilir |
| ESP32 geliştirme kartı | ESP32-WROOM, WROVER ya da benzeri |
| 5 V 3 A güç kaynağı | Yeterli parlaklık için en az 3 A |
| Jumper kablolar | Kart ile paneli bağlamak için |

Kartı panele bağlarken özgün projenin [bağlantı şemasını](https://github.com/jnthas/clockwise/blob/gh-pages/static/images/display_esp32_wiring_bb.png) ya da panel kütüphanesinin [bağlantı tablosunu](https://github.com/mrfaptastic/ESP32-HUB75-MatrixPanel-I2S-DMA#2-wiring-esp32-with-the-led-matrix-panel) izleyin. Güç vermeden önce bağlantıları bir kez daha denetleyin. WiseShield-32 kitini kullanıyorsanız kablolamaya gerek kalmaz; [montaj kılavuzu](https://github.com/jnthas/clockwise/blob/gh-pages/welcome.md) özgün projededir.

### 2. Yazılımı yükleme

İki yol var. Hangisini seçeceğiniz, ayar sayfasını Türkçe isteyip istemediğinize bağlı.

**A. Hazır yazılım (en kolayı, arayüz İngilizce)**

1. Masaüstü Chrome ya da Edge ile [clockwise.page](https://clockwise.page) adresini açın ve bir saat yüzü seçin.
2. ESP32'yi veri taşıyabilen bir USB kabloyla bilgisayara bağlayın (yalnızca şarj eden kablolar çalışmaz).
3. "Flash" düğmesine basın, açılan pencerede USB portunu seçip "Connect" deyin, ardından iki kez "INSTALL" seçin.
4. Yükleme bitince "NEXT" deyin; Wi-Fi ağınızı seçip parolasını girin. Ağ 2,4 GHz olmalı, Clockwise 5 GHz ağlara bağlanmaz.
5. Bağlantı kurulunca çıkan "VISIT DEVICE" düğmesi ayar sayfasını açar.

Bu yolla özgün projenin yazılımı yüklenir; bu depodaki Türkçe ayar sayfası ve Türkçe ekran yazıları gelmez. Aşağıdaki kurulum ve ayar açıklamaları yine de geçerlidir.

**B. Türkçe arayüzle (bu depoyu derleyerek)**

[PlatformIO](https://platformio.org/platformio-ide) kurulu bir bilgisayarda:

```sh
git clone https://github.com/EMalikArslan/clockwise-TR.git
cd clockwise-TR
git submodule update --init firmware/clockfaces
ln -s ../clockfaces/cw-cf-0x01 firmware/lib/cw-cf-0x01
pio run -d firmware -e esp32dev -t upload
```

Dördüncü satır kullanılacak saat yüzünü seçer; `cw-cf-0x01` yerine aşağıdaki galeriden başka bir yüzün klasör adını yazabilirsiniz. `firmware/lib` içinde aynı anda yalnızca bir saat yüzü bulunmalıdır. Windows'ta `ln -s` yerine seçtiğiniz klasörü `firmware/lib` içine kopyalayın. ESP-IDF ile derlemek isteyenler için adımlar özgün projenin [yükleme sayfasındadır](https://github.com/jnthas/clockwise/wiki/%F0%9F%92%BE-Flashing-the-Firmware).

### 3. Wi-Fi'ye bağlama

Kendi derlediğiniz yazılımda Wi-Fi bilgisi kayıtlı olmadığı için saat açılıştan kısa süre sonra kendi kurulum ağını açar:

1. Ekranda `WIFI KURULUMU: AP` yazısını görünce telefon ya da bilgisayardan `Clockwise-Wifi` adlı ağa bağlanın.
2. Açılan sayfada (İngilizce) "Configure WiFi" seçin, ev ağınızı işaretleyin, parolasını yazıp "Save" deyin.
3. Saat ağa bağlanır, ekranda `NTP SUNUCUSU` yazısı belirir ve saat internetten alınır.

Kurulum ağı 5 dakika açık kalır; bu sürede kurulum yapılmazsa saat yeniden başlar ve aynı adımlar tekrarlanır.

### 4. Ayar sayfası

Saat ağa bağlandıktan sonra aynı ağdaki bir cihazdan `http://clockwise.local/` adresini açın. Açılmazsa saatin IP adresini kullanın; adres, kart USB ile bağlıyken seri port çıktısında ve modeminizin bağlı cihazlar listesinde görünür.

![Türkçe ayar sayfası](docs/ayar-sayfasi-tr.png)

Görüntü, bu depodaki sayfanın bilgisayarda örnek değerlerle açılmış hâlidir; gerçek bir cihazdan alınmamıştır. Sayfa İngilizce istenirse üst çubuktaki "English" bağlantısına basılır.

## Ekranda göreceğiniz yazılar

| Yazı | Anlamı | Ne yapmalı |
| --- | --- | --- |
| `WIFI ARANIYOR` | Saat kayıtlı ağa bağlanmayı deniyor ya da kurulum bekliyor | Bekleyin. Bağlanamazsa yarım dakika içinde kurulum ağı açılır. |
| `WIFI KURULUMU: AP` | Saat `Clockwise-Wifi` adlı kurulum ağını açtı | Bu ağa bağlanıp ev ağınızı tanıtın. |
| `WIFI HATASI` | Kurulum ağı 5 dakika içinde kullanılmadı | Saat kendiliğinden yeniden başlar. |
| `NTP SUNUCUSU` | Ağ bağlantısı kuruldu, saat internetten alınıyor | Bekleyin; ardından saat yüzü görünür. |

## Saat yüzleri

Hazır saat yüzlerinden birini seçebilir ya da kendinizinkini yapabilirsiniz:

Mario Bros | Words | World Map | Castlevania | Pacman | Pokedex | Canvas
:--:|:--:|:--:|:--:|:--:|:--:|:--:
[![](https://github.com/jnthas/cw-cf-0x01/blob/main/cf_0x01_thumb.jpg)](https://github.com/jnthas/cw-cf-0x01) | [![](https://github.com/jnthas/cw-cf-0x02/blob/main/cf_0x02_thumb.jpg)](https://github.com/jnthas/cw-cf-0x02) | [![](https://github.com/jnthas/cw-cf-0x03/blob/main/cf_0x03_thumb.jpg)](https://github.com/jnthas/cw-cf-0x03) | [![](https://github.com/jnthas/cw-cf-0x04/blob/main/cf_0x04_thumb.jpg)](https://github.com/jnthas/cw-cf-0x04) | [![](https://github.com/jnthas/cw-cf-0x05/blob/main/cf_0x05_thumb.jpg)](https://github.com/jnthas/cw-cf-0x05) | [![](https://github.com/jnthas/cw-cf-0x06/blob/main/cf_0x06_thumb.jpg)](https://github.com/jnthas/cw-cf-0x06) | [![](https://github.com/jnthas/cw-cf-0x07/raw/main/cf_0x07_thumb.jpg)](https://github.com/jnthas/cw-cf-0x07)
`cw-cf-0x01` | `cw-cf-0x02` | `cw-cf-0x03` | `cw-cf-0x04` | `cw-cf-0x05` | `cw-cf-0x06` | `cw-cf-0x07`

Saat yüzleri özgün yazarın ayrı depolarındadır ve bu çatalda değiştirilmedi; üzerlerindeki yazılar çevrilmemiştir. Canvas, temasını bir JSON dosyasından okuyan özel bir saat yüzüdür; ayrıntısı özgün projenin [Canvas sayfasındadır](https://github.com/jnthas/clockwise/wiki/Canvas-Clockface).

## Ayarlar

Ayar sayfasındaki her kartın altında "Kaydet" düğmesi vardır. Kaydedince sayfa "Cihazı yeniden başlatın" uyarısı verir; değişiklikler, üst çubuktaki "Yeniden başlat" düğmesine basılınca geçerli olur.

- **Ekran parlaklığı:** 0 ile 255 arasında elle ayar.
- **Otomatik parlaklık:** Bir LDR (ışığa duyarlı direnç) bağlarsanız parlaklık ortam ışığına göre ayarlanır. Oda karanlıkken ve aydınlıkken okunan değerleri girersiniz; "Pini oku" bağlantısı o anki değeri gösterir. Bağlantı şeması özgün projenin [LDR sayfasındadır](https://github.com/jnthas/clockwise/wiki/Connecting-the-LDR).
- **24 saat biçimi:** Varsayılan olarak açıktır.
- **Saat dilimi ve NTP sunucusu:** Bu çatalda saat dilimi `Europe/Istanbul` olarak gelir, değiştirmeniz gerekmez. NTP sunucusu varsayılan olarak `time.google.com` adresidir; isterseniz `tr.pool.ntp.org` yazabilirsiniz.
- **POSIX saat dilimi dizgisi:** Boş bırakın; saat dilimi kuralı sunucudan alınır ve cihazda saklanır. Elle girmek isterseniz Türkiye için `TRT-3` yazın. Listelerde Türkiye için görünen `<+03>-3` biçimini kullanmayın: tarayıcı `<` ve `>` işaretlerini `%3C` ve `%3E` olarak gönderir, cihaz bunları geri çevirmez ve saat yanlış gösterilir. Bu davranış özgün projeden gelir.
- **Döndürme:** Ekranı 0°, 90°, 180° ya da 270° çevirir.
- **Mavi/yeşil ve mavi/kırmızı pin değişimi:** Renkler yanlış görünüyorsa (panel RBG ya da BGR ise) düzeltir.
- **Donanım ayarları:** Matris sürücü entegresi (FM6124 vb.), I2S saat hızı ve E adres pini.
- **Canvas ayarları:** Yalnızca Canvas saat yüzünde görünür; tema dosyasının adı ve sunucusu.

Ayarların tam açıklaması özgün projenin [ayar sayfasındadır](https://github.com/jnthas/clockwise/wiki/%E2%9A%99%EF%B8%8F-Configuring-Clockwise).

## Türkiye'de kullanırken

- **Panel:** Satıcılarda "P3 64x64 RGB LED panel" ya da "HUB75 64x64" adıyla geçer. 64x32 paneller bu projeye uymaz.
- **Güç:** Panel yüksek parlaklıkta birkaç amper çekebilir. Paneli bilgisayarın USB girişinden değil, kendi 5 V güç kaynağından besleyin.
- **Wi-Fi:** Modeminizde 2,4 GHz yayını açık olmalı.
- **Saat:** Türkiye yıl boyunca UTC+3 kullandığı için yaz saati ayarı gerekmez; varsayılan ayarla saat doğru gelir.

## Topluluk ve katkı

- Kendi saat yüzünüzü yapmak için özgün projenin [Clock Club](https://github.com/jnthas/clock-club) topluluğuna bakın.
- Yazılıma katkılar özgün projeye gönderilir: [katkı kılavuzu](https://github.com/jnthas/clockwise/wiki/%F0%9F%A4%9D-Contributing).
- Türkçe metinlerdeki yanlışları ve bu çatala özgü sorunları [buraya](https://github.com/EMalikArslan/clockwise-TR/issues) yazabilirsiniz.

## Lisans

Clockwise [MIT Lisansı](LICENSE) ile yayımlanır; telif hakkı Jonathas Amaral Barbosa'ya aittir ve lisans dosyası aynen korunmuştur. Bu çataldaki değişiklikler de aynı lisansla sunulur.

Türkçe uyarlama: [Portföy Engineering](https://portfoyengineering.com.tr/acik-kaynak)
