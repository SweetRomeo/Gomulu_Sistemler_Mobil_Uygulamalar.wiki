# GÖMÜLÜ SİSTEMLER İLE MOBİL UYGULAMALAR

## 1. STM32 Çalışma Prensibi

STM32 mikrodenetleyici için yazılan kod bir HC-06 Bluetooth modülü ve bir ultrasonik sensör 
kullanarak belirli bir mesafedeki bir kişiyi tespit eder ve kişi tespit edildiğinde Bluetooth 
üzerinden telefona veri gönderir. 

### 1.1. Kütüphane ve Değişkenlerin Tanımlanması:
* Gerekli kütüphaneler dahil edilir. Bu durumda, "SoŌwareSerial" kütüphanesi Bluetooth modülü ile ileƟşim kurmak için kullanılır.
* HC-06 Bluetooth modülünün RX ve TX hatlarına STM32'nin PA9 ve PA10 pinleri atanır. 
* Ultrasonik sensörün trig ve echo pinleri STM32'nin PG11 ve PG10 pinlerine atanır. 
* Buton girişi için PA0 pinini, LED çıkışı için ise PG13 pinini kullanırız. Mesafe ölçümleri için, buzzer kontrolü için ve sistem modlarını kontrol etmek için kullanılan değişkenler tanımlanır.

### 1.2. Başlangıç Ayarları: 
* 'setup()' fonksiyonu içerisinde seri haberleşme başlatılır.
* Gerekli pinlerin giriş ve çıkış olarak ayarlanır. 
* LED ve buzzer ilk olarak düşük (kapalı) duruma getirilir.

### 1.3. Ana Döngü İşlemleri: 
* 'loop()' fonksiyonu, Bluetooth üzerinden gelen verileri kontrol eder. 
* 'a' karakteri alındığında güvenli mod devre dışı bırakılır, LED ve buzzer akƟfleşƟrilir.
* 's' karakteri alındığında güvenli mod akƟfleşƟrilir ve LED ile buzzer kapaƨlır.
* Ultrasonik sensör taraķndan ölçülen mesafe belirli bir değerden (bu durumda 15 cm) küçükse, Bluetooth üzerinden bir veri gönderilir ve LED'in durumu değişƟrilir.
* Eğer güvenli mod akƟf değilse, alarm modu akƟf hale geƟrilir.
* Eğer alarm modu akƟfse veya güvenli mod pasifse, buzzer akƟf hale geƟrilir.
### 1.4. Mesafe Ölçümü: 
* 'mesureDist()' fonksiyonu, ultrasonik sensörün mesafeyi ölçmek için kullanılır. 
* Sinyal göndermek için trigPin yüksek duruma geƟrilir ve ardından düşük duruma geƟrilir.
* EchoPin'in aldığı süre, ses dalgasının gidiş-dönüş süresine dayalı olarak mesafeyi hesaplamak için kullanılır. 
* Bu hesaplanan mesafe değeri geri döndürülür.

## 2. Uygulama Çalışma Prensibi
