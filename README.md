# Mühendislik Ders Çalışma Skill'i

Claude'u mühendislik dersleri için Türkçe konuşan, birebir çalıştıran bir hocaya çeviren skill. Konuyu anlatır, soru sorar, cevabını bekler, hatanı gösterir ve seni sınava hazırlar.

Tek bir derse bağlı değildir. Matematikten programlamaya, devre analizinden işletim sistemlerine kadar bütün derslerde kullanabilirsin.

> **Skill nedir?** Claude'a bir işi nasıl yapacağını anlatan talimat dosyalarıdır. Bir kez kurarsın, ders çalışmak istediğinde Claude bu talimatlara göre davranır.

## Kimler için?

| Seviyen | Mod | Ne yapar? |
|---|---|---|
| Hiç bilmiyorum | **Öğren** | Sıfırdan, küçük adımlarla ve çözümlü örneklerle öğretir |
| Az biliyorum, unuttum | **Hatırla** | Önce ne hatırladığını sorar, sadece eksik kalanı tamamlar |
| Biliyorum | **Pekiştir** | Konu anlatmadan soru sorar, zorluğu cevabına göre ayarlar |

Seviyeni bilmiyorsan 3 kısa soruyla kendisi belirler. Çalışırken cevaplarına göre mod değiştirir.

## Nasıl çalışır?

1. **Başlangıç:** Dersini, konunu ve sınav tarihini öğrenir. Ders notu veya slayt verirsen hocanın sırasını, gösterimini ve yöntemini esas alır.
2. **Seviye:** O konuyu ne kadar bildiğine bakıp uygun modu seçer.
3. **Çalışma:** Her seferinde tek bir fikir işler, soru sorar ve **durur**. Sen cevap vermeden çözümü göstermez.
4. **Değerlendirme:** Yanlışında önce ipucu verir. Hatanın kavram, yöntem, işlem ya da okuma hatası olduğunu söyler.
5. **Tekrar:** Zorlandığın konuları aklında tutar ve ilerleyen sorularda yeniden sorar.

## Özellikler

**Ders türüne göre ayrı yöntem**

| Tür | Nasıl çalıştırır? | Örnek dersler |
|---|---|---|
| Sayısal | Formülün ne zaman kullanılacağı, adım adım çözüm, birim kontrolü | Matematik, fizik, lineer cebir, devre analizi |
| Programlama | Kod izleme, hata bulma, kâğıda kod yazma | Nesneye yönelik programlama, veri yapıları |
| Teorik | Mantığını kurma, karşılaştırma, klasik sınav cevabı yazma | İşletim sistemleri, bilgisayar ağları |
| Tasarım | Senaryodan model çıkarma, hatalı modeli düzeltme | Veritabanı, UML, lojik devreler |
| Lab | Deney adımları, sonucu yorumlama | Elektronik lab, fizik lab |

**İstediğinde hazırlar**
- Gerçek sınavına benzeyen deneme sınavı ve değerlendirmesi
- Bir sayfalık formül ya da özet kâğıdı
- Yanlışlarından üretilen flashcard'lar
- Sınav tarihine göre çalışma takvimi
- Bir gün veya birkaç saat kaldıysa kısa plan

**Kaldığın yerden devam:** Bitirirken verdiği özeti sonraki sohbete yapıştırman yeterli.

## Kurulum

### En kolayı: linki Claude'a ver

Bu sayfanın linkini kopyala, Claude'a yapıştır ve şunu yaz:

> Bu repodaki skill'i kur: (repo linki)

- **Claude Code:** Claude dosyaları indirip skill klasörüne koyar. Sorarsa izin ver, sonra yeni bir oturum aç.
- **Claude uygulaması ve claude.ai:** Claude skill'i indirip sana dosya olarak verir. Dosyanın kartında kaydetme düğmesi varsa ona bas. Yoksa ya da Claude linke ulaşamazsa aşağıdaki elle kurulumu yap.

### Elle kurulum

1. Bu sayfadaki **`muhendislik-ders-calisma.zip`** dosyasını indir. Yeşil "Code > Download ZIP" düğmesini kullanma, o tüm depoyu indirir ve skill olarak yüklenmez.
2. Claude ayarlarında kod çalıştırma ve dosya oluşturma özelliğinin açık olduğunu kontrol et.
3. Zip dosyasını yükle. Menü, uygulama sürümüne göre değişebilir:
   - **Plugins > Add > Upload plugin**
   - Kenar çubuğunda **Customize** görüyorsan: **Customize > Skills > + > Create skill > Upload a skill**

Güncel adımlar: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

Claude Code'da elle kurmak için zip'i aç ve içindeki `muhendislik-ders-calisma` klasörünü kullanıcı klasöründeki `.claude/skills/` içine koy.

### Kurulumu yapan Claude için not

- Skill, bu depodaki `muhendislik-ders-calisma/` klasörüdür: `SKILL.md` ve `references/`. Betik ya da ek bağımlılık yoktur.
- Claude Code'da bu klasörü `~/.claude/skills/muhendislik-ders-calisma/` olarak kopyala. Aynı adda bir klasör varsa üzerine yazmadan önce kullanıcıya sor.
- Claude uygulamasında klasörün tamamını `muhendislik-ders-calisma.skill` olarak paketleyip kullanıcıya gönder. Yalnızca `SKILL.md` dosyasını kaydetme, `references/` eksik kalır.

## Kullanım

Ders notunu, slaytını veya çıkmış soruları ekle ve normal şekilde yaz:

- `Fizik vizem var, elektrik alanı hiç bilmiyorum, sıfırdan anlat`
- `Veri yapıları finaline 5 gün kaldı, takvim çıkar`
- `Lineer cebirde özdeğerleri biliyorum, soru sor`
- `İşletim sistemlerinden deneme sınavı yap`

Çalışmayı bitirirken özet iste. Sonraki sohbete yapıştırırsan kaldığın yerden devam eder.

> Claude hata yapabilir. Önemli formülleri ve sonuçları ders notundan kontrol et.

## Depoda ne var?

```
muhendislik-ders-calisma/
├── SKILL.md                    Ana talimatlar: seviyeler, modlar, değerlendirme
└── references/
    ├── ders-turleri.md         Ders türüne göre çalışma yöntemleri
    └── sinav-paketi.md         Deneme, formül kâğıdı, takvim
```

## Katkı

Öneri ve hatalar için issue açabilirsin.

Fikir kaynakları: [tutor-skill](https://github.com/robertchi312/tutor-skill) ve [claude-study-skills](https://github.com/noobotos1690/claude-study-skills). Metinler bu proje için baştan yazıldı.

## Lisans

[MIT](LICENSE)
