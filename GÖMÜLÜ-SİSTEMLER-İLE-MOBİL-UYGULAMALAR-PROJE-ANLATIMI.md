## 1. Projenin Amacı ve Özeti 
Projede, STM32 mikrodenetleyici, HC-06 Bluetooth modülü ve bir ultrasonik sensör kullanılarak belirli bir mesafedeki bir kişiyi tespit eden bir sistem tasarlanmıştır. 
Kişi tespit edildiğinde, sistem Bluetooth üzerinden telefona veri göndermektedir. Sistem, kullanıcının Bluetooth'a bağlan tuşuna bastığında, bluetooth cihazlarını listelemekte ve kullanıcının seçim yapmasını beklemektedir. 
Seçilen cihaza bağlanma işlemi gerçekleştirilir ve 'Bağlı Değil' ifadesi 'Bağlandı' ifadesine dönüşür. Kullanıcı 'Bağlanmayı Kes' tuşuna bastığında ise Bluetooth bağlantısı kesilir.
Sistem içerisinde iki adet zamanlayıcı bulunmaktadır. İlk zamanlayıcı, bluetooth üzerinden veri gelip gelmediğini kontrol etmek ve alarm durumlarında ses çalmayı başlatmak veya durdurmak için kullanılmaktadır. 
İkinci zamanlayıcı ise, bir mesaj gönderildikten sonra aynı mesajın tekrar gönderilmesini engellemek ve otomatik sınırlamak için; sistem, gelen mesajları okuma ve mesaj gönderme işlemlerini gerçekleştirmek için texting özelliğini kullanmaktadır. 
Bu işlev, SendSMS fonksiyonu tarafından yerine getirilmektedir. Bu fonksiyon, global değişkenler aracılığıyla telefon numarası ve mesajı alır ve mesaj gönderme işlemini gerçekleştirmektedir.
Sistemin, geliştirme aşamasını kolaylaştırmak için bazı tuşlar eklenmektedir. Bunlar arasında manuel mesaj gönderme tuşu, güvenli modu sınırlama tuşu, manuel alarmı açma tuşu ve manuel alarmı kapatma tuşları bulunmaktadır.

## 2. STM32 Çalışma Prensibi

STM32 mikrodenetleyici için yazılan kod bir HC-06 Bluetooth modülü ve bir ultrasonik sensör 
kullanarak belirli bir mesafedeki bir kişiyi tespit eder ve kişi tespit edildiğinde Bluetooth 
üzerinden telefona veri gönderir. 

### 2.1. SoftwareSerial Kütüphanesi

"SoftwareSerial" Arduino programlama ortamında kullanılan bir kütüphanedir. Bu kütüphane, donanım seri portlarından bağımsız olarak seri haberleşme işlevi gerçekleştirmeyi sağlar. Bu sayede, microcontroller'in belirli pinleri seri veri iletimi ve alımı için kullanılabilir.
SoftwareSerial kütüphanesi, özellikle tek bir donanım seri portu olan Arduino Uno gibi cihazlarda kullanılır. Bu cihazlarda, seri port genellikle bilgisayara bağlanmak ve Arduino IDE'den programları yüklemek için kullanılır. Eğer başka bir seri aygıtla da haberleşme gerekiyorsa, SoftwareSerial kütüphanesi devreye girer. SoftwareSerial kütüphanesi sayesinde birden fazla seri port oluşturulabilir, fakat aynı anda yalnızca bir port aktif olabilir.
Bu projede SoftwareSerial kütüphanesi kullanılarak, iki adet pin (RX ve TX) atanmış ve bu pinler üzerinden seri haberleşme yapılmıştır.

### 2.2. Kütüphane ve Değişkenlerin Tanımlanması:
* Gerekli kütüphaneler dahil edilir. Bu durumda, "SoftwareSerial" kütüphanesi Bluetooth modülü ile iletşim kurmak için kullanılır.
* HC-06 Bluetooth modülünün RX ve TX hatlarına STM32'nin PA9 ve PA10 pinleri atanır. 
* Ultrasonik sensörün trig ve echo pinleri STM32'nin PG11 ve PG10 pinlerine atanır. 
* Buton girişi için PA0 pinini, LED çıkışı için ise PG13 pinini kullanırız. Mesafe ölçümleri için, buzzer kontrolü için ve sistem modlarını kontrol etmek için kullanılan değişkenler tanımlanır.

