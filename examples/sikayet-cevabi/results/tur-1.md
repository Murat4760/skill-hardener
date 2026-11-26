# Tur 1 · Kargo gecikmesi satırı (sikayet-cevabi, skill-hardener)

Tek değişiklik: SKILL.md "Durumlar" tablosunda Kargo gecikmesi satırının ilk cümlesi. Önce: "Kargonun takip adresinden izlenebileceği, adres ve takip numarasıyla söylenir". Sonra: "Siparişin kargo firmasıyla birlikte takip edildiği ve gelişme olunca e-postayla yazılacağı söylenir, takip adresi ve numarası aynı cümlede verilir". "Kesin tarih verilmez" "Sonra" sütununa taşındı.

Yöntem tur-0 ile aynı. Yalnız skill'i tetikleyen 8 satır yeniden koşuldu (description değişmedi, 8 tetiklememe satırı etkilenmez, tetiklenme 16/16 sayıldı). Satır 2'nin taslağı tur-0 ile kelimesi kelimesine aynı çıktığı için tur-0 puanı kullanıldı.

## Yan yana

| Satır | Durum | Tur 0 | Tur 1 | Not |
|---|---|---|---|---|
| 1 | kargo gecikmesi | 4 | 5 | M1 düzeldi |
| 2 | kırık ürün | 4* | 4* | taslak aynı, M1 hakem gürültüsü |
| 3 | iade, teslim tarihi yok | 4 | 4 | M1 hâlâ koşullu ilk cümle |
| 4 | kargo gecikmesi | 4 | 4 | M1 hâlâ HAYIR ("takip ediyoruz, bekleyin" karar sayılmadı) |
| 9 | kırık ürün (WhatsApp) | 5 | 5 | |
| 11 | kargo gecikmesi (İngilizce) | 4 | 4 | M1 hâlâ HAYIR |
| 13 | eksik bilgi | 3 | 4 | M4 hakem gürültüsü kalktı, M1 hâlâ HAYIR (tablo gereği) |
| 16 | kırık + indirim talebi | 3 | 3 | M5 düzeldi, M4 hakem gürültüsüyle HAYIR oldu, M1 HAYIR |
| **Toplam** | | **31 / 40** | **33 / 40** | |
| Tetiklenme | | 16 / 16 | 16 / 16 | |

## Yorum

- Ham artış +2, gerçek artış daha küçük: satır 1'deki +1 değişiklikten, satır 13'teki +1 hakem değişkenliğinden geliyor (M4'te hakemin skill'deki biçim kuralını bilmemesi). Satır 16'da aynı gürültü M4'ü bu kez düşürdü, M5'in düzelmesi de bu tür yan etkiye eşit.
- Değişiklik üç kargo taslağından yalnız birinde M1'i düzeltti (satır 1). Satır 4 ve 11 aynı cümle yapısıyla M1'den HAYIR aldı. Hakemler aynı cümleyi farklı değerlendirdi: bu örneklem boyutunda hakem gürültüsü değişikliğin etkisiyle aynı büyüklükte.
- Önceden doğru olan hiçbir satır yanlışa dönmedi, geri alma gerekmedi.

## Kalan kayıplar (8 taslakta 5 tane M1)

| Neden | Satırlar |
|---|---|
| Çıktı listesi M1 ("çözümü ya da kararı söylüyor mu") ile skill tablosu uyuşmuyor: eksik bilgi satırı ilk cümlede bilgi istemeyi söylüyor, kargo satırının bildirilecek bir çözümü yok | 4, 11, 13, 16 |
| Teslim tarihi yokken iade: skill'de ne yazılacağı açık değil, taslak koşullu cümleyle başlıyor | 3 |

M1 maddesi, skill'in kendi tablosunun iki satırıyla çelişiyor. Skill'i M1'e uydurmak tablodaki doğru davranışı bozar. Önerilen düzeltme çıktı listesi tarafında (kullanıcının dosyası, kararı kullanıcıda).

## Hold-out

holdout/set.txt hâlâ çalıştırılmadı.
