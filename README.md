# ATS Anakart

Akıllı Tarım Sistemi (ATS) için tasarladığım anakart. Şematiği ve PCB'yi Altium Designer'da çizdim, kartı ürettirip montajını yaptım ve test ettim.

Kart GSM üzerinden kullanıcının telefonundaki uygulamayla haberleşiyor. Tarladaki pompa, vana ve sensörlerle de LoRa üzerinden konuşuyor. Yani sahadaki cihazlarla telefon arasında bir köprü görevi görüyor.

<p align="center">
  <img src="fotograflar/uretilen_kart.jpeg" width="300">
  &nbsp;
  <img src="fotograflar/test_ekran.jpeg" width="225">
</p>

<p align="center">
  <img src="fotograflar/ust_goruntu.png" width="340">
  &nbsp;
  <img src="fotograflar/izometrik_goruntu.png" width="340">
</p>

Şematiğin PDF hali: [ATS_ANAKART.pdf](fotograflar/ATS_ANAKART.pdf)

## Kartta neler var

- STM32F411CEU6 mikrodenetleyici
- SIM800C GSM modülü, SIM kart yuvası ve SMA anten girişi
- E220-900T22D LoRa modülü bağlantısı
- Röle çıkışı (harici röle modülü için)
- Ekran çıkışı (UART, test fotoğrafındaki dokunmatik ekran buna bağlı)
- Basınç sensörü girişi
- microSD kart yuvası (veri kaydı için)
- EEPROM (M24C32), kullanıcı bilgileri ve ayarlar burada tutuluyor, elektrik gitse de silinmiyor
- Besleme gerilimini okuyabildiğim bir gerilim bölücü
- GSM modülünün saati için pil yuvası
- Programlama için SWD girişi, reset butonu ve durum LED'leri

## Besleme

Kartı 5V ile besliyorum. GSM modülü gönderim anında 2A'e kadar akım çektiği için adaptörün en az 2A vermesi gerekiyor.

Kart üzerinde iki regülatör var:
- **TLV62569 buck converter:** GSM modülü için yaklaşık 4V veriyor.
- **LM1117 3.3V regülatör:** STM32, LoRa, SD kart ve EEPROM bunu kullanıyor.

!!Kartta ters polarite koruması yok, girişe bağlarken artı ve eksiye dikkat etmek gerekiyor. 5.5V'un üstü de bağlanmamalı!!

Kartı tarım için tasarladım ama GSM, LoRa, röle ve sensör girişi olduğu için başka işlerde de kullanılabilir.


