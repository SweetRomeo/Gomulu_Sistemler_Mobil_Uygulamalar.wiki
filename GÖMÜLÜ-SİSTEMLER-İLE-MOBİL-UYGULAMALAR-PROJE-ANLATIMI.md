## 1. Projenin Amacı ve Özeti 
Projede, STM32 mikrodenetleyici, HC-06 Bluetooth modülü ve bir ultrasonik sensör kullanılarak belirli bir mesafedeki bir kişiyi tespit eden bir sistem tasarlanmıştır. 
Kişi tespit edildiğinde, sistem Bluetooth üzerinden telefona veri gönderilmektedir. Sistem, kullanıcının Bluetooth'a bağlan tuşuna bastığında, bluetooth cihazlarını listelemekte ve kullanıcının seçim yapmasını beklemektedir. 
Seçilen cihaza bağlanma işlemi gerçekleştirilir ve 'Bağlı Değil' ifadesi 'Bağlandı' ifadesine dönüşür. Kullanıcı 'Bağlanmayı Kes' tuşuna bastığında ise Bluetooth bağlantısı kesilmektedir.
Sistem içerisinde iki adet zamanlayıcı bulunmaktadır. İlk zamanlayıcı, bluetooth üzerinden veri gelip gelmediğini kontrol etmek ve alarm durumlarında ses çalmayı başlatmak veya durdurmak için kullanılmaktadır. 
İkinci zamanlayıcı ise, bir mesaj gönderildikten sonra aynı mesajın tekrar gönderilmesini engellemek ve otomatik sınırlamak için; sistem, gelen mesajları okuma ve mesaj gönderme işlemlerini gerçekleştirmek için texting özelliğini kullanmaktadır. 
Bu işlev, SendSMS fonksiyonu tarafından yerine getirilmektedir. Bu fonksiyon, global değişkenler aracılığıyla telefon numarası ve mesajı alır ve mesaj gönderme işlemini gerçekleştirmektedir.
Sistem, geliştirme aşamasını kolaylaştırmak için bazı tuşlar eklenmektedir. Bunlar arasında manuel mesaj gönderme tuşu, güvenli modu sırlama tuşu, manuel alarmı açma tuşu ve manuel alarmı kapatma tuşları bulunmaktadır.

## 2. STM32 Çalışma Prensibi

STM32 mikrodenetleyici için yazılan kod bir HC-06 Bluetooth modülü ve bir ultrasonik sensör 
kullanarak belirli bir mesafedeki bir kişiyi tespit eder ve kişi tespit edildiğinde Bluetooth 
üzerinden telefona veri gönderir. 

### 2.1. Kütüphane ve Değişkenlerin Tanımlanması:
* Gerekli kütüphaneler dahil edilir. Bu durumda, "SoftwareSerial" kütüphanesi Bluetooth modülü ile iletşim kurmak için kullanılır.
* HC-06 Bluetooth modülünün RX ve TX hatlarına STM32'nin PA9 ve PA10 pinleri atanır. 
* Ultrasonik sensörün trig ve echo pinleri STM32'nin PG11 ve PG10 pinlerine atanır. 
* Buton girişi için PA0 pinini, LED çıkışı için ise PG13 pinini kullanırız. Mesafe ölçümleri için, buzzer kontrolü için ve sistem modlarını kontrol etmek için kullanılan değişkenler tanımlanır.

### 2.2. Başlangıç Ayarları: 
* 'setup()' fonksiyonu içerisinde seri haberleşme başlatılır.
* Gerekli pinlerin giriş ve çıkış olarak ayarlanır. 
* LED ve buzzer ilk olarak düşük (kapalı) duruma getirilir.

### 2.3. Ana Döngü İşlemleri: 
* 'loop()' fonksiyonu, Bluetooth üzerinden gelen verileri kontrol eder. 
* 'a' karakteri alındığında güvenli mod devre dışı bırakılır, LED ve buzzer aktifleştrilir.
* 's' karakteri alındığında güvenli mod aktfleştirilir ve LED ile buzzer kapatılır.
* Ultrasonik sensör tarafından ölçülen mesafe belirli bir değerden (bu durumda 15 cm) küçükse, Bluetooth üzerinden bir veri gönderilir ve LED'in durumu değiştirilir.
* Eğer güvenli mod aktif değilse, alarm modu aktif hale getirilir.
* Eğer alarm modu aktifse veya güvenli mod pasifse, buzzer aktif hale getirilir.

