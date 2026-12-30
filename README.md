# Hayal Panom

Tarayıcıda çalışan, tek dosyalık ve açık kaynaklı bir vision board oluşturucu. Hedeflerini, fikirlerini ve ilham veren görselleri sürükleyip düzenleyebileceğin kişisel bir panoda bir araya getir.

## Özellikler

- Cihazından fotoğraf ekle; görseller hiçbir sunucuya yüklenmez.
- Metin, not kartları ve çıkartmalar ekle.
- Öğeleri sürükleyerek taşı, köşelerinden boyutlandır ve döndür.
- Panonun arka plan rengini değiştir.
- Panonu JSON dosyası olarak kaydet ve daha sonra yeniden aç.
- Panoyu PNG olarak dışa aktar.
- Mobil ekranda ve masaüstünde kullan.
- Harici kütüphane veya kurulum gerektirmez; tarayıcıda yerel çalışır.

## Kullanım

1. Bu depoyu klonla veya `index.html` dosyasını indir.
2. `index.html` dosyasını güncel bir web tarayıcısında aç.
3. Soldaki araçlarla panona fotoğraf, metin, not veya çıkartma ekle.
4. Öğeleri seçip sürükle. Seçiliyken sağ alt köşedeki tutamaçla boyutlandır; döndürme düğmesine basarak 15 derecelik adımlarla döndür.
5. **Panoyu kaydet** ile düzenlenebilir bir JSON kopyası al. **Pano yükle** ile daha önce kaydettiğin JSON dosyasını aç.
6. **PNG olarak indir** ile yalnızca panoyu görsel olarak dışa aktar.

Metin ve notları düzenlemek için kartın üzerine çift tıkla. Seçili öğeyi **Delete** veya **Backspace** ile silebilirsin. Dokunmatik ekranda öğeleri parmağınla taşıyabilirsin.

## Gizlilik

Uygulama tamamen tarayıcıda çalışır. Eklediğin fotoğraflar cihazında kalır; uygulama herhangi bir sunucuya istek göndermez. Panonu başka cihaza taşımak için JSON dosyasını kendin kaydedip aktar.

## Geliştirme

Uygulama düz HTML, CSS ve JavaScript kullanır. Geliştirme sunucusu veya derleme adımı yoktur. Değişiklikleri `index.html` içinde yapıp dosyayı tarayıcıda yenilemen yeterli.

## Lisans

MIT lisansı. Ayrıntılar için [`LICENSE`](LICENSE) dosyasına bak.
