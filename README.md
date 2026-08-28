# Marketing A/B Testing Analizi 

Bu layihə bir marketinq kampaniyasının (istifadəçilərə reklam göstərilməsi — `ad`) alış-veriş etmə ehtimalına ("conversion") təsirini statistik olaraq qiymətləndirir. Nəzarət qrupuna (`psa`) reklam əvəzinə ictimai xidmət elanı göstərilib.

Bu versiya əvvəlki analizin üzərinə qurulub və aşağıdakı təkmilləşdirmələri əlavə edir: **effekt ölçüsü + etibarlılıq intervalı**, **izahedici mətn hissələri**, **funksiyalara bölünmüş, təkrarsız kod**, **bootstrap əsaslı sağlamlıq yoxlaması** və **korrelyasiya/səbəb-nəticə fərqinə dair qeydlər**.

## Məlumat toplusu

Fayl: `marketing_AB.csv` — 588,101 sətir:

| Sütun | Təsvir |
|---|---|
| `user id` | İstifadəçinin unikal ID-si |
| `test group` | İstifadəçinin qrupu: `ad` (reklam göstərilib) və ya `psa` (nəzarət qrupu) |
| `converted` | İstifadəçinin alış-veriş edib-etmədiyi (True/False) |
| `total ads` | İstifadəçiyə göstərilən ümumi reklam sayı |
| `most ads day` | Reklamın ən çox göstərildiyi həftənin günü |
| `most ads hour` | Reklamın ən çox göstərildiyi saat |

## Notebook strukturu

1. **Məlumatların yüklənməsi və təmizlənməsi** — `Unnamed: 0` silinir, `drone()` (bu datasetdə sətir silmir, amma pipeline üçün saxlanılır).
2. **Təsviri statistika** — qruplar üzrə istifadəçi sayı və konversiya faizi.
3. **Statistik test + effekt ölçüsü** — `run_ab_test()` funksiyası bir dataset alıb aşağıdakıları qaytarır:
   - Xi-kvadrat statistikası və p-dəyəri
   - Mütləq fərq (faiz punktu) və nisbi artım (lift, %)
   - **Cohen's h** effekt ölçüsü
   - Fərq üçün **95% etibarlılıq intervalı**
   
   Bu funksiya həm ilkin, həm balanslaşdırılmış datasetlərdə təkrar istifadə olunur ki, kod təkrarlanmasın.
4. **Vizuallaşdırma** — qrup, gün, reklam sayı və saat üzrə konversiya qrafikləri. Bar-chart annotasiyası `annotate_bars()` funksiyasına çıxarılıb (əvvəlki versiyada hər qrafikdə təkrarlanırdı). Reklam sayı və saat qrafiklərinin üstündə **korrelyasiya vs səbəb-nəticə** xəbərdarlığı var.
5. **Bootstrap sağlamlıq yoxlaması** — tək təsadüfi nümunə əvəzinə `ad` qrupundan **200 dəfə** təkrar təsadüfi nümunə (`psa` ölçüsündə) götürülür, hər dəfə test təkrarlanır və nəticələrin (p-dəyəri, fərq) paylanması analiz olunur — nəticənin təsadüfi seçimdən asılı olub-olmadığını yoxlamaq üçün.
6. **Yekun nəticələr** — tapıntıların qısa xülasəsi.

## Əsas tapıntılar

- `ad` qrupunda konversiya nisbəti `psa` qrupundan yüksəkdir və fərq xi-kvadrat testi ilə statistik əhəmiyyətlidir (p < 0.05) — həm ilkin, həm 200 dəfə təkrarlanan balanslaşdırılmış datasetdə.
- **Effekt ölçüsü (Cohen's h) kiçikdir** — n≈588K kimi böyük nümunə ölçüsündə kiçik fərqlər də statistik əhəmiyyətli çıxa bilər, ona görə nəticə təkcə p-dəyəri ilə deyil, mütləq/nisbi fərq və biznes kontekstiylə birlikdə qiymətləndirilməlidir.
- Bootstrap təkrarları nəticənin sabit (robust) olduğunu göstərir — əhəmiyyətli çıxan təkrarların payı və fərqin paylanması notebook-da göstərilir.
- Reklam sayı və saat üzrə tendensiyalar **yalnız korrelyativdir** (təsadüfi təyin edilməyib) — bunlar səbəb-nəticə iddiası kimi deyil, gələcək hədəflənmiş eksperimentlər (frequency capping, dayparting) üçün hipotеza mənbəyi kimi təqdim olunur.

## İstifadə olunan texnologiyalar

- **Python** (Jupyter Notebook)
- `pandas`, `numpy` — məlumat emalı və hesablamalar
- `scipy.stats` (`chi2_contingency`, `norm`) — statistik test və etibarlılıq intervalı
- `matplotlib`, `seaborn` — vizuallaşdırma

## İşə salma

```bash
pip install pandas numpy scipy matplotlib seaborn jupyter
jupyter notebook A_Btesting_v2.ipynb
```

`marketing_AB.csv` faylı notebook ilə eyni qovluqda olmalıdır.

> **Qeyd:** Bootstrap addımı (200 təkrar) tam datasetdə bir neçə saniyə çəkə bilər; sürəti artırmaq üçün `N_ITER` dəyərini azalda bilərsiniz.