### 2.4. Mesafe Ölçümü: 
* 'mesureDist()' fonksiyonu, ultrasonik sensörün mesafeyi ölçmek için kullanılır. 
* Sinyal göndermek için trigPin yüksek duruma geƟrilir ve ardından düşük duruma geƟrilir.
* EchoPin'in aldığı süre, ses dalgasının gidiş-dönüş süresine dayalı olarak mesafeyi hesaplamak için kullanılır. 
* Bu hesaplanan mesafe değeri geri döndürülür.

### 2.5 STM32 Kullanılırken Dikkat Edilmesi Gerekenler

* Gerekli kütüphaneler dahil edilmeli ve değişkenler doğru bir şekilde tanımlanmalıdır.
* Gerekli pinlerin giriş ve çıkış olarak ayarlanması gerekmektedir.
* Sistem; kullanıcı "Bluetooth'a Bağlan" tuşuna bastığında, .BeforePicking fonksiyonunu aktif hale getirerek bluetooth cihazları listelenmelidir.

## 3. Uygulama Çalışma Prensibi
### 3.1. 	Bluetooth Bağlantı İşlemleri
Sistem, kullanıcı Bluetooth'a Bağlan tuşuna (Bluetooth_device_listing) bastığında, .BeforePicking fonksiyonunu aktifleştirerek bluetooth cihazlarını listelemektedir. Listelenen cihazlar arasından bir seçim yapıldığında, bu cihaza bağlanma işlemi gerçekleşir ve 'Bağlı Değil' (Statelabel) ifadesi 'Bağlandı' ifadesine dönüşerek mavi renkte gösterilir. Kullanıcı 'Bağlantıyı Kes' tuşuna (Disconnect_button) bastığında ise Bluetooth bağlantısı kesilir, Statelabel metni 'Bağlı Değil' olarak güncellenir ve bu ifade kırmızı renkte gösterilir.
### 3.2. 	Zamanlayıcı (Timer) Kullanımı
Sistem içerisinde iki adet zamanlayıcı bulunmaktadır. İlk zamanlayıcı, bluetooth üzerinden veri gelip gelmediğini kontrol etmek ve alarm durumlarında ses çalmayı başlatmak veya durdurmak için kullanılır. Bu zamanlayıcının tetikleme süresi 100 milisaniyedir. İkinci zamanlayıcı ise, bir mesaj gönderildikten sonra aynı mesajın tekrar gönderilmesini engellemek ve otomatik sıfırlamak için kullanılır. Bu zamanlayıcının tetikleme süresi 1.000.000 milisaniye, yani yaklaşık 17 dakikadır.
### 3.3. 	Mesajlaşma (Texting) Özelliği
Sistem, gelen mesajları okuma ve mesaj gönderme işlemlerini gerçekleştirmek için texting özelliğini kullanır. Bu işlev, SendSMS fonksiyonu tarafından yerine getirilir. Bu fonksiyon, global değişkenler aracılığıyla telefon numarası ve mesajı alır ve mesaj gönderme işlemini gerçekleştirir. Ardından, bu mesajı belirtilen telefon numarasına gönderir ve kullanıcının sistemin bir hareket tespit ettiği hakkında mesajla geri bildirim yapmasını talep eder: "Someone entered your house! If it is you: (1) or it is not you (2) answer this with number only." Mesajın gönderildiği bilgisini "message_text" adlı metin alanına yazdırır ve bu metnin rengini yeşile çevirir.
### 3.4. 	Zamanlayıcı-1 (Timer1) Detayları
Timer1, kodun ana kısmını oluşturur. Sürekli olarak bağlandığı bluetooth cihazından gelen verinin "k" harfi olup olmadığını kontrol eder. Eğer gelen veri "k" ise ve sms gönderme kilidi açık ise, mesaj gönderme işlemi gerçekleştirilir. Ancak, SMS gönderme kilidi kapalı ise, sistem yalnızca alarm moduna geçer ve bir geri bildirim gelene kadar bluetooth üzerinden veri almayı durdurur. Alınan veriye göre, "inputtext" metnini belirli renklere dönüştürür:
* Yeşil: Veri alındı ve alınan veri "k"
* Kırmızı: Veri alındı ancak alınan veri "k" harfi değil
* Sarı: Veri alınamadı
Eğer alarm modu veya güvenli mod değişkenlerinde bir değişiklik olursa, manuel müdahale veya SMS geri bildirimi dışında bir durumda sistem veri almayı durdurur.
### 3.5. 	SMS Geri Bildirim İşlemleri
Texting özelliğinin alt birimi olan .MessageReceived kısmı, SMS geri bildirim işlemlerini gerçekleştirir. Bu fonksiyon, bir mesaj alındığında aktif hale gelir ve mesajın okunmasını, ve okunan mesaja göre işlemler yapılmasını sağlar. Fonksiyon, öncelikle telefon numarasının global telefon numarası ile aynı olup olmadığını kontrol eder. Eğer numaralar aynı ise ve gelen mesajın içeriğinde kullanıcının ya da bir yakınının evde olduğunu belirten seçenek (1) seçilmişse, closealarmmode fonksiyonu çağrılır ve bluetooth üzerinden "s" harfi gönderilerek alarm kapatılır. Eğer gelen mesajda giren kişinin kullanıcı olmadığını belirten seçenek (2) seçilmişse, openalarmmode fonksiyonu çağrılır, bluetooth üzerinden "a" harfi gönderilir ve alarm çalmaya başlar.
## 4.	Sistemdeki Ek Özellikler
Sistemin geliştirme aşamasını kolaylaştırmak için bazı tuşlar eklenmiştir. Bunlar arasında manuel mesaj gönderme tuşu, güvenli modu sıfırlama tuşu, manuel alarmı açma tuşu ve manuel alarmı kapatma tuşları bulunur. Bu tuşlar, anlatılan işlevlerin direkt olarak tetiklenmesini sağlar ve bu sayede geliştirme sürecine katkıda bulunur.
## 5.	Devre Şeması
![Devre Şeması](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_1.jpg)

