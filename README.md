# 2027 Anı Kavanozu

Her hafta bittiğinde o haftanın güzel bir anını yazıp kavanoza attığın, 31 Aralık 2027'de hepsini birden açıp okuduğun dijital bir anı kavanozu.

![Kavanozun yıl boyunca dolması](kavanoz-dolum.png)

*Görseldeki kağıtlar deneme notlarıdır.*

## Nasıl çalışıyor?

- Bir haftaya ancak o hafta bitince yazılabiliyor. İlk kağıt 8 Ocak 2027 Cuma günü açılıyor.
- Kaçırılan haftalara sonradan yazılabiliyor.
- Atılan not kavanoz açılana kadar görünmüyor, yalnızca son atılan not geri alınabiliyor.
- 52 yuvarlak, hangi haftaların dolu olduğunu gösteriyor.
- 31 Aralık 2027'de "Kavanozu aç" düğmesi çıkıyor ve bütün notlar sırayla okunuyor.

## Teknik

Tek dosya: `index.html`. HTML, CSS ve JavaScript ile yazıldı, derleme adımı yok. Kavanoz ve kağıtlar kodla çizilen SVG'ler.

Notlar bu depoda **değil**. Sayfa bir Claude artifact'i olarak çalışıyor ve notları oradaki özel veritabanında (`claude.use('db')`) saklıyor. `index.html` başka bir yerde açılırsa tasarım görünür ama not kaydedilmez.

## Kaynak

Fikir, [Psikolog Eylül Özgün'ün paylaşımından](https://www.tiktok.com/@psk.eylulozgun/photo/7724421097743076628) geliyor. Dijital tasarım Claude ile birlikte yapıldı.
