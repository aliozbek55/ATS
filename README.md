# ATS Anakart

Altium Designer ile tasarlanmış ATS anakart PCB projesi. Kart **üretildi ve test edildi**.

## Fotoğraflar

<!-- Fotoğrafları fotograflar/ klasörüne koyup aşağıdaki satırları düzenleyin -->
<!-- ![Kart üst yüz](fotograflar/kart_ust.jpg) -->
<!-- ![Kart alt yüz](fotograflar/kart_alt.jpg) -->
<!-- ![Test](fotograflar/test.jpg) -->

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

## Dosya yapısı

| Dosya / Klasör | İçerik |
|---|---|
| `ATS_ANAKART.PrjPcb` | Altium proje dosyası |
| `anakart_sematik.SchDoc` | Şematik |
| `anakart_pcb.PcbDoc` | PCB yerleşimi |
| `anakart_pcb.step` | 3D model (STEP) |
| `Schlib1.SchLib`, `PcbLib1.PcbLib` | Proje sembol / footprint kütüphaneleri |
| `lib/` | Harici parça kütüphaneleri (SIM800C, SMF05C, MSD-1-A, T520D) |
| `Project Outputs for ATS_ANAKART/` | Gerber, NC Drill, BOM, Pick & Place çıktıları |
| `ats_anakart_gerber.zip` | Üretime gönderilen Gerber paketi |
| `fotograflar/` | Üretilmiş ve test edilmiş kartın fotoğrafları |

## Açma

Projeyi açmak için Altium Designer'da `ATS_ANAKART.PrjPcb` dosyasını açın.