### 5.1. Devre Elemanları

#### 5.1.1. STM32F429I-DISC1

STM32F429 mikrodenetleyici, STMicroelectronics tarafından üretilen yüksek performanslı bir Arm Cortex-M4 32-bit RISC çekirdeği üzerinde çalışan bir mikrodenetleyici ailesidir. 180 MHz'ye kadar çalışabilir ve dahili FPU (Floating Point Unit) içerir, bu da işlemciye karmaşık matematiksel hesaplamaları hızlı ve verimli bir şekilde gerçekleştirme yeteneği sağlar.
STM32F429 1 ila 2 MB dahili Flash belleğe, 256KB dahili SRAM'e, gelişmiş DMA (Direct Memory Access) özelliklerine, çeşitli timerlar ve interruptlara, geniş bir aralıkta USB OTG, CAN, I2C, SPI, UART/USART, SDIO ve Ethernet dahil olmak üzere hızlı ve esnek iletişim arabirimlerine, grafik işleme yetenekleri için bir LCD-TFT kontrolörü ve Chrom-ART Accelerator'a, düşük güç tüketimi ve yüksek enerji verimliliği için çeşitli güç tasarrufu modlarına,
mikrodenetleyicinin daha fazla bellek eklemesini sağlayan dış bellek arabirimine, ADC, DAC ve op-amp'ler dahil olmak üzere çeşitli analog bileşenlere sahiptir. 
Bunun dışında STM32F429, endüstriyel kontrol, medikal uygulamalar, IoT projeleri ve daha birçok alanda geniş bir uygulama yelpazesi sunar. Bu projede ise bir HC-06 Bluetooth modülü ve bir ultrasonik sensör kullanarak belirli bir mesafedeki bir kişiyi tespit edecek ve kişi tespit edildiğinde Bluetooth üzerinden telefona veri gönderecek bir sistem tasarlanmıştır. 

