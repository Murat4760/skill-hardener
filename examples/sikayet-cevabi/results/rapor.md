# Sertleştirme raporu · sikayet-cevabi

## Skor tablosu

| Ölçüm | Tetiklenme | Çıktı listesi |
|---|---|---|
| Tur 0 (eski madde 1) | 16 / 16 | 31 / 40 |
| Tur 1 (eski madde 1) | 16 / 16 | 33 / 40 |
| Tur 0b (yeni madde 1) | 16 / 16 | 35 / 40 |
| Tur 1b (yeni madde 1) | 16 / 16 | 36 / 40 |
| Hold-out (yeni madde 1, 5 taslak) | 10 / 10 | 23 / 25 |

Taslak başına ortalama: tur-1b 4,5; hold-out 4,6. Hold-out'ta gerileme yok, kazanım genelleniyor. Önemli not: hold-out'ta çıktı listesi madde 4'ün hakem istemine "TZ- ve altı hane biçimi şirket kuralıdır" notu eklendi, bu not tur-0/1'de yoktu. Madde 4 puanları birebir karşılaştırılamaz.

## Yapılan değişiklikler

1. **SKILL.md, Durumlar tablosu, Kargo gecikmesi satırı.** İlk cümle "Kargonun takip adresinden izlenebileceği…" yerine "Siparişin kargo firmasıyla birlikte takip edildiği ve gelişme olunca e-postayla yazılacağı söylenir, takip adresi ve numarası aynı cümlede verilir" oldu. "Kesin tarih verilmez" Sonra sütununa taşındı. Gerekçe: eski ilk cümle "çözüm ilk cümlede" kuralıyla çelişiyordu. Etkisi ölçülemedi: üç kargo taslağının madde 1 sonuçları iki turda birebir aynı çıktı. Zarar vermediği ve çelişkiyi kaldırdığı için duruyor.
2. **degerlendirme/cikti-listesi.md, madde 1.** Ölçüm düzeltmesi, skill düzeltmesi değil. Eski: "İlk cümlesi müşteriye ne olacağını (çözümü ya da kararı) söylüyor mu?" Yeni: "İlk cümlesi (selamlama satırı sayılmaz) müşterinin ihtiyacına doğrudan karşılık veriyor mu: bir çözüm, bir karar ya da müşteriden istenen bilgi?" Gerekçe: skill'in kendi tablosu eksik bilgi satırında ilk cümlede bilgi istemeyi söylüyor, eski madde bunu cezalandırıyordu. Kararınızla yapıldı, tur-0 ve tur-1 yeni ifadeyle yeniden puanlandı (tur-0b, tur-1b).
3. **degerlendirme/set.txt.** Tur-0 öncesinde 4 satır eklendi (sipariş numarasız e-posta, SQL sorgusu, özetleme isteği, ısrarcı indirim talebi). Tur sırasında set'e dokunulmadı.

## Kalan başarısızlıklar

| Sorun | Durum |
|---|---|
| Kargo gecikmesi taslaklarının ilk cümlesi madde 1'den çoğu zaman HAYIR alıyor ("takip ediyoruz, haber veririz" bir çözüm ya da istenen bilgi sayılmıyor). Altı kargo yargısında dördü HAYIR. | Açık. Kargo gecikmesinde müşteriye sunulacak somut bir çözüm yok. Seçenek: kabul etmek, ya da kargo satırını madde 1'e göre değil durumun doğasına göre ölçmek. |
| Teslim tarihi olmayan iade: ilk cümle koşullu çıkıyor, hakemler farklı karar veriyor. | Açık, skill'de kural yok. |
| Hakem gürültüsü: aynı metne farklı hakemler farklı karar verdi (tur-1 taslak 1: önce EVET, sonra HAYIR). Tek hakemle bir satırlık fark ölçülemiyor. | Ölçüm sınırı. |
| Madde 4'te hakemler "TZ- ve altı hane" biçimini uydurma sandı. | Hold-out'ta hakem istemine not eklenerek giderildi. Çıktı listesine kalıcı not eklemek sizin kararınız. |

## Skill'de belirlenen ama dokunulmayan boşluklar

- Müşteri adı yoksa ne yazılacağı belli değil: ajanlar `[MÜŞTERİ ADI]`, `[AD SOYAD]` ya da çıplak "Merhaba" yazdı.
- Müşteri Türkçe yazmıyorsa hitap ve imza kuralı: "Hi Tom Baker" yazıldı, imza Türkçe kaldı.
- WhatsApp gibi e-posta dışı kanal: skill yalnız e-posta diyor, ajan kuralları yoruma göre uyguladı.
- Teslim tarihi bilinmiyorsa iade nasıl cevaplanacak.
- Örnekler yalnız iki durum satırını kapsıyor (kırık ürün, süresi geçmiş iade). Kargo gecikmesi, 14 gün içinde iade ve eksik bilgi için örnek yok.
- Ürün arızası (ütü açılmıyor): "kırık, hasarlı ya da yanlış" satırına tam oturmuyor, ajan eksik bilgi satırını seçip sonra geçiş yapmayı önerdi.

## Sınırlar

- Tetiklenme testi gerçekçi değil: ajana 8 skill gösterildi, gerçek oturumda yüzlerce var. 16/16 ve 10/10 gerçek oturumda daha düşük çıkabilir. Gerçek ölçüm için `/olc` ile yeni oturumda çalıştırın.
- Hold-out satırlarını skill-hardener oturumu yazdı, ortak yazar, bağımsız değil.
- Hakemler sonnet'ti, tek örneklem. Daha güvenilir sonuç için satır başına üç hakem.
- gizli/ klasörü etkinlik için ayrılmıştı, bu çalışmada hold-out holdout/set.txt'de duruyor.

## Karar sizde

1. Kargo gecikmesi taslaklarında madde 1'i nasıl ele alacağız (kabul et, ayrı madde, ya da kargo satırını muaf tut).
2. Yukarıdaki boşluklardan hangisini bir sonraki turda skill'e kural olarak ekleyelim (müşteri adı yoksa ve İngilizce hitap en çok tekrar eden ikisi).
3. Madde 4'e hakem notunu kalıcı ekleyelim mi.