### 2.3. Başlangıç Ayarları: 
* 'setup()' fonksiyonu içerisinde seri haberleşme başlatılır.
* Gerekli pinlerin giriş ve çıkış olarak ayarlanır. 
* LED ve buzzer ilk olarak düşük (kapalı) duruma getirilir.

### 2.4. Ana Döngü İşlemleri: 
* 'loop()' fonksiyonu, Bluetooth üzerinden gelen verileri kontrol eder. 
* 'a' karakteri alındığında güvenli mod devre dışı bırakılır, LED ve buzzer aktifleştrilir.
* 's' karakteri alındığında güvenli mod aktfleştirilir ve LED ile buzzer kapatılır.
* Ultrasonik sensör tarafından ölçülen mesafe belirli bir değerden (bu durumda 15 cm) küçükse, Bluetooth üzerinden bir veri gönderilir ve LED'in durumu değiştirilir.
* Eğer güvenli mod aktif değilse, alarm modu aktif hale getirilir.
* Eğer alarm modu aktifse veya güvenli mod pasifse, buzzer aktif hale getirilir.

### 2.5. Mesafe Ölçümü: 
* 'mesureDist()' fonksiyonu, ultrasonik sensörün mesafeyi ölçmek için kullanılır. 
* Sinyal göndermek için trigPin yüksek duruma getirilir ve ardından düşük duruma getirilir.
* EchoPin'in aldığı süre, ses dalgasının gidiş-dönüş süresine dayalı olarak mesafeyi hesaplamak için kullanılır. 
* Bu hesaplanan mesafe değeri geri döndürülür.

### 2.6 STM32 Kullanılırken Dikkat Edilmesi Gerekenler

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

STM32F429, STMicroelectronics tarafından üretilen yüksek performanslı bir Arm Cortex-M4 32-bit RISC çekirdeği üzerinde çalışan bir mikrodenetleyicidir. 180 MHz'ye kadar çalışabilir ve dahili FPU (Floating Point Unit) içerir, bu da işlemciye karmaşık matematiksel hesaplamaları hızlı ve verimli bir şekilde gerçekleştirme yeteneği sağlar.
STM32F429 1 ila 2 MB dahili Flash belleğe, 256KB dahili SRAM'e, gelişmiş DMA (Direct Memory Access) özelliklerine, çeşitli timerlar ve interruptlara, geniş bir aralıkta USB OTG, CAN, I2C, SPI, UART/USART, SDIO ve Ethernet dahil olmak üzere hızlı ve esnek iletişim arabirimlerine, grafik işleme yetenekleri için bir LCD-TFT kontrolörü ve Chrom-ART Accelerator'a, düşük güç tüketimi ve yüksek enerji verimliliği için çeşitli güç tasarrufu modlarına,
mikrodenetleyicinin daha fazla bellek eklemesini sağlayan dış bellek arabirimine, ADC, DAC ve op-amp'ler dahil olmak üzere çeşitli analog bileşenlere sahiptir. 
Bunun dışında STM32F429, endüstriyel kontrol, medikal uygulamalar, IoT projeleri ve daha birçok alanda geniş bir uygulama yelpazesi sunar. Bu projede ise STM32 mikrodenetleyicinin bir mobil uygulama ile entegrasyonu sağlanarak bir alarm sistemi tasarlanmıştır. STM32'nin, HC-06 Bluetooth modülü ve bir ultrasonik sensör kullanılarak belirli bir mesafedeki bir kişiyi tespit etmesi ve kişi tespit edildiğinde Bluetooth üzerinden telefona veri göndermesi sağlanmıştır.