![STM32F429](https://github.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/blob/bee053a0e3a0c10a40716f4d41dd20a8d097055e/media/photo_12.png)
#### 5.1.2. Bluetooth Modülü
![Bluetooth Modülü](https://github.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/blob/bee053a0e3a0c10a40716f4d41dd20a8d097055e/media/photo_13.jpg)
#### 5.1.3. Mesafe Sensörü
![Mesafe Sensörü](https://github.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/blob/bee053a0e3a0c10a40716f4d41dd20a8d097055e/media/photo_14.jpg)
#### 5.1.4. Buzzer
![Buzzer](https://github.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/blob/bee053a0e3a0c10a40716f4d41dd20a8d097055e/media/photo_15.jpg)

## 6.	Uygulama Arayüzü
### 6.1. 	Arayüz tasarım kısmı
![MIT App İnventor 2 Tasarım Kısmı](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_2.jpg)
### 6.2. 	Uygulamanın kullanımdaki arayüzü
![Uygulama Tasarım Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_3.jpg)
## 7.	Uygulama Kodları
### 7.1.	Bluetooth bağlanma ve bağlantıyı kesme butonları
![Uygulama Kod Kısmı Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_4.jpg)
### 7.2.	Alarm fonksiyonları
![Uygulama Kod Kısmı Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_5.jpg)
### 7.3.	SMS alma ve SMS ile işlem yapma fonksiyonu
![Uygulama Kod Kısmı Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_6.jpg)
### 7.4.	Ana timer fonksiyonu
![Uygulama Kod Kısmı Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_7.jpg)
### 7.5.	Global veriler
![Uygulama Kod Kısmı Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_8.jpg)
### 7.6.	Geliştirici butonları ve özellikleri
![Uygulama Kod Kısmı Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_9.jpg)
### 7.7.	Güvenli modu sıfırlama fonksiyonu
![Uygulama Kod Kısmı Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_10.jpg)
### 7.8.	SMS gönderme fonksiyonu
![Uygulama Kod Kısmı Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_11.jpg)
/
## 8. Projenin Hedef Kitlesi 

Bu projenin hedef kitlesi, Bluetooth ve mobil uygulamalarla entegre bir alarm sistemi kullanmak isteyen kişilerdir. Bu sistem, kullanıcının Bluetooth'a Bağlan tuşuna basarak çalışmaya başlar ve belirli bir mesafedeki bir kişiyi tespit eder. Kişi tespit edildiğinde, Bluetooth üzerinden telefona veri gönderilir. Bu, evlerini veya iş yerlerini izlemek isteyen bireyler için kullanışlı olabilir. Ayrıca, bu tür bir sistem, belirli bir mesafeye giren kişileri tespit etmek isteyen güvenlik hizmetleri veya benzeri kuruluşlar tarafından da kullanılabilir. Sistem, bir mesaj gelen kutusunu kullanarak kullanıcıya geri bildirim sağlar. Kullanıcı, gelen bir mesajı yanıtlayarak sistemin alarm durumunu kontrol edebilir. Bu sistem, kullanıcıların evlerini veya iş yerlerini izlemelerine yardımcı olacak bir dizi özellik sunar. Örneğin, sistem, bir kişinin belirli bir mesafeye girdiğini tespit eder ve bu bilgiyi kullanıcıya iletir. Kullanıcı, bu bilgiye dayanarak sistemin alarm durumunu kontrol edebilir. Sistem ayrıca, kullanıcının evde olup olmadığını belirlemek için SMS geri bildirimini kullanır. Kullanıcı, bir mesajı yanıtlayarak sistemin alarm durumunu kontrol edebilir. Bu özellik, kullanıcının evde olmadığı durumlarda ek güvenlik sağlar. Sonuç olarak, bu projenin hedef kitlesi, evlerini veya iş yerlerini izlemek ve kontrol etmek isteyen, teknolojiye aşina olan ve mobil uygulamalarla entegre bir alarm sistemi kullanmayı tercih eden bireyler olabilir. Bu kişiler, evlerini veya iş yerlerini izlerken ek güvenlik ve kontrol sağlamak için bu tür bir sistemi kullanabilirler.

## 9. Projenin Akademik Katkıları

Bu proje, STM32 mikrodenetleyici kullanarak mobil uygulamalarla entegre bir alarm sistemi tasarımı üzerine bir çalışmadır. Projenin akademik katkıları, TÜBİTAK 1005 formatında oluşturulmuş bir projeye benzer şekilde, teknoloji ve güvenlik alanlarında önemli bir yer tutar. Çeşitli teknolojik bileşenlerin entegrasyonu ve bu bileşenlerin etkileşimlerinin anlaşılmasına yardımcı olur. 

Proje, STM32 mikrodenetleyicinin çalışma prensiplerini, Bluetooth bağlantı işlemlerini, zamanlayıcı kullanımını, mesajlaşma özelliğini ve SMS geri bildirim işlemlerini detaylı bir şekilde anlatmaktadır. Bu, öğrencilerin ve araştırmacıların bu teknolojileri daha iyi anlamalarına ve kendi projelerinde kullanmalarına yardımcı olabilir. Ayrıca, projede kullanılan ultrasonik sensör ve Bluetooth modülünün entegrasyonu, öğrencilere ve araştırmacılara bu bileşenlerin birlikte nasıl çalıştığını gösterir. Bu, özellikle IoT (Internet of Things) projelerinde kullanılabilecek önemli bir beceridir. Projenin bir diğer önemli akademik katkısı da, bir mobil uygulama arayüzünün nasıl tasarlanacağı ve kodlanacağı konusunda bilgi sağlamasıdır. Bu, öğrencilere ve araştırmacılara, kullanıcı dostu bir arayüz tasarlamak ve bu arayüzü bir mikrodenetleyici ile entegre etmek için gerekli becerileri kazandırabilir. Son olarak, proje ayrıca bir alarm sisteminin nasıl tasarlanacağı ve uygulanacağı konusunda ayrıntılı bilgi sağlar. Bu, güvenlik sistemleri tasarlamak ve uygulamak isteyen öğrencilere ve araştırmacılara değerli bir kaynak olabilir.
