# Product Catalog Service

Ürünleri ve kategorilerini yöneten, API'yi kullanacak geliştiriciler için hazırlanmış bir REST servisidir.

## 📖 Genel bakış
- Servis ürünleri ve kategorilerini MySQL veritabanında saklar.
- Ürün ekleme, listeleme, kimliğe göre getirme, güncelleme ve silme işlemlerini sunar.
- Ürünleri kategori adına göre süzer.
- Giriş verilerini doğrular ve hataları tek biçimli JSON yanıtla döndürür.
- API'yi tarayıcıdan denemek için etkileşimli bir dokümantasyon sayfası (Swagger UI) sunar.

## 📑 İçindekiler
- [Gereksinimler](#-gereksinimler)
- [Kurulum](#-kurulum)
- [Çalıştırma](#-çalıştırma)
- [Yapılandırma](#-yapılandırma)
- [Test](#-test)
- [Proje yapısı](#-proje-yapısı)

## 🧰 Gereksinimler
- Elle çalıştırma için: JDK 17 ve MySQL (varsayılan adres `localhost:3306`).
- Maven kurmak gerekmez; depodaki `mvnw` (Windows'ta `mvnw.cmd`) kullanılır.
- Testler için: JDK 17. `ProductCatalogServiceApplicationTests` uygulama bağlamını açtığı için MySQL de çalışıyor olmalıdır.

## 📦 Kurulum
```sh
git clone https://github.com/MuhammedOrhantekin/ProductCatalogService.git
cd ProductCatalogService
```

## 🚀 Çalıştırma
### Elle, parça parça
1. **Veritabanı** (bir kez): MySQL'de servisin kullanacağı boş veritabanını oluşturur.
```sql
CREATE DATABASE product_catalog;
```
2. **Veritabanı ayarı** (bir kez): `src/main/resources/application.properties` dosyasında kullanıcı adı ve parolayı kendi MySQL hesabına göre değiştirir.
```properties
spring.datasource.username=<kullanıcı>
spring.datasource.password=<parola>
```
3. **Sunucu** (ayrı terminalde): Servisi başlatır; tabloları ilk açılışta kendisi oluşturur.
```sh
./mvnw spring-boot:run
```
- Servis `http://localhost:8080/api` adresinde çalışır.
- API dokümantasyon sayfası `http://localhost:8080/api/swagger-ui/index.html` adresindedir.

## ⚙️ Yapılandırma
- `spring.datasource.url`: Veritabanı bağlantı adresi. Varsayılan `jdbc:mysql://localhost:3306/product_catalog`.
- `spring.datasource.username` ve `spring.datasource.password`: Veritabanı hesabı. Dosyada kayıtlı değerleri kendi hesabınla değiştir.
- `server.servlet.context-path`: Tüm adreslerin ön eki. Varsayılan `/api`.
- `springdoc.swagger-ui.path` ve `springdoc.api-docs.path`: Dokümantasyon sayfasının ve API tanımının yolu.
- `spring.jpa.hibernate.ddl-auto`: Tabloların açılışta oluşturulma biçimi. Varsayılan `update`.

Ayarların hepsi `src/main/resources/application.properties` dosyasındadır.

## 🧪 Test
```sh
./mvnw test
```

## 🗂️ Proje yapısı
- `src/main/java/.../controller/`: HTTP adreslerini sunan katman.
- `src/main/java/.../service/`: İş kurallarını yürüten katman.
- `src/main/java/.../repository/`: Veritabanı erişim katmanı.
- `src/main/java/.../model/`: Ürün ve kategori veritabanı varlıkları.
- `src/main/java/.../dto/`: İstek ve yanıt veri nesneleri.
- `src/main/java/.../mapper/`: Varlık ile veri nesnesi dönüştürücüsü.
- `src/main/java/.../handler/` ve `exception/`: Ortak hata yanıtı ve hata türleri.
- `src/main/java/.../config/`: API dokümantasyon bilgileri.
- `src/main/java/.../util/`: Testlerde kullanılan örnek veri üreticisi.
- `src/test/`: Servis ve controller testleri.
