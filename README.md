# ATS Anakart

Altium Designer ile tasarladığım ATS kartını Akıllı Tarım Sistemlerinde anakart işlevini görmesi için ürettim. GSM tabanlı, LoRa destekli bu kart **üretildi ve test edildi**.

Kart, kullanıcının cep telefonundaki uygulama ile **GSM (SIM800C)** üzerinden haberleşir. Tarım arazisindeki pompa, sensör, vana gibi saha cihazlarıyla da **LoRa (E220-900T22D)** üzerinden kablosuz olarak haberleşir.

<p align="center">
  <img src="fotograflar/uretilen_kart.jpeg" alt="Üretilen ATS V1 kartı" width="320">
  &nbsp;&nbsp;
  <img src="fotograflar/test_ekran.jpeg" alt="Test sırasında kart ve kontrol paneli ekranı" width="240">
</p>
<p align="center"><i>Solda: üretilen kart · Sağda: dokunmatik kontrol paneli ekranıyla test</i></p>

<p align="center">
  <img src="fotograflar/ust_goruntu.png" alt="Üstten 3D görünüm" width="360">
  &nbsp;&nbsp;
  <img src="fotograflar/izometrik_goruntu.png" alt="İzometrik 3D görünüm" width="360">
</p>
<p align="center"><i>3D görünümler</i></p>

Şematik PDF: [`fotograflar/ATS_ANAKART.pdf`](fotograflar/ATS_ANAKART.pdf)

## Özellikler

- **STM32F411CEU6** mikrodenetleyici: ARM Cortex-M4F, 100 MHz, 512 KB Flash, 128 KB RAM, 8 MHz harici kristal
- **GSM/GPRS haberleşme (SIM800C)**: cep telefonu uygulamasıyla haberleşme, SMS/arama ve GPRS veri. Kart üzerinde SMA anten konnektörü ve SIM kart yuvası var. SIM hatları SMF05C ile ESD'ye karşı korunuyor.
- **LoRa haberleşme (E220-900T22D)**: 850–930 MHz, 22 dBm. Tarladaki pompa, sensör ve vana düğümleriyle uzun menzilli bağlantı sağlar. Modül, 7 pinli konnektöre (P1) takılır; M0/M1 mod ve AUX pinleri MCU'ya bağlı.
- **Röle çıkışı (J5)**: harici röle modülünü süren 3.3 V lojik kontrol çıkışı
- **Ekran çıkışı (J7)**: UART ile haberleşen HMI dokunmatik ekran için 5 V beslemeli bağlantı
- **Basınç sensörü girişi (J6)**: 5 V beslemeli analog sensörler için. Sensör çıkışı 1 kΩ / 2.2 kΩ gerilim bölücüyle ölçeklenip ADC'ye verilir; 0–4.8 V arası okunabilir.
- **microSD kart yuvası**: SPI ile veri kaydı (log), kart algılama (CD) pini var
- **EEPROM (M24C32, 32 Kbit / 4 KB, I²C)**: kullanıcı bilgileri ve ayarlar elektrik kesilse de saklanır
- **Besleme gerilimi izleme**: giriş gerilimi bölücüyle (10 kΩ / 15 kΩ) ADC'den okunur
- **GSM için RTC yedeği**: CR1220 düğme pil yuvası (BT1), SS14 diyot üzerinden SIM800C'nin saatini besler
- **Seviye dönüştürücü (TXB0108)**: SIM800C (2.8 V) ile STM32 (3.3 V) arasındaki UART, DTR, RI, NETLIGHT ve STATUS hatları için
- **GSM açma devresi**: SIM800C PWRKEY pini BSS138 MOSFET üzerinden MCU'dan kontrol edilir
- **Göstergeler**: güç LED'i, GSM ağ durum LED'i (NETLIGHT), kullanıcı LED'i
- **Programlama**: SWD konnektörü (P4: SWDIO, SWCLK, NRST, 3.3 V, GND) ve reset butonu

## Güç mimarisi

| Ray | Kaynak | Değer | Besledikleri |
|---|---|---|---|
| +5 V | Güç girişi (J1) | 5 V | Ekran, basınç sensörü, regülatörler |
| +4 V | **TLV62569** senkron buck (2 A, 2.2 µH) | ≈ 4.0 V (hesaplanan 3.97 V) | SIM800C VBAT. 100 µF tantal kondansatör ve 5.1 V zener (MMSZ5231B) koruması var. |
| +3.3 V | **LM1117-3.3** LDO (800 mA) | 3.3 V | STM32, LoRa, SD kart, EEPROM, röle çıkışı |
| +2.8 V | SIM800C VDD_EXT | 2.8 V | Seviye dönüştürücünün GSM tarafı |

