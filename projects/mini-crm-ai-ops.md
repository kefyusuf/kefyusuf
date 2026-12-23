# Mini CRM AI Ops — English / Türkçe

[Back to profile](../README.md) · [Source repository — private, access required](https://github.com/kefyusuf/mini-crm-ai-ops)

**Laravel · React · TypeScript · PostgreSQL · Redis/Horizon · Docker · GitHub Actions**

The screenshots and project story on this page are public. Source, Docker setup and detailed engineering evidence are in the private repository linked above. The demo runs locally; these screenshots are synthetic fixtures.

## Short description — English

A full-stack support CRM built with Laravel, React and TypeScript, using PostgreSQL and Redis/Horizon for customer management, versioned ticket updates and asynchronous analysis. Includes a reproducible Docker demo with an offline synthetic provider.

## Kısa açıklama — Türkçe

Laravel, React ve TypeScript ile geliştirilen destek CRM’i; PostgreSQL ve Redis/Horizon üzerinden müşteri yönetimi, sürüm kontrollü talep güncellemeleri ve asenkron analiz sunar. Docker demosu çevrimdışı sentetik sağlayıcıyla tekrarlanabilir biçimde çalışır.

## CV — English

**Mini CRM AI Ops | Laravel, React, TypeScript, PostgreSQL, Redis, Docker**

Built a full-stack support CRM with customer management, ticket tracking and asynchronous analysis workflows.

- Implemented session/CSRF security, field-level validation, optimistic concurrency control and idempotent analysis requests.
- Configured Redis/Horizon queues and self-hosted GitHub Actions CI; validated delivery with 107 backend tests, 67 frontend tests and an isolated PostgreSQL backup/restore drill.

## CV — Türkçe

**Mini CRM AI Ops | Laravel, React, TypeScript, PostgreSQL, Redis, Docker**

Müşteri ve destek taleplerini yöneten, asenkron analiz iş akışına sahip bir full-stack CRM geliştirdim.

- Oturum/CSRF güvenliği, alan bazlı doğrulama, talep sürüm kontrolü ve idempotent analiz istekleri uyguladım.
- Redis/Horizon kuyruklarını ve yerel GitHub Actions runner’ını yapılandırdım; 107 backend testi, 67 frontend testi ve izole PostgreSQL yedek/geri yükleme senaryosuyla doğruladım.

## One-minute interview pitch — English

Mini CRM AI Ops is a support CRM built with Laravel, PostgreSQL, React and TypeScript. I focused on reliable backend workflows and a reproducible delivery process.

Two key challenges were concurrent ticket updates and asynchronous analysis. I used optimistic concurrency control to prevent stale updates, and Redis/Horizon queues with idempotent requests to handle analysis outside the HTTP request lifecycle.

Suggestions never modify tickets automatically; the operator remains in control. The default provider is synthetic, so the demo demonstrates integration reliability rather than live model quality.

I validated the project through automated tests, self-hosted CI, real-browser walkthroughs, owner-confirmed screen-reader checks and an isolated PostgreSQL restore drill.

## Bir dakikalık mülakat anlatımı — Türkçe

Bu projede bir destek operatörünün müşteri ve talep yönetimi akışını uçtan uca ele aldım. Backend’de Laravel ve PostgreSQL, arayüzde React ve TypeScript kullandım.

Teknik olarak iki konuya odaklandım. İki operatör aynı talebi düzenlediğinde değişikliklerin sessizce ezilmesini önlemek için sürüm kontrolü ve çakışmadan kurtarma akışı uyguladım. Analizi HTTP isteğinden ayırmak için Redis ve Horizon üzerinden çalışan, tekrar gönderilen istekleri güvenli biçimde ele alan bir kuyruk akışı kurdum.

Analiz önerileri talebi otomatik değiştirmiyor; karar operatörde kalıyor. Varsayılan sağlayıcı sentetik olduğu için demoda entegrasyon ve iş akışını gösteriyorum.

Teslimi de projenin parçası olarak ele aldım: testler, CI, gerçek tarayıcı kontrolü, kullanıcı teyitli ekran okuyucu doğrulaması ve ayrı veritabanına geri yükleme denemesi yaptım.

## Demo and evidence

![Local operator workspace](../assets/mini-crm-ai-ops/portfolio-demo.jpg)

![Completed synthetic analysis](../assets/mini-crm-ai-ops/portfolio-analysis.jpg)

Verification snapshot: 2026-12-23. Test counts refer to the verified #72 delivery; [release evidence](https://github.com/kefyusuf/mini-crm-ai-ops/blob/main/docs/portfolio-release.md) and [manual acceptance](https://github.com/kefyusuf/mini-crm-ai-ops/blob/main/docs/accessibility-acceptance.md) (both require repository access) distinguish automated checks, browser observations and owner-attested Narrator speech. The optional external-provider adapter is contract-tested; live-model quality, real customer adoption and production operation are not claimed.
