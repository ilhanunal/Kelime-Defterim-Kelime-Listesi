# Kelime Defterim — Kelime Listesi

Kelime Defteri uygulamasının kelime listesi, kelime resimleri ve boşluk doldurma cümleleri.
Uygulama bu depoyu internetten okur: buraya eklenen kelimeler, uygulamayı güncellemeye gerek kalmadan
bir sonraki açılışta (en geç birkaç saat içinde) telefona gelir.

## Düzen

```
manifest.json        Uygulamanın ilk okuduğu dosya: paketlerin listesi ve sürümleri (elle düzenlenmez)
packs/a2.json        A2 kelimeleri
packs/b1.json        B1 kelimeleri
packs/b2.json        B2 kelimeleri
packs/c1.json        C1 kelimeleri
images/<kelime>.webp Kelime resimleri (SDXL-Lightning ile üretildi, 384×384)
image-prompts.json   Resimlerin sahne tarifleri
```

## Kelime kaydı

Her satır bir kelimedir:

```json
{"en": "abandon", "tr": "terk etmek, vazgeçmek", "pos": "v",
 "ex": "They had to abandon the car in the snow.", "exTr": "Arabayı karda bırakmak zorunda kaldılar.",
 "image": "images/abandon.webp",
 "cloze": [{"s": "Heavy snow forced the climbers to ___ their attempt to reach the summit.",
            "a": "abandon", "d": ["absorb", "acquire", "amend"],
            "tr": "Yoğun kar, dağcıları zirveye ulaşma girişimlerinden vazgeçmeye zorladı."}]}
```

- `pos`: n, v, adj, adv, prep, pron, conj, det, num, int, modal
- `cloze`: boşluk doldurma soruları. `s` cümlede tam bir `___` içerir; `a` cevaptır (cümledeki çekimli hali, ör. "memories");
  `d` aynı çekimde, bağlama uymayan üç yanlış şıktır. Birden fazla cümle eklenebilir; uygulama her seferinde birini seçer.
- `image` alanını resim betiği doldurur.

## Güncelleme

Uygulama deposunda (kelime-app), bu depo yanında klonlu iken:

```bash
# 1. packs/*.json dosyasına kelime ekle (istersen image-prompts.json'a resim tarifi yaz)
# 2. Resimleri üret (yalnızca eksik ya da tarifi değişenler üretilir):
%LOCALAPPDATA%\kelime-imagegen\venv\Scripts\python scripts/generate_images.py
# 3. Doğrula ve manifest.json'u güncelle:
python scripts/build_content.py
# 4. Bu depoda commit + push
```
