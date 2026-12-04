# İbrahim Olcayto Akbudak

### İş Geliştirme Analisti · ERP & e-Dönüşüm · Entegrasyon · Veri Analizi

İş süreçleri ile teknik sistemler arasındaki boşluğu kapatıyorum. ERP ve e-Dönüşüm alanındaki deneyimimi **gereksinim analizi, API entegrasyonları, SQL ve veri analitiği** ile birleştirerek ekiplerin daha net kararlar almasına yardımcı oluyorum.

Şu anda **Akınsoft Ar-Ge** bünyesinde İş Geliştirme Analisti olarak çalışıyorum.

**[Portföyüm, analiz çalışmalarım ve e-Dönüşüm notlarım →](https://olcayto-akbudak.github.io/)**

> Bir iş ihtiyacını anlamak, sistem davranışına çevirmek, veriyle doğrulamak ve uygulanabilir bir çözüm önermek: çalışma yaklaşımım bu dört adım üzerine kurulu.

## Öne çıkan proje

**[Operasyonel Risk Platformu (ORP)](https://github.com/olcayto-akbudak/operasyon-risk-platformu)** · Açık kaynak SaaS prototipi. Lojistikte sevkiyat gecikmesini ve üretimde makine arızasını tahmin eder. Tedarikte stok tükenmesi riskini ve müdahale senaryolarını dijital ikizde simüle eder.

[Kaynak kod ve kurulum](https://github.com/olcayto-akbudak/operasyon-risk-platformu#h%C4%B1zl%C4%B1-ba%C5%9Flang%C4%B1%C3%A7-windows-powershell) · [SaaS iş modeli](https://github.com/olcayto-akbudak/operasyon-risk-platformu/blob/main/docs/SAAS_IS_MODELI.md)

## Odak alanlarım

| Alan | Çalıştığım konular |
| --- | --- |
| **İş ve sistem analizi** | Gereksinimlerin netleştirilmesi, süreç analizi, test senaryoları, hata tespiti ve paydaş iletişimi |
| **ERP ve e-Dönüşüm** | ERP modülleri, e-Fatura / e-İrsaliye süreçleri, UBL/XML, GİB ve özel entegratör akışları |
| **Entegrasyon** | REST/SOAP API, Postman, Swagger/OpenAPI, kimlik doğrulama, asenkron işlem ve hata senaryoları |
| **Veri analizi** | SQL, Python, Pandas, Power BI, raporlama ve karar desteği |

## Seçilmiş çalışmalarım

**LAB** etiketli çalışmalar sentetik senaryolar kullanan, testleri ve teknik belgeleri açık mühendislik laboratuvarlarıdır; canlı ürün değildir. Hepsini [laboratuvarlar sayfasında](https://olcayto-akbudak.github.io/projeler.html) inceleyebilirsiniz.

### e-Fatura ve e-Dönüşüm

| Proje | Ne yapıyor? |
| --- | --- |
| [UBL XML iş kuralı motoru](https://github.com/olcayto-akbudak/ubl-business-rule-engine) · **LAB** | XML okunabilir olsa bile miktar, para birimi, vergi ve toplam tutarsızlıklarını saptar |
| [e-Fatura doğrulama kapsamı](https://github.com/olcayto-akbudak/efatura-dogrulama-kapsami) | GİB doğrulama kurallarının kapsamını 57 hata senaryosuyla inceler · [Vaka notu](https://olcayto-akbudak.github.io/notlar/efatura-xml-dogrulama.html) |
| [Fatura gönderiminde toparlanma](https://github.com/olcayto-akbudak/invoice-outbox-recovery) · **LAB** | Gönderim sırasında sistem çökerse aynı faturanın ikinci kez oluşmasını önlemeyi ele alır · [İlgili not](https://olcayto-akbudak.github.io/notlar/efatura-timeout-tekrar-gonderim.html) |
| [Fatura olay kaydı ve replay](https://github.com/olcayto-akbudak/invoice-event-replay) · **LAB** | HMAC zinciri ve durum makinesiyle olay geçmişindeki değişiklikleri ve geçersiz geçişleri saptar |

### ERP, süreç ve finans

| Proje | Ne yapıyor? |
| --- | --- |
| [Satın alma–ödeme süreç madenciliği](https://github.com/olcayto-akbudak/p2p-surec-madenciligi) | SAP olay günlüğünde bekleme sürelerini ve kontrol istisnalarını inceler · [Vaka notu](https://olcayto-akbudak.github.io/notlar/p2p-surec-madenciligi.html) |
| [Ödeme ve fatura mutabakatı](https://github.com/olcayto-akbudak/payment-ledger-reconciliation) · **LAB** | Kısmi ödeme, çoklu referans, ücret ve iadeleri kuruş bazında izler |
| [Süreç uygunluk analizi](https://github.com/olcayto-akbudak/process-conformance-miner) · **LAB** | Petri net token replay ile zorunlu adımların atlanıp atlanmadığını ölçer |
| [Çok kademeli stok ve kapasite](https://github.com/olcayto-akbudak/multi-echelon-inventory) · **LAB** | Talebi sınırlı merkez kapasitesi, teslim süresi ve yoldaki stokla birlikte değerlendirir |

### Entegrasyon ve veri mühendisliği

| Proje | Ne yapıyor? |
| --- | --- |
| [CDC ve SCD2 veri ambarı](https://github.com/olcayto-akbudak/cdc-scd2-warehouse) · **LAB** | Geç veya sırasız gelen olaylardan doğru tarihsel görünümü oluşturur |
| [API sözleşmesi analizi](https://github.com/olcayto-akbudak/api-contract-evolution) · **LAB** | API değişikliğinin mevcut istemcileri bozup bozmayacağını önceden değerlendirir |
| [Retry fırtınası simülatörü](https://github.com/olcayto-akbudak/retry-storm-simulator) · **LAB** | Kesinti sırasında yeniden deneme politikalarının kapasite ve gecikmeye etkisini karşılaştırır |

### Veri analizi ve SQL

| Proje | Ne yapıyor? |
| --- | --- |
| [Zamansal churn risk modeli](https://github.com/olcayto-akbudak/temporal-churn-risk) · **LAB** | Gelecekteki etiketlerin eğitim verisine sızmasını önleyerek müşteri riskini skorlar |
| [E-ticaret abonelik churn analizi](https://github.com/olcayto-akbudak/ecommerce-subscription-churn-sql) | SQL ile müşteri kaybı, MRR kaybı ve cohort analizi |
| [Perakende satış analizi](https://github.com/olcayto-akbudak/retail-sales-sql-analysis) | SQL Server ile satış performansı ve müşteri davranışı analizi |
| [Amazon satış raporları](https://github.com/olcayto-akbudak/amazon-sql-reporting) | Satış, kategori ve müşteri davranışı için SQL raporları |
| [Veri temizleme hattı](https://github.com/olcayto-akbudak/data-cleaning-pipeline-pandas) | Pandas ile eksik değer, aykırı değer ve iş kuralı kontrolleri |
| [TCMB temel veriler analizi](https://github.com/olcayto-akbudak/tcmb-temel-veriler-analizi-2020-2025) | 2020–2025 aylık ekonomik göstergelerinin Python ile incelenmesi |

**[Tüm herkese açık projelerimi görüntüle →](https://github.com/olcayto-akbudak?tab=repositories)**

## Nasıl çalışırım?

`İş ihtiyacı → Süreç ve veri analizi → Teknik gereksinim → Test ve doğrulama → İyileştirme`

Kod ve araçlar benim için amaç değil; doğru soruyu sormak, doğru veriyi kullanmak ve ekiplerin uygulayabileceği bir çözüm ortaya koymak için kullandığım araçlar.

## İletişim

akbudakolcaytoibrahim@gmail.com
