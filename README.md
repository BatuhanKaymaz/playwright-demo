# Playwright Java Cross-Browser Framework

Playwright (Java) ve TestNG ile yazılmış, birden çok tarayıcıda çalışabilen küçük bir **UI test otomasyon çatısı**. Örnek senaryo [saucedemo.com](https://www.saucedemo.com/) üzerinde giriş yapıp sepete ürün ekler.

## Projenin amacı

- **Öğrenme:** Playwright (Java) ile modern UI test otomasyonunu öğrenmek ve pekiştirmek.
- **Yeniden kullanılabilir çatı:** Tarayıcı seçimi, yapılandırma ve trace kaydını test senaryolarından ayırarak yeni senaryoların kısa sürede eklenebildiği bir temel kurmak.
- **Çapraz tarayıcı doğrulama:** Aynı senaryoyu Chrome, Edge, Firefox ve WebKit'te tek ayar değişikliğiyle çalıştırabilmek.
- **Hata analizi:** Başarısız testlerde trace kaydıyla "ne oldu?" sorusuna hızlı cevap bulmak.

## Teknoloji

Java 17 · Maven · Playwright 1.58 · TestNG 7.12

## Özellikler

- **Tarayıcı seçimi yapılandırmadan:** `chromium`, `chrome`, `firefox`, `safari` (WebKit) ve `edge`; `BrowserFactory` ilgili tarayıcıyı başlatır.
- **Yapılandırma dosyası:** Tarayıcı ve adres `src/test/resources/config.properties` içinden okunur (`PropertyUtils`).
- **Trace kaydı:** Her testte ekran görüntüsü, DOM anlık görüntüsü ve kaynaklarla Playwright trace'i alınır; hata analizinde `playwright show-trace` ile açılır.
- **Hooks / Listener:** Tarayıcı açma-kapama ve trace kaydetme `Hooks` sınıfında toplanmıştır.
- **Erişilebilirlik tabanlı seçiciler:** `getByRole` ile kırılmaya daha dayanıklı locator'lar.

## Yapı

| Yol | İçerik |
|---|---|
| `src/test/java/Tests/LoginAndAddToCart.java` | Giriş yap + sepete ekle senaryosu |
| `src/test/java/utilities/BrowserFactory.java` | Tarayıcı ve context üretimi |
| `src/test/java/utilities/Hooks.java` | Test yaşam döngüsü ve trace |
| `src/test/java/utilities/PropertyUtils.java` | `config.properties` okuyucu |
| `src/test/resources/config.properties` | `browser`, `url` ayarları |

## Çalıştırma

```sh
mvn test
```

Tarayıcıyı değiştirmek için `config.properties` içindeki değeri düzenleyin:

```properties
browser = chrome   # chromium | chrome | firefox | safari | edge
url = https://www.saucedemo.com/
```

## Geliştirme notları

Öğrenme amaçlı bir depodur ve gelişmeye devam eder. Planlananlar: `Thread.sleep` yerine Playwright'ın otomatik beklemeleri, doğrulama (assertion) adımları, başsız (headless) çalıştırma seçeneği ve CI.

Daha kapsamlı bir örnek için: [n11-ecom-selenium-applitools-automation](https://github.com/BatuhanKaymaz/n11-ecom-selenium-applitools-automation).
