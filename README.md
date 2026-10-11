# ATS Anakart

Altium Designer ile tasarladığım ATS kartını Akıllı Tarım Sistemlerinde anakart işlevini görmesi için ürettim.

## Üretilen kart

![Üretilen ve montajı yapılmış ATS V1 kartı](fotograflar/uretilen_kart.jpeg)

![Test sırasında kart ve kontrol paneli ekranı](fotograflar/test_ekran.jpeg)

## 3D görseller

![Kartın üstten 3D görünümü](fotograflar/ust_goruntu.png)

![Kartın izometrik 3D görünümü](fotograflar/izometrik_goruntu.png)

Şematik PDF: [`fotograflar/ATS_ANAKART.pdf`](fotograflar/ATS_ANAKART.pdf)

## Ana bileşenler

| Bileşen | Parça | Açıklama |
|---|---|---|
| MCU | STM32F411CEU6 | ARM Cortex-M4, 512 KB Flash, 128 KB RAM (UFQFPN48) |
| GSM modül | SIM800C | GSM/GPRS haberleşme |
| EEPROM | M24C32-DFDW6TP | 32 Kbit I²C EEPROM |
| Seviye dönüştürücü | TXB0108PWR, BSS138 | 8 kanal çift yönlü seviye dönüştürme |
| Regülatör | TLV62569DBVR, LM1117-3.3 | Buck dönüştürücü + 3.3 V LDO |
| ESD koruma | SMF05C | Hat koruma |
| Kristal | ABM3-8.000MHZ | 8 MHz HSE |

Tam liste: [`Project Outputs for ATS_ANAKART/BOM`](Project%20Outputs%20for%20ATS_ANAKART/BOM)

