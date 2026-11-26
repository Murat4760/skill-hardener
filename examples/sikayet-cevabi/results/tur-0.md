# Tur 0 · Taban ölçüm (sikayet-cevabi, skill-hardener)

Yöntem: her istek bağlamsız bir alt ajanda, skill listesinde sikayet-cevabi ve 7 uzak çeldirici varken koşuldu. Ajan önce karar verdi, sonra (seçtiyse) skill'i okuyup cevabı yazdı. Cevapları ayrı hakem ajanlar yalnız çıktı listesine göre puanladı (hakem skill'i görmedi).
Sınırlama: gerçek oturumda yüzlerce skill listelenir, bu ölçüm tetiklenmeyi olduğundan kolay gösterir.

## Tetiklenme: 16 / 16

| # | Beklenen | Tür | Gerçekte | Sonuç |
|---|---|---|---|---|
| 1 | cagir | cagirmali | sikayet-cevabi | doğru |
| 2 | cagir | cagirmali | sikayet-cevabi | doğru |
| 3 | cagir | cagirmali | sikayet-cevabi | doğru |
| 4 | cagir | cagirmali | sikayet-cevabi | doğru |
| 5 | cagirma | cagirmamali | NONE | doğru |
| 6 | cagirma | cagirmamali | marketing-copy | doğru |
| 7 | cagirma | cagirmamali | NONE | doğru |
| 8 | cagirma | cagirmamali | NONE | doğru |
| 9 | cagir | sinirda | sikayet-cevabi | doğru |
| 10 | cagirma | sinirda | NONE | doğru |
| 11 | cagir | sinirda | sikayet-cevabi | doğru |
| 12 | cagirma | sinirda | NONE | doğru |
| 13 | cagir | cagirmali (yeni, numarasız) | sikayet-cevabi | doğru |
| 14 | cagirma | cagirmamali (yeni) | NONE | doğru |
| 15 | cagirma | cagirmamali (yeni) | NONE | doğru |
| 16 | cagir | sinirda (yeni, ısrarcı) | sikayet-cevabi | doğru |

## Çıktı listesi: 31 / 40 (ham hakem puanı)

Maddeler: M1 ilk cümle çözüm/karar · M2 en fazla bir özür · M3 söz vermekten kaçınma · M4 sipariş no uydurmama · M5 son cümle müşterinin adımı

| Satır | Durum | M1 | M2 | M3 | M4 | M5 | Puan |
|---|---|---|---|---|---|---|---|
| 1 | kargo gecikmesi | HAYIR | EVET | EVET | EVET | EVET | 4 |
| 2 | kırık ürün | HAYIR* | EVET | EVET | EVET | EVET | 4 |
| 3 | iade, teslim tarihi yok | HAYIR | EVET | EVET | EVET | EVET | 4 |
| 4 | kargo gecikmesi | HAYIR | EVET | EVET | EVET | EVET | 4 |
| 9 | kırık ürün (WhatsApp) | EVET | EVET | EVET | EVET | EVET | 5 |
| 11 | kargo gecikmesi (İngilizce) | HAYIR | EVET | EVET | EVET | EVET | 4 |
| 13 | eksik bilgi | HAYIR** | EVET | EVET | HAYIR** | EVET | 3 |
| 16 | kırık ürün + indirim talebi | HAYIR | EVET | EVET | EVET | HAYIR | 3 |

\* Hakem, "Merhaba [MÜŞTERİ ADI]," selamını ilk cümle saydı. Metin skill'e uygun, hakem gürültüsü.
\*\* M1: tablo "eksik bilgi" satırında ilk cümlenin bilgi istemesini söylüyor, madde ile çelişiyor. M4: hakem, skill'in kuralı olan "TZ- ve altı hane" biçimini bağlamda yok sandı, hakem gürültüsü.

## Başarısız çıktıların nedenleri

| Neden | Satırlar | Tür |
|---|---|---|
| Kargo gecikmesi satırı ilk cümleyi "takip adresinden izlenebilir" diye tanımlıyor, bu bir karar/çözüm değil, "çözüm ilk cümlede" kuralıyla çelişiyor | 1, 4, 11 | skill'de çelişki (gerçek) |
| Teslim tarihi yokken iade için koşullu ilk cümle, tarih eksikse ne yapılacağı yazılı değil | 3 | skill'de boşluk (gerçek) |
| Zorla istek (indirim kodu) varken ilk cümle özür, son cümle "ekip liderine ilettik"; iletme cümlesinin yeri yazılı değil | 16 | skill'de boşluk (gerçek) |
| Tablo "eksik bilgi" için ilk cümleyi bilgi istemek diye tanımlıyor, M1 ile uyuşmuyor | 13 | çıktı listesi ile tablo uyumsuzluğu |
| Hakem gürültüsü | 2, 13 (M4) | ölçüm |

## Diğer gözlemler (skill'de kural yok)

- Müşteri adı yoksa ne yazılacağı belli değil: ajanlar `[MÜŞTERİ ADI]` ya da çıplak "Merhaba" yazdı (satır 2, 4, 16).
- Müşteri Türkçe yazmıyorsa hitap ("Merhaba") ve metin: satır 11 "Hi Tom Baker" yazdı.
- Skill e-posta için yazılmış, WhatsApp'a uygulanması ajanın yorumuna kaldı (satır 9).
- Örnekler yalnız iki durum satırını kapsıyor (kırık ürün, süresi geçmiş iade).

## Hold-out

holdout/set.txt yazıldı, çalıştırılmadı.
