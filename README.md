# 2027 Anı Kavanozu

Her hafta bittiğinde o haftanın güzel bir anını yazıp kavanoza attığın, 31 Aralık 2027'de hepsini birden açıp okuduğun dijital bir anı kavanozu.

**Kavanozu aç:** https://zeynepsudedemir10.github.io/ani-kavanozu-2027/

![Kavanozun yıl boyunca dolması](kavanoz-dolum.png)

*Görseldeki kağıtlar deneme notlarıdır.*

## Nasıl çalışıyor?

- Bir haftaya ancak o hafta bitince yazılabiliyor. İlk kağıt 8 Ocak 2027 Cuma günü açılıyor.
- Kaçırılan haftalara sonradan yazılabiliyor.
- Atılan not kavanoz açılana kadar görünmüyor, yalnızca son atılan not geri alınabiliyor.
- 31 Aralık 2027'de "Kavanozu aç" düğmesi çıkıyor ve bütün notlar sırayla okunuyor.

## Notlar nerede duruyor?

Yalnızca kavanozu kullandığın cihazdaki tarayıcıda (`localStorage`). Hiçbir not bu depoya ya da bir sunucuya gitmez. Tarayıcı verileri silinirse notlar da silinir, bu yüzden sayfadaki **Yedeğimi indir** düğmesini ayda bir kullan.

iPhone'da ilk notunu yazmadan önce sayfayı ana ekrana ekle ve hep oradan aç.

## Dosyalar

- `index.html`: web sürümü. HTML, CSS ve JavaScript, derleme adımı yok.
- `claude/index.html`: Claude artifact sürümü. Notları Claude'daki özel veritabanında saklar, yalnızca Claude içinde kayıt yapar.

## Claude sürümündeki ek özellikler

- Her nota en fazla 4 fotoğraf ya da video eklenebiliyor.
- **Günlük duygularım:** her günün yuvarlağı o gece 23.30'da açılıyor ve en çok iki duyguyla boyanıyor. Yıl sonunda hangi duygunun kaç gün yaşandığı özetleniyor.
- **Günün sözü:** gün boyandıktan sonra düğmeye basınca Claude o duyguya göre kısa bir söz yazıyor (`claude.use('sample')`). Her güne tek söz var.

<img src="claude/duygu-gunlugu.png" alt="Günlük duygular takvimi" width="320">

*Görseldeki günler deneme verisidir. Web sürümünde bu özellikler yok.*

## Kaynak

Fikir, [Psikolog Eylül Özgün'ün paylaşımından](https://www.tiktok.com/@psk.eylulozgun/photo/7724421097743076628) geliyor. Dijital tasarım Claude ile birlikte yapıldı.

Zeynep Sude Demir