Buck çıkışı, geri besleme direnciyle ayarlanır: Vout = 0.6 V × (1 + R5 / R6) = 0.6 × (1 + 562k / 100k) ≈ 3.97 V.

### Besleme aralığı

**Önerilen giriş gerilimi: 5 V (4.5 V – 5.5 V)**, en az 2 A verebilen bir kaynak

- **Üst sınır 5.5 V.** TLV62569'un maksimum giriş gerilimi 5.5 V (mutlak maksimum 6 V). Ayrıca besleme ölçüm bölücüsü 5.5 V'ta ADC'yi tam skala 3.3 V'a getirir.
- **Alt sınır yaklaşık 4.5 V.** LM1117-3.3'ün düşüm gerilimi yaklaşık 1.1–1.2 V. GSM tarafının 4.0 V'u da girişten aşağı yukarı 4.2 V'un altında düşmeye başlar.
- **Akım ihtiyacı en az 2 A.** SIM800C yayın sırasında anlık olarak 2 A'e kadar akım çeker.
- **Ters polarite koruması yok.** J1'e besleme bağlarken kutuplara dikkat edin.

## Ana bileşenler

| Bileşen | Parça | Açıklama |
|---|---|---|
| MCU | STM32F411CEU6 | ARM Cortex-M4F, 512 KB Flash, 128 KB RAM (UFQFPN48) |
| GSM modül | SIM800C | GSM/GPRS quad-band |
| LoRa modül | E220-900T22D (harici, P1) | UART LoRa, 850–930 MHz, 22 dBm |
| EEPROM | M24C32-DFDW6TP | 32 Kbit I²C EEPROM |
| Buck dönüştürücü | TLV62569DBVR | 2 A senkron buck, ≈4.0 V GSM beslemesi |
| LDO | LM1117MPX-3.3 | 3.3 V, 800 mA |
| Seviye dönüştürücü | TXB0108PWR | 8 kanal çift yönlü, 2.8 V ↔ 3.3 V |
| ESD koruma | SMF05C | SIM kart hatları |
| Kristal | ABM3-8.000MHZ | 8 MHz HSE |

Tam liste: [`Project Outputs for ATS_ANAKART/BOM`](Project%20Outputs%20for%20ATS_ANAKART/BOM)

## Konnektörler

| Konnektör | İşlev | Pinler |
|---|---|---|
| J1 | Güç girişi | +5 V, GND |
| J3 | GSM anteni | SMA |
| J5 | Röle çıkışı | +3.3 V, Röle (PB5), GND |
| J6 | Basınç sensörü | +5 V, sinyal (PA7 / ADC), GND |
| J7 | Ekran | +5 V, TX (PA11), RX (PA12), GND |
| P1 | LoRa modülü | M0, M1, RX, TX, AUX, +3.3 V, GND |
| P4 | SWD programlama | +3.3 V, SWDIO, SWCLK, NRST, GND |
| J2 | SIM kart | — |
| J4 | microSD kart | SPI2 (PB12–PB15) |

## Bu kartla yapılabilecek diğer projeler

- **Akıllı sulama sistemi**: toprak nemi sensörlerinden gelen veriyle pompa ve vanaları otomatik açıp kapatmak
- **Sera izleme ve kontrolü**: sıcaklık ve nem düğümlerini LoRa ile toplayıp fan veya ısıtıcıyı röleyle sürmek, alarmları SMS ile göndermek
- **Su deposu ve kuyu seviyesi takibi**: basınç sensörüyle seviye ölçüp depo boşalınca pompayı durdurmak
- **Su hattı basınç ve kaçak izleme**: hattaki ani basınç düşüşünü algılayıp SMS ile alarm vermek
- **Uzaktan pompa ve jeneratör kontrolü**: SMS veya arama ile çalıştırma/durdurma ve elektrik kesintisi bildirimi (besleme izleme girişi kullanılarak)
- **Hayvancılık ve ahır izleme**: ortam ve su takibi, LoRa sensör ağı
- **Meteoroloji istasyonu**: LoRa ile toplanan verileri SD karta kaydedip GPRS ile sunucuya göndermek
- **Soğuk hava deposu alarmı**: sıcaklık sınır dışına çıkınca SMS veya arama ile uyarı vermek
- **Uzaktan kapı ve bariyer kontrolü**: kayıtlı numaralar EEPROM'da tutulur, arama gelince röle tetiklenir
- **Güneş enerjisi sistemi izleme**: panel ve akü düğümlerinden veri toplayıp uzaktan takip etmek
- **Genel amaçlı LoRa–GSM ağ geçidi**: sahadaki LoRa düğümlerinin verilerini internete aktaran gateway
