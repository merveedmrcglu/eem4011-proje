# Adım 0 — klasör analizi (11 Aralık 2026)

İncelenen klasör: `C:\Users\Merve\Documents\Codex\2026-10-16\v\output\eem4011-proje-upload`.
Makale metni bu adımda değiştirilmedi. Mevcut makale iskeleti `makale/main.tex` dosyasındadır; sınıfı `elsarticle`, tek sütunlu `preprint,12pt` düzenidir. Şekiller `graphicx`, tablolar `booktabs`, kaynaklar dosya sonundaki `thebibliography` ortamıyla verilir. Ayrı `\input` edilen gövde dosyası yoktur.

## Mevcut bölümler ve ilk cümleleri

| Bölüm | Durum | İlk cümle / başlangıç |
|---|---|---|
| Abstract | Yazılı | “Electrode-motion noise can obscure R peaks and reduce the reliability of simple ECG peak detectors.” |
| Introduction | Yazılı | “Electrode-motion artefacts can obscure ECG R peaks.” |
| Materials and methods | Yazılı | İlk alt bölüm “Data and evaluation windows”; “The variants 118e00, 118e06, 118e24, 119e00, 119e06, and 119e24 derive from only two base ECG recordings.” |
| Results | Yazılı | İlk içerik “Pooled F1 on noisy ten-second windows” tablosudur. |
| Discussion and limitations | Yazılı | “The six original NSTDB variants come from only two base recordings.” |
| Conclusion | Yazılı | “For the tested noisy windows and fixed detector settings, Butterworth preprocessing gave the highest pooled F1 point estimate across all six NSTDB variants and across four additional base ECGs at each tested synthetic-noise SNR.” |
| AI beyanı | Yazılı | “ChatGPT (Codex) assisted with code drafting, debugging, structure, and language.” |
| Kaynakça | Yazılı | Beş kayıt: NSTDB, MIT-BIH Arrhythmia Database ve üç yakın makale. |

`main.tex` içinde boş bölüm veya `% TODO` yoktur. Bölümler yazılı olsa da metin hâlâ taslaktır; yazılı olmak yayın için onaylandığı anlamına gelmez.

## Teknik kaynaklar

- Esas NSTDB analizi: `NSTDB_R_Tepesi_Tespiti_Analiz.ipynb`; altı sürüm (118/119 temeli × 0/6/24 dB), 360 Hz, her sürümde 78 gürültülü 10 saniyelik pencere. Ham `find_peaks`, dördüncü derece 5–20 Hz Butterworth ve `sym4` sekiz seviyeli dalgacık karşılaştırılır. `distance=0.30×fs`, `prominence=0.5`; eşleştirme ±150 ms; kayıt içi eşleştirilmiş pencere bootstrap'i 1.000 tekrardır.
- Esas sonuç dosyaları: `nstdb_3_yontem_pencere_sonuclari.csv`, `nstdb_3_yontem_bootstrap_ozeti.csv`; görsel `nstdb_3_yontem_f1_ga95.png`.
- Ek sentetik stres testi: `makale/dis_dogrulama.py` ve `makale/DIS_DOGRULAMA_PROTOKOLU.md`; MIT-BIH kayıtları 100/101/103/105, aynı `em` gürültü kesitiyle 0/6/24 dB, her kayıt ve SNR için 60 pencere. Sonuçları `makale/dis_dogrulama_pencere.csv`, `makale/dis_dogrulama_ozet.csv`, grafiği `makale/dis_dogrulama_f1.png`.
- `Untitled1 (1).ipynb` erken analiz defteridir. İki kişi yerine altı kişi varsayılmamalı; ek dört kayıt da doğal gürültülü hasta verisi olarak tanıtılmamalı.

## Farklı görünen sayılar ve açıklaması

| Dosyalar | Farklı görünen değerler | Kullanılacak açıklama |
|---|---|---|
| `Untitled1 (1).ipynb` ve `NSTDB_R_Tepesi_Tespiti_Analiz.ipynb` erken tam kayıt hücreleri | 118e24 tüm kayıt: ham F1 **0,971**, Butterworth F1 **0,998**. | Bunlar ilk temiz beş dakika ve temiz/gürültülü kısımları kapsayan farklı değerlendirme kapsamıdır. |
| `nstdb_3_yontem_bootstrap_ozeti.csv`, `README.md`, `makale/main.tex`, `makale/IDDIA_TABLOSU.md` | 118e24 yalnız gürültülü 10 saniyelik pencereler: ham F1 **0,946**, Butterworth F1 **0,997**. | Makaledeki ana sonuç için bu dosyadaki kapsam ve değerler kullanılır. Tam kayıt sonucu aynı metrik adıyla açıklamasız yan yana verilmez. |
| `makale/main.tex` ve `README.md` | İlk analizde **iki temel kayıt / altı SNR sürümü**; ek testte **dört farklı temel kayıt / üç SNR**. | İki ayrı deneydir, kişi sayıları toplanarak bağımsız klinik kohort iddiası kurulmaz. |

`makale/LITERATUR_OKUMA_KAYDI.md` içindeki Sanz-Guerrero karşılaştırmasında “bağımsız kayıt testi yok” cümlesi eskimişti: dört farklı temel EKG ile sentetik gürültü stres testi sonradan yapılmıştır. Bu bir sayı farkı değil, kapsam cümlesiydi; kayıt aynı anda güncellendi.

## Methodology görselleri

Mevcut `Materials and methods` bölümünde **TikZ akış diyagramı yoktur; algoritma kutusu da yoktur.** Bunlar Adım 1'de yalnız yöntem bölümüne eklenmelidir.
