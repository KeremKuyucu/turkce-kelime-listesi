# Türkçe Kelime Listesi

TDK Güncel Türkçe Sözlük'teki 63.838 tek kelime, hem harf sayısına hem baş harfine göre ayrılmış txt dosyalarında.

| Yol | İçerik |
| --- | --- |
| `tum-kelimeler.txt` | 63.838 kelimenin tamamı tek dosyada |
| `harf-sayisina-gore/` | Her uzunluk ayrı dosyada, örneğin `5-harfli-kelimeler.txt` |
| `bas-harfe-gore/` | Her baş harf ayrı dosyada, örneğin `ç.txt` |
| `cok-kelimeli-ve-diger.txt` | 33.645 deyim, atasözü, birleşik söz ve `e-posta` gibi işaretli yazım |
| `ek-yazimlar.txt` | Listedeki bir kelimenin büyük ya da küçük harfle ayrı madde olan 314 yazımı (`ay` varken `Ay` gibi) |
| `tdk-kelimeler.py` | Listeleri TDK'dan yeniden oluşturan betik |

`tum-kelimeler.txt` ve iki klasör aynı kelimeleri içerir. Her satırda bir kelime vardır, dosyalar UTF-8'dir ve Türk alfabesine göre sıralıdır. Yazımlar TDK'daki gibidir, özel adlar büyük harfle başlar. â, î ve û ile başlayan kelimeler a, i ve u dosyalarındadır. Kelime anlamları yoktur.

## Kullanım

```python
from pathlib import Path

kelimeler = Path("tum-kelimeler.txt").read_text(encoding="utf-8").split()
```

```js
import { readFileSync } from "node:fs"

const kelimeler = readFileSync("harf-sayisina-gore/5-harfli-kelimeler.txt", "utf8").trim().split("\n")
```

Küçük harfe çevirirken Türkçe kurallarını kullanın (`I → ı`, `İ → i`). JavaScript'te `toLocaleLowerCase("tr-TR")` bunu yapar, Python'un `lower()` yöntemi yapmaz.

## Harf sayısına göre

| Harf sayısı | Kelime |
| --- | ---: |
| 1 | 20 |
| 2 | 185 |
| 3 | 778 |
| 4 | 2.130 |
| 5 | 5.687 |
| 6 | 6.302 |
| 7 | 8.250 |
| 8 | 9.239 |
| 9 | 7.758 |
| 10 | 7.615 |
| 11 | 5.729 |
| 12 | 3.641 |
| 13 | 2.434 |
| 14 | 1.825 |
| 15 | 1.125 |
| 16 | 527 |
| 17 | 285 |
| 18 | 147 |
| 19 | 80 |
| 20 | 47 |
| 21 | 21 |
| 22 | 6 |
| 23 | 5 |
| 24 | 1 |
| 25 | 1 |
| **Toplam** | **63.838** |

## Baş harfe göre

| Harf | Kelime |
| --- | ---: |
| A | 4.910 |
| B | 5.175 |
| C | 1.081 |
| Ç | 2.581 |
| D | 4.234 |
| E | 2.169 |
| F | 1.394 |
| G | 2.589 |
| H | 2.459 |
| I | 333 |
| İ | 2.336 |
| J | 120 |
| K | 7.265 |
| L | 747 |
| M | 3.961 |
| N | 1.030 |
| O | 1.231 |
| Ö | 886 |
| P | 2.206 |
| R | 931 |
| S | 5.074 |
| Ş | 1.167 |
| T | 4.184 |
| U | 951 |
| Ü | 415 |
| V | 808 |
| Y | 2.894 |
| Z | 707 |
| **Toplam** | **63.838** |

TDK listesinde ğ ile başlayan tek kelime yoktur.

## Güncelleme

Python 3 yeterlidir, ek paket gerekmez:

```bash
python3 tdk-kelimeler.py
```

Betik `ek-yazimlar.txt` dosyasını yenilemez.

## Kaynak

Kelimeler [TDK Güncel Türkçe Sözlük](https://sozluk.gov.tr) sitesinin arama listesinden alınmıştır (29 Aralık 2026). Liste, sözlüğün arama servisindeki 82.175 maddeyle karşılaştırıldı, büyük/küçük harf farkı dışında eksik kelime çıkmadı. Bu depo TDK'nın resmî bir yayını değildir.