![STM32F429](https://github.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/blob/2a2267fa95af76d21ba5dc081f90deea5625c92e/media/photo_12.png)

#### 5.1.2. Bluetooth Modülü

HC-06, genellikle Arduino ve benzeri hobi projelerinde kullanılan küçük ve ucuz bir Bluetooth modülüdür. Bu modül, kablosuz seri iletişim kurmayı sağlar. HC-06 bir köle (slave) Bluetooth modülüdür, bu da onun sadece bir Bluetooth ana cihazına (master) bağlanabileceği anlamına gelir. HC-06, Bluetooth 2.0 EDR (Enhanced Data Rate) standardını kullanır ve 2.4GHz ISM bandında çalışır. Modülasyon metodu olarak Gauss frekans-Shift Keying (GFSK) teknolojisini kullanır. Asenkron iletim hızı maksimum 2.1 Mbps'ye kadar çıkabilirken, minimum iletim hızı 160 kbps'dir. Senkron iletim hızı ise hem gönderme hem de alımda 1 Mbps'dir. Güvenlik açısından, HC-06 kimlik doğrulama ve şifreleme özelliklerine sahiptir. Ayrıca, modül Bluetooth Serial Port (SPP) profilini destekler. Bu profil, seri port üzerinden veri iletimini emule etmek için kullanılır, bu sayede cihazlar arasında kablosuz veri iletimi mümkün olur. HC-06 Bluetooth modülünün tipik bir kullanımı, Arduino veya başka bir mikrodenetleyici ile birleştirilerek, Bluetooth üzerinden seri veri gönderip almayı sağlamaktır. Bu, bir cep telefonunun veya bilgisayarın Arduino'daki bir programı kablosuz olarak kontrol etmesine olanak sağlar. HC-06 Bluetooth modülü bu devrede, STM32 mikrodenetleyici ile telefon arasında iletişim kurmak için kullanılır. Bu modül, STM32'nin PA9 ve PA10 pinlerine bağlanır, bu pinler Bluetooth modülünün RX ve TX hatlarına atanır.

![HC-06 Bluetooth Modülü](https://github.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/blob/dddea0161d7aaaa9cb0962b778d3f346fe0e65f8/media/photo_13.jpg)

#### 5.1.3. Mesafe Sensörü

SR-04 ultrasonik sensör, ses dalgalarını kullanarak bir objenin mesafesini ölçme yeteneğine sahip bir modüldür. Arduino, Raspberry Pi ve diğer mikrokontrolörlerle kullanılabilir. Ultrasonik sensörler genellikle robotik ve otomatik park sistemleri gibi uygulamalarda kullanılır. Bu sensörler, bir objenin ne kadar uzakta olduğunu ölçmek için ses dalgalarını kullanır. 
SR-04 ultrasonik sensör, belirli özelliklere sahip bir cihazdır. Çalışma gerilimi 5V (DC) olan sensör, 2mA statik akım çeker. Mesafe ölçüm kapasitesi 2cm ile 400cm arasında değişir ve bu ölçümlerde 3mm hassasiyet sağlar. Ayrıca 15 derece ölçüm açısına sahiptir. Bu sensör, 40 kHz ultrasonik frekans kullanır. Modül boyutları ise 45mm x 20mm x 15mm'dir. SR-04 ultrasonik sensörün çalışma prensibi belirli bir düzene dayanır. Sensör, bir tetik sinyali aldığında, 40 kHz frekansında 8 döngülü bir ultrasonik dalga üretir. Bu dalga bir nesne ile çarpışır ve sensöre geri döner. Sensör, bu dönen dalganın "echo" sinyalini ölçer. Bu süre, ses dalgasının nesneye ulaşıp geri dönmesi için geçen toplam süredir. Ancak, nesnenin uzaklığını belirlemek için bu sürenin yalnızca yarısı kullanılır. Çünkü toplam süre, dalganın hem gitme hem de geri dönme süresini içerir. Ses hızı genellikle hava koşullarına bağlı olarak yaklaşık 343 m/s olarak bilinir. Dolayısıyla, sürenin ölçülmesiyle birlikte, "mesafe = hız x zaman" denklemi kullanılarak nesnenin sensöre olan uzaklığı hesaplanabilir. Bu işlem, sensörün objenin mesafesini sürekli olarak ölçebilmesi için tekrarlanır. 
Sensör projede belirli bir mesafedeki bir kişiyi tespit etmek için kullanılmıştır. Sensörün trig ve echo pinleri STM32'nin PG11 ve PG10 pinlerine atanmıştır. 

![SR-04 Mesafe Sensörü](https://github.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/blob/2a2267fa95af76d21ba5dc081f90deea5625c92e/media/photo_14.jpg)

#### 5.1.4. Buzzer

Bu projede buzzer, bir alarm sistemi olarak kullanılır. STM32 mikrodenetleyici, bir HC-06 Bluetooth modülü ve bir ultrasonik sensör kullanarak belirli bir mesafedeki bir kişiyi tespit edilir. Kişi tespit edildiğinde, Bluetooth üzerinden telefona veri gönderilir. Bu veri, bir alarm durumunu temsil eder.

Buzzer'ın kontrolü, STM32 mikrodenetleyicinin ana döngüsünde gerçekleşir. Eğer ultrasonik sensör tarafından ölçülen mesafe belirli bir değerden (bu durumda 15 cm) küçükse, Bluetooth üzerinden bir veri gönderiliyor ve LED'in durumu değiştirilir. Eğer güvenli mod aktif değilse, alarm modu aktif hale getirilir. Eğer alarm modu aktifse veya güvenli mod pasifse, buzzer aktif hale getirilir.

Bu durumda, buzzer, bir hareket tespit edildiğinde ve güvenli modun aktif olmadığı durumlarda alarm olarak çalışır. Buzzer'ın çalışması, bir kişinin belirli bir mesafeye girdiğini ve bu durumun güvenli olmadığını belirtir.

Buzzer'ın kontrolü, Bluetooth üzerinden gelen verilere bağlı. 'a' karakteri alındığında güvenli mod devre dışı bırakılır, LED ve buzzer aktif hale getirilir. 's' karakteri alındığında güvenli mod aktif hale getiriliyor ve LED ile buzzer kapatılır.

![Buzzer](https://github.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/blob/bee053a0e3a0c10a40716f4d41dd20a8d097055e/media/photo_15.jpg)

### 5.2. Devre Kurulumu

#### 5.2.1. Bileşenleri Hazırlama

Başlamadan önce tüm bileşenlerin yani Buzzer, Mesafe Sensörü, Bluetooth Modülü, beardboard, STM32F429I-DISC1 bileşnlerinden hepsinin hazır olduğunu kontrol edin. Her bir parçanın çalıştığından ve gerekli tüm kabloların, dirençlerin ve diğer bileşenlerin elinizin altında olduğundan emin olun.

#### 5.2.2. Mikrodenetleyiciyle Başlama

Öncelikle, STM32F429I-DISC1 mikrodenetleyicinizin üzerindeki pinlerin fonksiyonlarını kontrol edin. Bu bilgilere genellikle mikrodenetleyicinin teknik dokümantasyonundan ulaşabilirsiniz.

#### 5.2.3. Buzzer'ı Bağlama

Buzzer'ı bir dijital pin aracılığıyla kontrol edersiniz. Örneğin, mikrodenetleyicinizde bir buzzer için kullanılabilir bir dijital pin seçin ve buzzer'ın pozitif ucunu bu pine, diğer ucunu da mikrodenetleyicinin GND (ground) pinine bağlayın.

#### 5.2.4. Mesafe Sensörü Bağlama

Mesafe sensörü üzerinde bir giriş ve bir çıkış pini olacak şekilde 2 pin gerektirir. Bu pinler mikrodenetleyicinin dijital pinlerine bağlanmalıdır. Ayrıca sensörün güç kaynağı için GND ve Vcc pinlerini de mikrodenetleyicinize bağlamalısınız.

#### 5.2.5. Bluetooth Modülü Bağlama

Bluetooth modülünü bağlarken, TX (transmit) ve RX (receive) pinlerine ihtiyaç duyarsınız. Bu pinler mikrodenetleyicinizin uygun seri portlarına bağlanmalıdır. Ayrıca modülün GND ve Vcc pinlerini de mikrodenetleyicinize bağlamalısınız.

#### 5.2.6. Kablolama

Her şeyi breadboard üzerinde düzenleyin ve jumper kablolari kullanarak her bir bileşeni uygun pinlere bağlayın.

Artık devremiz diğer işlemler için hazır hale geldi.

## 6.	Arduino Kodu 

### 6.1. Arduino JSON Entegrasyonu 

Öncelikle aşağıdaki JSON dosyasını Arduino IDE üzerine entegre etmeniz gerekiyor.
https://github.com/stm32duino/BoardManagerFiles/raw/main/package_stmicroelectronics_index.json

* Bu JSON dosyasını Arduino IDE üzerinde "File" sonrasında çıkan menüden "Preferences..." tuşlarına basın.

![Arduino_1](https://github.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/blob/6fa956db5d6e3e55973550471070bde24084e561/media/photo_16.png)

* Açılan ekranda "Additional Board Manager URLs:" kısmındaki yere yukardaki linki yapıştırınız ve "OK"(OKEY) tuşuna basın.

![Arduino_2](https://github.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/blob/6fa956db5d6e3e55973550471070bde24084e561/media/photo_17.png)

* Sonrasında "Tools" kısmından "Board:" yazan kısma gelin ve "Boards Manager..." kısmnını seçin.

![Arduino_3](https://github.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/blob/6fa956db5d6e3e55973550471070bde24084e561/media/photo_18.png)

* Soldan açılan ekranda "Filter your search..." kısmına stm32 yazın ve "STM32 MCU based boards" yazan kısmın "2.5.0" sürümünü seçip indirin.

![Arduino_4](https://github.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/blob/6fa956db5d6e3e55973550471070bde24084e561/media/photo_19.png)

![Arduino_5](https://github.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/blob/6fa956db5d6e3e55973550471070bde24084e561/media/photo_20.png)

### 6.2. STM32CUBEPROGRAMMER

Aşağıdaki linkten ise stm32CubeProgrammer yazılımını bilgisayarınıza indirin.

https://www.st.com/en/development-tools/stm32cubeprog.html

![STM32CUBEPROGRAMMER](https://github.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/assets/76247074/354f1b42-3ea8-446a-9a3b-445c54d056f0)

Şimdi Arduino kodlarını yüklemeye hazırız.

## 7.	Uygulama Arayüzü
### 7.1. 	Arayüz tasarım kısmı
![MIT App İnventor 2 Tasarım Kısmı](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_2.jpg)
### 7.2. 	Uygulamanın kullanımdaki arayüzü
![Uygulama Tasarım Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_3.jpg)
## 8.	Uygulama Kodları
### 8.1.	Bluetooth bağlanma ve bağlantıyı kesme butonları
#### 8.1.1 BeforePicking
Bu ilk bölüm, bir Bluetooth cihazı listesi oluşturur. Bluetooth cihazlarının tamamının ismi ve adresi, bir butona tıklanarak ekrana yazdırılır. Kullanıcı bir isme tıkladığında, seçim işlemi sonlanır ve seçilen değer hafızada tutulur.
#### 8.1.2 AfterPicking
Bu bölüm, kullanıcının seçtiği Bluetooth cihazına bağlanmayı sağlar. Bağlantı başarılı bir şekilde gerçekleştirildiğinde, "bağlı değil" ibaresi "bağlandı" olarak güncellenir ve yazının rengi maviye dönüştürülür.
#### 8.1.3 Bağlantıyı Kesme
Bu bölümde, bir butona basıldığında mevcut Bluetooth bağlantısı kesilir ve "bağlandı" ibaresi "bağlı değil" olarak güncellenir.
![Uygulama Kod Kısmı Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_4.jpg)
### 8.2.	Alarm fonksiyonları
#### 8.2.1 Closealarmmode
Alarm kapama fonksiyonu çalıştırıldığında, "güvenli mod aktif" mesajı ekranda mavi renkte görüntülenir. Ardından global alarm ve güvenli mod değişkenleri belirlenen değerlere ayarlanır. Bluetooth üzerinden "s" harfi (İngilizce'deki "safe" kelimesinin baş harfi) gönderilir, bu sayede Arduino'nun da güvenli moda geçmesi sağlanır. Son olarak, alarm sesi susturulur ve alarm logosu ekrandan kaldırılır.
#### 8.2.2 Openalarmmode
Alarm açma fonksiyonu çalıştırıldığında, "alarm modu aktif" mesajı ekranda kırmızı renkte görüntülenir. Ardından global alarm ve güvenli mod değişkenleri belirlenen değerlere ayarlanır. Bluetooth üzerinden "a" harfi (İngilizce'deki "alarm" kelimesinin baş harfi) gönderilir, bu sayede Arduino'nun da alarm moda geçmesi sağlanır. Son olarak, alarm sesi aktifleştirilir ve alarm logosu ekranda görüntülenir.
![Uygulama Kod Kısmı Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_5.jpg)
### 8.3.	SMS alma ve SMS ile işlem yapma fonksiyonu
Mesaj alındığında bu fonksiyon devreye girer ve gelen numaranın güvenilir numara olup olmadığını kontrol eder. Eğer gelen numara güvenilir numara ise, mesajın içeriğine göre "closealarmmode" veya "openalarmmode" fonksiyonlarından birini çağırır. Eğer mesaj içeriği bu iki seçenek dışında bir değer ise, fonksiyon sonlanır.
![Uygulama Kod Kısmı Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_6.jpg)
### 8.4.	Ana timer işlevi
Ana timer işlevi, uygulamanın alarm moduna geçip geçmediğini kontrol eder. Eğer alarm modu aktif ise, bir ses çalar ve işlev sonlanır. Eğer alarm modu aktif değilse, ses susturulur ve güvenli mod aktif değilse veri alma işlemi gerçekleştirilir. Eğer veri alınabilirse, bu verinin "k" olup olmadığı kontrol edilir. Eğer veri "k" ise ve bir SMS gönderme işlemi daha önce yapılmamışsa, bir alarm sistemi çalıştırılır ve bir SMS gönderilir.
![Uygulama Kod Kısmı Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_7.jpg)
### 8.5.	Global veriler
Global veriler, fonksiyonların ve diğer işlevlerin birbiriyle bilgi alışverişi yapabilmesini sağlar.
![Uygulama Kod Kısmı Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_8.jpg)
### 8.6.	Geliştirici butonları ve özellikleri
Geliştirici butonları, geliştirme sürecinde yardımcı olması için konulmuş butonlardır. Bunlar, programın belirli işlevlerini doğrudan çalıştırarak işlemlerin doğru bir şekilde gerçekleştirilip gerçekleştirilmediğini test etmeye yardımcı olur.
![Uygulama Kod Kısmı Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_9.jpg)
### 8.7.	Güvenli modu sıfırlama fonksiyonu
Güvenli modu sıfırlama fonksiyonu, birden fazla yerde çağırıldığında sistemi açılış haline geri getirir.
![Uygulama Kod Kısmı Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_10.jpg)
### 8.8.	SMS gönderme fonksiyonu
SMS gönderme fonksiyonu, global olarak tanımlanan bir metni, yine global olarak tanımlanan bir numaraya gönderir. Bu sayede, geri bildirim almak için gerekli ilk adım gerçekleştirilmiş olur.

![Uygulama Kod Kısmı Görseli](https://raw.githubusercontent.com/SweetRomeo/Gomulu_Sistemler_Mobil_Uygulamalar/main/media/photo_11.jpg)

## 9. Projenin Hedef Kitlesi 

Bu projenin hedef kitlesi, Bluetooth ve mobil uygulamalarla entegre bir alarm sistemi kullanmak isteyen kişilerdir. Bu sistem, kullanıcının Bluetooth'a Bağlan tuşuna basarak çalışmaya başlar ve belirli bir mesafedeki bir kişiyi tespit eder. Kişi tespit edildiğinde, Bluetooth üzerinden telefona veri gönderilir. Bu, evlerini veya iş yerlerini izlemek isteyen bireyler için kullanışlı olabilir. Ayrıca, bu tür bir sistem, belirli bir mesafeye giren kişileri tespit etmek isteyen güvenlik hizmetleri veya benzeri kuruluşlar tarafından da kullanılabilir. Sistem, bir mesaj gelen kutusunu kullanarak kullanıcıya geri bildirim sağlar. Kullanıcı, gelen bir mesajı yanıtlayarak sistemin alarm durumunu kontrol edebilir. Bu sistem, kullanıcıların evlerini veya iş yerlerini izlemelerine yardımcı olacak bir dizi özellik sunar. Örneğin, sistem, bir kişinin belirli bir mesafeye girdiğini tespit eder ve bu bilgiyi kullanıcıya iletir. Kullanıcı, bu bilgiye dayanarak sistemin alarm durumunu kontrol edebilir. Sistem ayrıca, kullanıcının evde olup olmadığını belirlemek için SMS geri bildirimini kullanır. Kullanıcı, bir mesajı yanıtlayarak sistemin alarm durumunu kontrol edebilir. Bu özellik, kullanıcının evde olmadığı durumlarda ek güvenlik sağlar. Sonuç olarak, bu projenin hedef kitlesi, evlerini veya iş yerlerini izlemek ve kontrol etmek isteyen, teknolojiye aşina olan ve mobil uygulamalarla entegre bir alarm sistemi kullanmayı tercih eden bireyler olabilir. Bu kişiler, evlerini veya iş yerlerini izlerken ek güvenlik ve kontrol sağlamak için bu tür bir sistemi kullanabilirler.

## 10. Projenin Akademik Katkıları

Bu proje, STM32 mikrodenetleyici kullanarak mobil uygulamalarla entegre bir alarm sistemi tasarımı üzerine bir çalışmadır. Projenin akademik katkıları, TÜBİTAK 1005 formatında oluşturulmuş bir projeye benzer şekilde, teknoloji ve güvenlik alanlarında önemli bir yer tutar. Çeşitli teknolojik bileşenlerin entegrasyonu ve bu bileşenlerin etkileşimlerinin anlaşılmasına yardımcı olur. 

Proje, STM32 mikrodenetleyicinin çalışma prensiplerini, Bluetooth bağlantı işlemlerini, zamanlayıcı kullanımını, mesajlaşma özelliğini ve SMS geri bildirim işlemlerini detaylı bir şekilde anlatmaktadır. Bu, öğrencilerin ve araştırmacıların bu teknolojileri daha iyi anlamalarına ve kendi projelerinde kullanmalarına yardımcı olabilir. Ayrıca, projede kullanılan ultrasonik sensör ve Bluetooth modülünün entegrasyonu, öğrencilere ve araştırmacılara bu bileşenlerin birlikte nasıl çalıştığını gösterir. Bu, özellikle IoT (Internet of Things) projelerinde kullanılabilecek önemli bir beceridir. Projenin bir diğer önemli akademik katkısı da, bir mobil uygulama arayüzünün nasıl tasarlanacağı ve kodlanacağı konusunda bilgi sağlamasıdır. Bu, öğrencilere ve araştırmacılara, kullanıcı dostu bir arayüz tasarlamak ve bu arayüzü bir mikrodenetleyici ile entegre etmek için gerekli becerileri kazandırabilir. Son olarak, proje ayrıca bir alarm sisteminin nasıl tasarlanacağı ve uygulanacağı konusunda ayrıntılı bilgi sağlar. Bu, güvenlik sistemleri tasarlamak ve uygulamak isteyen öğrencilere ve araştırmacılara değerli bir kaynak olabilir.
