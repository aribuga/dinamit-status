**DURUM**　/　30 Aralık 2026　/　Prototip

# İlk provaya hazır

Planlama rehberleri ve Blender araçları bir arada. Şimdi aynı çekimde kamera hareketinin ve oyuncu kimliğinin ne kadar korunduğunu sınayacağız.

| Beceri | Kamera hareketi | Oyunculuk tarifi |
|:---|:---|:---|
| **10** | **46** | **36** |

[Beceriler](#beceriler) · [Denemeler](#denemeler) · [Gelişmeler](#gelismeler)

## Nerede kaldık?

| Aşama | Durum |
|:---|:---|
| Plan kartı ve referans seçimi | Kullanıma hazır |
| Blender sahnesi ve kontrol kareleri | Mevcut araçlar pakette |
| Karakter ve ilk kare eşleştirme | Görsel kontrol gerekiyor |
| Dreamina / Seedance | Uçtan uca test bekliyor |

**Sıradaki karar**　Kamera hareketini korurken yüzdeki tepkiyi sadece oyunculuk tarifiyle değiştirebiliyor muyuz?

## Beceriler

**01 / Planlama**

- **Devamlılık** — Karakter, kostüm ve mekânın sabit özelliklerini kaydeder. Kesme öncesi ve sonrasında nesnelerin yerini ve kimde olduğunu karşılaştırır.
- **Çekim listesi** — Aksiyonu süre, kadraj ve kesme kararlarına böler.
- **Kamera** — Hareketi, hız değişimini ve son kadrajı tarif eder. Bazı hareketler ek işlem ister.
- **Oyunculuk** — Bakış, nefes, yüz ve gövde tepkilerini ayrı ayrı zamanlar. Tepki süresini oyuncunun olayı fark ettiği andan itibaren ölçer.

**02 / Sahne**

- **Blockout** — Blender’da ölçek, rota ve zamanlamayı basit şekillerle prova etmeyi sağlar. İşaretli anların hemen öncesini ve sonrasını kontrol karelerine ekler.
- **Karakter** — Yüz, kostüm ve açı referanslarını ayırır.
- **Mekân ve ilk kare** — Açılış görüntüsünü prova kamerasının perspektifiyle eşleştirmeyi tarif eder.
- **Görsel analizi** — Referanstaki ışık, malzeme ve kompozisyonu çözümler.

**03 / Teslim**

- **Video yönlendirmesi** — Her referansa bir görev verir. Seçilen düzeltmeyi tek bir video promptuna yansıtır, bekleyen notları dışarıda tutar.
- **Kontrol** — Taslağın ilk saptığı anı bulmaya ve yönetmen notunu tek bir düzeltmeye dönüştürmeye yardım eder. Plandaki devamlılık ve tepki zamanı hatalarını işaretler.

[46 kamera örneği](https://aicameramovements.com/) · [25 oyunculuk örneği](https://seedance-emotion-direction.vercel.app/)

Oyunculuk kütüphanesinde ayrıca 11 özgün tarif var. İfadesizlik, gecikmiş tepki ve yersiz sakinlik bunlardan üçü.

## Denemeler

**01 / Gövde kamerası**　·　Sırada

> Kadrajın ortasında yüz sabit kalıyor. Arkadaki duvarlar eğiliyor. Oyuncu bunu pek umursamıyor.

İlk turda yüzün boyutunu ve arka planın eğimini kontrol et. İkinci turda aynı hareketi koru, yalnızca tepkinin başladığı anı değiştir.

**02 / Sabit ikili**　·　Planlandı

Bir oyuncu konuşmayı bitirir. Diğeri kısa bir beklemeden sonra gülüşünü bastırır. Tepki doğru kişide ve doğru anda başlamalı.

**03 / Dikey yükseliş**　·　Planlandı

Kamera cepheye paralel yükselir. Hız değişirken pencere çizgileri ve son duruş korunmalı.

## Gelişmeler
{: #gelismeler }

<!-- update:2 -->
**30.12.2026 / Devamlılık ve tepki zamanı**  
Çekim planında bir nesne kesme sırasında açıklamasız yer değiştirirse veya oyuncunun tepkisi planlanandan erken başlarsa uyarı veriliyor. Kritik anların bir önceki ve bir sonraki karesi de kontrol sayfasına ekleniyor. Görüntüyü ayrıca kontrol etmek gerekiyor.

**30.12.2026 / Yönetmen notları**  
Her not için neyin korunacağı, neyin değişeceği ve sonucun nasıl kontrol edileceği ayrı ayrı yazılabiliyor. Video yönlendirmesine yalnızca seçilen düzeltme aktarılıyor.

<!-- update:1 -->
**26.12.2026 / Çekim planlama**  
Oyuncunun bir ayrıntıyı fark ettiği anla seyircinin onu gördüğü anı ayrı ayrı planlamak için çekim notları eklendi. Öneriler henüz denenmedi.

**26.12.2026 / Durum takibi**  
Ana dala birleştirilen pull request’ler için otomatik özet akışı kuruldu. İlk güncellemede çekim notları bu sayfaya aktarıldı.

**26.12.2026 / Dinamit**  
Codex için tek klasörden başlangıç hazırlandı. Beceri listesi, denemeler ve sürüm notları bu sayfada toplandı.

**v3 / Yönetmenlik**  
Kamera ve oyunculuk rehberleri eklendi. Üç çekim provası hazırlandı.

**v2 / Devamlılık**  
Karakter, mekân, video yönlendirmesi ve taslak kontrolü ayrı adımlara taşındı.

---

Ana dala birleştirilen değişiklikler bu sayfaya otomatik özetlenir. Doğrudan gönderimler bu akışın dışında kalır. Sayılar katalog kapsamını gösterir. Test sonuçları doğrulandıkça eklenir.

[Değişiklik geçmişi](https://github.com/aribuga/dinamit-status/commits/main/) · [Başa dön](#)
