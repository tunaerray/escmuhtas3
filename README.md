# escmuhtas3: su altı araçları için FOC tabanlı ESC

3S bataryayla çalışan, sensörsüz ve çift yönlü bir elektronik hız kontrolcüsünün (ESC) KiCad 10 tasarımı. Kocaeli Üniversitesi Elektronik ve Haberleşme Mühendisliği, Mühendislik Tasarımı III projesi.

*A 3S, sensorless FOC motor controller (ESC) for underwater thrusters, designed in KiCad 10. The board has not been built or measured yet; current ratings are calculated.*

![Kartın açılı görünümü](docs/kart_acili.png)

> **Durum:** Tasarım ve üretim dosyaları tamam, kart henüz üretilip ölçülmedi. Aşağıdaki akım değerleri hesap sonucudur.

[Şema (PDF)](docs/sema.pdf) · [Gerber](uretim/escmuhtas3_gerber.zip) · [Sipariş listesi](uretim/ESC_siparis_listesi.csv) · [Yerleşim dosyası](uretim/ESC_bilesen_yerlesim_CPL.csv) · [3B model (STEP)](uretim/escmuhtas3.step)

## Özellikler

| | |
|---|---|
| Besleme | 3S, 9–12,6 V |
| Faz akımı | 40 A etkin; yalnızca soğutucuyla ve 0,91 hızın üzerinde |
| Kontrol | FOC ve 6 adımlı (yazılım bu depoda yok) |
| MCU | STM32G431RBT6 |
| Kapı sürücüsü | DRV8302 |
| MOSFET | 6 × TPHR8504PL |
| Akım ölçümü | 3 × 1 mΩ şönt, INA181A1 |
| Hız komutu | Optik yalıtımlı PWM, 3,3 V |
| Kart | 4 katman, 1,6 mm, 74,5 × 60,9 mm |

## Blok şeması

![Blok şeması](docs/blok_sema.png)

## Kart

| Üst yüz | Alt yüz |
|---|---|
| ![Üst yüz](docs/kart_ust.png) | ![Alt yüz](docs/kart_alt.png) |

<details>
<summary>Bakır katmanları</summary>

| 1: üst (F.Cu) | 2: GND (In1.Cu) |
|---|---|
| ![Üst bakır](docs/katman_1_ust.png) | ![GND katmanı](docs/katman_2_gnd.png) |

| 3: güç (In2.Cu) | 4: alt (B.Cu) |
|---|---|
| ![Güç katmanı](docs/katman_3_guc.png) | ![Alt bakır](docs/katman_4_alt.png) |

</details>

## Çalışma sınırları (40 °C hava, hesap)

| Koşul | Sürekli faz akımı |
|---|---|
| En çok 1,3 K/W soğutucu, 0,91 hızın üzerinde | 40 A |
| Aynı soğutucu, 0,80–0,91 hız | 33 A |
| Aynı soğutucu, 0,50–0,80 hız | 29 A |
| Aynı soğutucu, yarım hız ve altı | 24 A |
| Soğutucusuz | 13,6 A |

DRV8302'nin aşırı akım eşiği (125 °C'de yaklaşık 107 A) yalnızca kısa devre korumasıdır.

## Bağlantılar

| Konnektör | Pinler |
|---|---|
| BAT+, BAT− | 3S batarya |
| U, V, W | Motor fazları |
| J1 (PWM) | 1: sinyal, 2: boş, 3: PWM kaynağının GND'si (kart GND'sinden yalıtılmış) |
| J2 (SWD) | 1: 3,3 V, 2: SWDIO, 3: SWCLK, 4: NRST, 5: GND |
| J3 (UART) | 1: TX, 2: RX, 3: GND |
| J4 | USB-C |
| JP1 (BOOT) | BOOT0 lehim köprüsü |

USB, UART ve SWD kart GND'sine bağlıdır, yalıtılmış değildir. Motor çalışırken bilgisayar bağlanacaksa araya harici USB izolatörü konmalıdır.

<details>
<summary>Mikrodenetleyici pin ataması</summary>

| Pin | Çevre birimi | Sinyal |
|---|---|---|
| PA8, PA9, PA10 | TIM1_CH1, CH2, CH3 | Üst MOSFET PWM |
| PB13, PB14, PB15 | TIM1_CH1N, CH2N, CH3N | Alt MOSFET PWM |
| PB12 | TIM1_BKIN | DRV8302 nFAULT |
| PC6 / PC7 | GPIO çıkış / giriş | EN_GATE / nOCTW |
| PA1, PA7, PB0 | ADC1_IN2, ADC2_IN4, ADC1_IN15 | U, V, W faz akımı |
| PC1, PC2, PC3 | ADC1_IN7, IN8, IN9 | U, V, W faz gerilimi |
| PA0 / PC0 | ADC1_IN1 / ADC1_IN6 | Batarya gerilimi / NTC |
| PA15 | TIM2_CH1 | PWM hız komutu |
| PC10, PC11 | USART3_TX, RX | UART |
| PA11, PA12 | USB_DM, USB_DP | USB |
| PA13, PA14 | SWDIO, SWCLK | Programlama ve hata ayıklama |
| PF0, PF1 | RCC_OSC_IN, OUT | 8 MHz kristal |
| PB11 / PB8 | GPIO çıkış / BOOT0 | Durum LED'i / önyükleme seçimi |

</details>

## Üretim ayarları

- Dış katman 2 oz, iç katman 1 oz bakır, ENIG
- Dış katmanlarla iç düzlemler arasında 0,1 mm prepreg (3313); üreticiden yazılı teyit alınmalı
- DRV8302'nin ısı pedindeki via'lar için dolgulu ve kapaklı seçenek

## Projeyi açma

KiCad 10 ile `escmuhtas3.kicad_pro` dosyasını aç. Ayak izi kütüphanesi proje klasöründen yüklenir. Özel semboller şemaya gömülüdür; `escmuhtas` sembol kütüphanesi depoda olmadığından ERC başka bilgisayarda kütüphane uyarısı verebilir.

| Yol | İçerik |
|---|---|
| `*.kicad_sch`, `escmuhtas3.kicad_pcb` | Şema ve kart |
| `ESC_Footprints.pretty`, `ESC_Footprints.3dshapes` | Projeye özel ayak izleri ve 3B modeller |
| `uretim/` | Gerber, sipariş listesi, yerleşim dosyası, montaj sayfası, STEP |
| `docs/` | Şema PDF'i ve görseller |

## Lisans

Copyright (c) 2026 Tuna Eray Demirezen

Bu tasarım [CERN-OHL-P-2.0](LICENSE) (CERN Open Hardware Licence Version 2 - Permissive) ile paylaşılmıştır. Tasarım olduğu gibi sunulur, hiçbir garanti verilmez. Lisans yalnızca bana ait tasarım dosyalarını kapsar; üreticilere ait 3D modeller, semboller ve footprint'ler kendi şartlarına tabidir. USB konnektörünün 3D modeli GCT'ye aittir.
