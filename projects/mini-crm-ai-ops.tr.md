# Mini CRM AI Ops

[English](mini-crm-ai-ops.md) · Türkçe

[Profile dön](../README.md) · [Kaynak repo — private, erişim gerekli](https://github.com/kefyusuf/mini-crm-ai-ops)

**Laravel · React · TypeScript · PostgreSQL · Redis/Horizon · Docker · GitHub Actions**

Bu sayfadaki proje anlatımı ve görseller herkese açıktır. Kaynak kodu, Docker kurulumu ve ayrıntılı teknik kanıtlar yukarıda bağlantısı verilen private repodadır. Demo yerelde çalışır; ekran görüntülerindeki kayıtlar sentetiktir.

## Kısa açıklama

Laravel, React ve TypeScript ile geliştirilen destek CRM’i; PostgreSQL ve Redis/Horizon üzerinden müşteri yönetimi, sürüm kontrollü talep güncellemeleri ve asenkron analiz sunar. Docker demosu çevrimdışı sentetik sağlayıcıyla tekrarlanabilir biçimde çalışır.

## CV özeti

**Mini CRM AI Ops | Laravel, React, TypeScript, PostgreSQL, Redis, Docker**

Müşteri ve destek taleplerini yöneten, asenkron analiz iş akışına sahip bir full-stack CRM geliştirdim.

- Oturum/CSRF güvenliği, alan bazlı doğrulama, talep sürüm kontrolü ve idempotent analiz istekleri uyguladım.
- Redis/Horizon kuyruklarını ve yerel GitHub Actions runner’ını yapılandırdım; 107 backend testi, 67 frontend testi ve izole PostgreSQL yedek/geri yükleme senaryosuyla doğruladım.

## Bir dakikalık mülakat anlatımı

Bu projede bir destek operatörünün müşteri ve talep yönetimi akışını uçtan uca ele aldım. Backend’de Laravel ve PostgreSQL, arayüzde React ve TypeScript kullandım.

Teknik olarak iki konuya odaklandım. İki operatör aynı talebi düzenlediğinde değişikliklerin sessizce ezilmesini önlemek için sürüm kontrolü ve çakışmadan kurtarma akışı uyguladım. Analizi HTTP isteğinden ayırmak için Redis ve Horizon üzerinden çalışan, tekrar gönderilen istekleri güvenli biçimde ele alan bir kuyruk akışı kurdum.

Analiz önerileri talebi otomatik değiştirmiyor; karar operatörde kalıyor. Varsayılan sağlayıcı sentetik olduğu için demoda entegrasyon ve iş akışını gösteriyorum.

Teslimi de projenin parçası olarak ele aldım: testler, CI, gerçek tarayıcı kontrolü, kullanıcı teyitli ekran okuyucu doğrulaması ve ayrı veritabanına geri yükleme denemesi yaptım.

## Demo ve doğrulama

![Yerel operatör çalışma alanı](../assets/mini-crm-ai-ops/portfolio-demo.jpg)

![Tamamlanan sentetik analiz](../assets/mini-crm-ai-ops/portfolio-analysis.jpg)

Doğrulama tarihi: 23 Aralık 2026. Test sayıları #72 ile doğrulanan teslimi temel alır. [Teslim kanıtları](https://github.com/kefyusuf/mini-crm-ai-ops/blob/main/docs/portfolio-release.md) ve [manuel kabul kaydı](https://github.com/kefyusuf/mini-crm-ai-ops/blob/main/docs/accessibility-acceptance.md) için kaynak repo erişimi gerekir. Bu kayıtlar otomatik kontrolleri, tarayıcı gözlemlerini ve kullanıcının teyit ettiği Ekran Okuyucusu sesli kontrolünü ayırır. İsteğe bağlı dış sağlayıcı adaptörü sahte HTTP ile sözleşme testlerinden geçti; canlı model kalitesi, gerçek müşteri kullanımı ve üretim işletimi iddiası yoktur.
