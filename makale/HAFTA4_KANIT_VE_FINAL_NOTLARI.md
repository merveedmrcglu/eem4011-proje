# EEM4011 Hafta 4 — kanıt ve final hazırlığı

## Bu haftaki makale bölümleri

`main.tex` dosyasındaki Results, Discussion and limitations, Introduction ve Conclusion bölümleri 18 Aralık 2026 formunun Adım 2–5 istekleri için gözden geçirildi. Önceden onaylanan Materials and methods metni değiştirilmedi. Makaledeki dört bölüm İngilizcedir.

| Makaledeki öğe | Veri / dayanak |
|---|---|
| Tablo `tab:f1`: altı NSTDB sürümünde F1 | `../nstdb_3_yontem_bootstrap_ozeti.csv`, `F1_pooled`; her sürüm için 78 pencere. |
| Şekil `fig:f1`: F1 ve %95 aralık | `nstdb_3_yontem_f1_ga95.png`; temel sayılar `../nstdb_3_yontem_bootstrap_ozeti.csv` dosyasında. |
| 118e24 Butterworth–ham farkı 0,051; %95 aralık 0,041–0,061 | `../nstdb_3_yontem_bootstrap_ozeti.csv`, `Butterworth - Ham F1 farkı` satırı. |
| Tablo `tab:external`: dört ayrı temel EKG ile sentetik gürültüde havuzlanmış F1 | `dis_dogrulama_ozet.csv`, `kayit=TOPLAM` satırları; her SNR ve yöntem için 240 pencere. |
| Şekil `fig:external`: kayıt bazında F1 | `dis_dogrulama_f1.png`; veri `dis_dogrulama_ozet.csv` dosyasındaki kayıt satırlarında. |
| 103 kaydı, 6 dB: dalgacık 0,938, Butterworth 0,929 | `dis_dogrulama_ozet.csv`, `kayit=103`, `snr_db=6`. |
| Girişteki literatür karşılaştırma tablosu | `IDDIA_TABLOSU.md` ve `LITERATUR_OKUMA_KAYDI.md`; yeni kaynak eklenmedi. |

NSTDB'nin altı sürümü iki temel kayıttan türetilmiştir. Güven aralıkları yalnız kayıt içindeki pencerelerin yeniden örneklenmesine dayanır. Dört ek kayıtta aynı gürültü kesiti sentetik olarak kullanılmıştır. Bu nedenle sonuçlar bağımsız hasta topluluğuna genellenmez.

## Final sınavı için eldeki bilgiler

- Eşleştirilen arkadaş: **Sinan Gürel**. Makalenin yazar satırına eklendi. Onun makalesinin konusu, ana sonucu, şekli/tablosu, güçlü yönü ve sınırlılığı, makalesi görülmeden doldurulmamalıdır.
- Kendi makalenin konusu: elektrot hareketi gürültüsü altında R tepesi bulmada ham sinyal, Butterworth ve dalgacık ön işlemesinin karşılaştırılması.
- Amaç: sabit tepe bulucu ayarlarında ön işlemenin F1 değerini nasıl etkilediğini test etmek; sınırlı bir ek kayıt stres testi yapmak.
- Akış diyagramı: `main.tex` içindeki `fig:workflow` TikZ şekli.
- Ana denklem: $F_1=2TP/(2TP+FP+FN)$; TP doğru eşleşen tepe, FP eşleşmeyen tahmin, FN kaçırılan referans tepedir. Eşleştirme toleransı ±150 ms.
- Değiştirilen koşul: SNR = 0, 6, 24 dB. Altı NSTDB sürümünün F1 değerleri `tab:f1` tablosunda, ek sentetik testin değerleri `tab:external` tablosunda. Filtre bandı 5–20 Hz ve diğer bulucu parametreleri testler arasında sabittir; bant için denenmiş alternatif değerler uydurulmamalıdır.
- Dergi adı, gönderim tarihi ve gönderim numarası: **henüz yok**. Öğretmenin yanında gerçek gönderim yapılınca gerçek kayıt bilgileri yazılmalıdır. Taslaktaki `\\journal{...}` başlığı kesin dergi seçimi sayılmaz.

## Güvenlik

Formun Hafta 4 notu okundu. `.gitignore` içine `.env`, `kaggle.json`, `*.pem`, `*.key` eklendi. Bu kurallar önceden izlenen dosyaları veya Git geçmişini temizlemez. Giriş bilgileri, API anahtarları ve şifreler makaleye, forma veya depoya eklenmemelidir.
