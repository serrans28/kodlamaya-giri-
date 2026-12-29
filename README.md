# Masal Sandığı

Sekiz Türk masalını okutan, kelimelerini Python ile inceleyen ve okuyucuya gerçek masal kitapları öneren bir web sitesi. Programlamaya Giriş dersi final projesi.

**Hazırlayan:** Serra Nur Salim
**Site:** https://serrans28.github.io/kodlamaya-giri-/

## Fikir

Masal → kelimeleri → kitap. Okuyucu bir masal açar, masalın altında kelime bulutunu ve anahtar kelimelerini görür. Bir kelimeye tıklayınca o konudaki masal kitapları Open Library'den gelir.

## Özellikler

- Sekiz masal, tema filtresi, Türkçe harflere duyarlı arama, yazı boyutu ayarı
- Her masal için okuma süresi, kelime bulutu, altı anahtar kelime ve en çok benzeyen masal
- Open Library API ile canlı kitap önerileri ve serbest kelime araması
- Google Colab analizinden grafikler ve kısa yorumlar
- Telefon, tablet ve bilgisayara uyumlu tasarım

## Klasör yapısı

```
index.html      Sitenin tamamı (HTML, CSS, JavaScript)
grafikler/      Notebook'un ürettiği grafikler ve masal_analizi.json
notebook/       Google Colab metin analizi (.ipynb)
rapor/          Final raporu (PDF)
```

## Siteyi çalıştırma

`index.html` dosyasına çift tıklamak yeterli. Kurulum gerekmez. Masallar internetsiz de okunur, kitap önerileri için internet gerekir. `grafikler` klasörü `index.html` ile aynı yerde durmalıdır.

## Notebook'u çalıştırma

1. [Notebook'u Colab'da aç](https://colab.research.google.com/github/serrans28/kodlamaya-giri-/blob/main/notebook/Masal_Sandigi_Metin_Analizi.ipynb)
2. **Çalışma zamanı → Tümünü çalıştır**'ı seç. Masallar yayındaki siteden kendiliğinden okunur.
3. Sonunda `masal_analizi.zip` iner. İçindeki dosyalar `grafikler/` klasörüne konur.

Anahtar kelimeler değişirse `masal_analizi.json` içeriği `index.html` dosyasındaki `const analiz=` satırına da kopyalanmalıdır.

Kullanılan kütüphaneler (hepsi Colab'da hazır gelir): pandas, nltk, scikit-learn, matplotlib, seaborn, wordcloud, plotly

## API

[Open Library Search API](https://openlibrary.org/developers/api) kullanılıyor. **API anahtarı gerekmez**, bu yüzden depoda gizli bilgi yoktur ve yapılandırma adımı yoktur.

- Kimliksiz kullanımda sınır saniyede 1 istektir. Site istekler arasında en az 1 saniye bırakır ve aynı aramayı tekrar göndermez.
- Sonuç yoksa Türk masalları gösterilir. Bağlantı hatasında kullanıcı uyarılır, masallar çalışmaya devam eder.

## Kaynaklar

- Masallar için yararlanılan kaynak: https://www.masal.org/
- Kitap bilgileri ve kapaklar: https://openlibrary.org
- Geliştirme sürecinde yapay zekâdan (ChatGPT ve Claude) destek alındı. Ayrıntılar raporda.
