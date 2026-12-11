# Product Catalog Service

## İçindekiler
- [1. Özet](#1-özet)
- [2. Problem ve amaç](#2-problem-ve-amaç)
- [3. Kapsam](#3-kapsam)
- [4. Mimari](#4-mimari)
  - [4.1 Genel yapı](#41-genel-yapı)
  - [4.2 Sunucu](#42-sunucu)
  - [4.3 Sunucu veritabanı](#43-sunucu-veritabanı)
- [5. Temel akışlar](#5-temel-akışlar)
  - [5.1 Ürün ekleme](#51-ürün-ekleme)
  - [5.2 Kategoriye göre filtreleme](#52-kategoriye-göre-filtreleme)
- [6. Teknoloji](#6-teknoloji)
- [7. Önemli tasarım kararları](#7-önemli-tasarım-kararları)
- [8. Terimler](#8-terimler)

## 1. Özet
- Proje, ürünleri ve kategorilerini yöneten bir REST API servisidir.
- API'yi kullanan uygulamalar ve geliştiriciler ürünleri ekler, listeler, günceller, siler ve kategoriye göre süzer.

## 2. Problem ve amaç
- Ürün bilgisi ve kategori eşleşmeleri tek yerde tutulmadığında ürünleri yönetmek ve kategoriye göre bulmak zorlaşır.
- Amaç, ürün kataloğunu küçük bir mikroservis olarak sunmak, girişleri doğrulamak ve hataları tek biçimde döndürmektir.

## 3. Kapsam
- Servis tüm ürünleri listeler.
- Servis bir ürünü kimliğine göre getirir.
- Servis yeni ürün ekler; ürünle birlikte gelen kategorileri de kaydeder.
- Servis var olan bir ürünü günceller.
- Servis bir ürünü siler ve başarı mesajı döndürür.
- Servis ürünleri kategori adına göre süzer; kategori adındaki büyük ve küçük harf farkını ürün sorgusunda yok sayar.
- Servis ürün adı, fiyatı, açıklaması ve kategori adları için giriş doğrulaması yapar.
- Servis tüm hataları aynı JSON yanıt biçimiyle döndürür.
- Servis API'yi tarayıcıdan denemeye izin veren etkileşimli bir dokümantasyon sayfası sunar.
- Servis ürün eklerken, güncellerken ve süzerken kullanılan servis katmanı ve controller için birim testleri içerir.

## 4. Mimari

### 4.1 Genel yapı
Dışarıdan gelen bir istemci sunucuya HTTP isteği gönderir. Sunucu isteği doğrular, iş kurallarını uygular ve verileri sunucu veritabanında okur ya da yazar. Sonucu JSON olarak istemciye döndürür.

```mermaid
flowchart LR
    C["İstemci"] -->|"HTTP isteği"| S["Sunucu"]
    S -->|"JSON yanıt"| C
    S -->|"okuma ve yazma"| D["Sunucu veritabanı"]
```

- **İstemci:** API'yi çağıran uygulama ya da etkileşimli dokümantasyon sayfasıdır; bu proje istemci kodu içermez.
- **Sunucu:** Ürün kataloğu isteklerini karşılar ve tüm iş kurallarını yürütür.
- **Sunucu veritabanı:** Ürünleri, kategorileri ve aralarındaki eşleşmeleri saklar.
- **İletişim:** İstemci ile sunucu HTTP üzerinden JSON taşır; sunucu veritabanına JDBC (Java'nın veritabanı bağlantı arayüzü) ile bağlanır. Tüm adresler `/api` ön ekiyle başlar.

### 4.2 Sunucu
Sunucu bir isteği önce controller'da (HTTP isteklerini karşılayan katman) alır ve girişi doğrular. Servis katmanı iş kurallarını uygular, mapper (veri biçimi dönüştürücü) ürün ile DTO'yu (veri aktarım nesnesi) birbirine çevirir ve repository (veri erişim katmanı) veritabanına sorgu gönderir. Hata oluşursa hata yakalayıcı hatayı ortak yanıt biçimine çevirir.

```mermaid
flowchart TB
    CT["Controller"] -->|"iş çağrısı"| SV["Servis katmanı"]
    CT -->|"adres açıklamaları"| DK["API dokümantasyonu"]
    SV -->|"DTO ve ürün"| MP["Mapper"]
    SV -->|"sorgu"| RP["Repository"]
    MP -->|"kategori arama"| RP
    CT -->|"doğrulama hatası"| EH["Hata yakalayıcı"]
    SV -->|"iş hatası"| EH
```

- **Controller:** Sunucu ürün listeleme, getirme, ekleme, güncelleme, silme ve kategoriye göre süzme adreslerini sunar.
- **Controller:** Sunucu ekleme ve güncelleme gövdesini girişte doğrular.
- **API dokümantasyonu:** Sunucu controller adreslerindeki açıklamalardan ve proje bilgisinden (başlık, sürüm, açıklama, iletişim) OpenAPI biçiminde bir API tanımı üretir. Aynı tanımı Swagger UI adlı etkileşimli sayfada gösterir; kullanıcı adresleri bu sayfadan dener.
- **Servis katmanı:** Sunucu kimliği sıfırdan büyük olmayan istekleri geçersiz sayar ve kayıt bulunamazsa hata fırlatır.
- **Servis katmanı:** Sunucu ekleme, güncelleme ve silmeyi tek bir işlem (transaction) içinde yürütür.
- **Mapper:** Sunucu ürünü yanıt DTO'suna çevirir; gelen DTO'yu ürüne çevirirken her kategori adını veritabanında arar, yoksa yeni kategori olarak kaydeder.
- **Repository:** Sunucu ürünler ve kategoriler için kayıt işlemlerini yapar; ürünleri kategori adına göre, büyük ve küçük harf ayırmadan sorgular.
- **Hata yakalayıcı:** Sunucu doğrulama hatası, bozuk JSON, yanlış parametre türü ve bilinmeyen adres için 400, 404 ya da 405 döndürür.
- **Hata yakalayıcı:** Sunucu servisten gelen iş hatalarını 404 ile, beklenmeyen hataları 500 ile döndürür; her yanıt durum kodunu, adresi, zamanı ve mesajı taşır.

### 4.3 Sunucu veritabanı
Veritabanı ilişkisel bir veritabanıdır; sunucu tabloları açılışta gerektiğinde oluşturur ve günceller. Bir ürün birden çok kategoriye, bir kategori birden çok ürüne bağlanabilir.

```mermaid
erDiagram
    URUN }o--o{ KATEGORI : "kategoriyle eşleşir"
    URUN {
        Long id
        String name
        Double price
        String description
    }
    KATEGORI {
        Long id
        String name
    }
```

- **Ürün:** Sunucu her ürünün adını, fiyatını ve açıklamasını saklar; ad ve fiyat boş olamaz, açıklama boş olabilir; kayıt ürün silinince silinir.
- **Kategori:** Sunucu her kategorinin adını saklar; ad boş olamaz ve benzersizdir; kategori ürün silinince silinmez.
- **Ürün kategori eşleşmesi:** Sunucu hangi ürünün hangi kategoriye bağlı olduğunu ayrı bir eşleşme tablosunda tutar.
- **Bütünlük ve şema:** Sunucu şemayı açılışta otomatik günceller; kimlikler veritabanı tarafından üretilir.

## 5. Temel akışlar

### 5.1 Ürün ekleme
İstemci kategorileriyle birlikte yeni bir ürün gönderir.

```mermaid
sequenceDiagram
    participant C as İstemci
    participant S as Sunucu
    participant D as Sunucu veritabanı
    C->>S: ürün ve kategori adları
    S->>S: girişi doğrula
    S->>D: kategori adını ara
    D-->>S: kategori ya da boş
    S->>D: yeni kategoriyi kaydet
    S->>D: ürünü kaydet
    D-->>S: kaydedilen ürün
    S-->>C: ürün bilgisi
```

- Sunucu doğrulama başarısız olursa servis katmanına geçmeden 400 döndürür.
- Sunucu veritabanında bulunmayan kategori adlarını yeni kategori olarak kaydeder; kategori adı aramasında büyük ve küçük harf ayrımı veritabanının karşılaştırma kuralına bağlıdır.
- Güncelleme akışı bunun gibi işler; fark olarak sunucu önce ürünün var olduğunu denetler, yeni ürünü eski kimlikle kaydeder ve ürün yoksa 404 döndürür.

### 5.2 Kategoriye göre filtreleme
İstemci bir kategori adı verir ve o kategorideki ürünleri ister.

```mermaid
sequenceDiagram
    participant C as İstemci
    participant S as Sunucu
    participant D as Sunucu veritabanı
    C->>S: kategori adı
    S->>D: kategoriyi ada göre ara
    D-->>S: kategori ya da boş
    S->>D: kategorideki ürünleri sorgula
    D-->>S: ürün listesi
    S-->>C: ürün listesi
```

- Sunucu ad boşsa geçersiz giriş hatası verir.
- Sunucu kategori bulunamazsa ya da kategoride ürün yoksa 404 döndürür.

## 6. Teknoloji
- **Java 17 ve Spring Boot 3.2.2:** Sunucuyu ve REST adreslerini kurar.
- **Spring Data JPA ve Hibernate:** Ürün ve kategori verisini veritabanına eşler.
- **MySQL:** Ürünleri ve kategorileri saklar.
- **Hibernate Validator:** DTO alanlarının giriş doğrulamasını yapar.
- **Lombok:** Getter, setter ve yapıcı metot kodunu üretir.
- **Springdoc OpenAPI ve Swagger UI:** API tanımını üretir ve etkileşimli deneme sayfasını sunar.
- **JUnit ve Mockito:** Birim testlerini yazmak için kullanılır.
- **Maven:** Projeyi derler ve bağımlılıkları yönetir.

## 7. Önemli tasarım kararları
- Ekleme ve güncelleme için ayrı bir giriş DTO'su, yanıt için ayrı bir DTO kullanılır; böylece istemciye veritabanı varlıkları doğrudan açılmaz.
- Kategoriler ürün kaydedilirken ada göre aranır ve yoksa oluşturulur; kategori adı benzersiz tutulur.
- Tüm hatalar tek bir merkezi yakalayıcıdan, aynı yanıt biçimiyle döner; böylece istemci hataları aynı yapıda okur.
- Servis katmanından fırlatılan iş hataları 404 olarak döner; geçersiz kimlik hatası da bu yolla aynı koda gider.
- Veritabanı şeması uygulama açılışında otomatik güncellenir.
- Servis ve controller katmanları arayüz arkasında tutulur.

## 8. Terimler
| Bizim ad | Standart ad | Açıklama |
|---|---|---|
| DtoProductIU | Request DTO | Ürün eklerken ve güncellerken gelen veri nesnesi. |
| DtoProduct | Response DTO | Ürünü istemciye döndüren veri nesnesi. |
| DTO | Data Transfer Object | Katmanlar arasında taşınan düz veri nesnesi. |
| BaseException | Domain exception | Servis katmanının iş hatası için fırlattığı hata türü. |
| Exceptionn | Error detail | Hata yanıtındaki adres, zaman ve mesaj bilgisini taşıyan sınıf. |
| Swagger UI | Swagger UI | API tanımını gösteren ve adresleri tarayıcıdan denemeye izin veren sayfa. |
| OpenAPI | OpenAPI | API adreslerini makine tarafından okunur biçimde anlatan standart tanım. |
| Controller | Controller | HTTP isteklerini karşılayan katman. |
| Repository | Repository | Veritabanı erişim katmanı. |
