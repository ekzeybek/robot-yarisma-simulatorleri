# Katkı Rehberi

Robot Yarışma Simülatörleri’ne katkı vermek istediğin için teşekkürler! Bu proje öğrenciler ve öğretmenler içindir; bu yüzden kolay erişilebilir ve sade kalmasını istiyoruz.

## Temel ilkeler

1. **Bağımlılık yok.** Harici kütüphane, framework, CDN, web yazı tipi veya derleme adımı eklemeyin. Yalnızca düz HTML, CSS ve JavaScript.
2. **Her simülatör tek dosya.** Bir simülatör, kendi klasöründeki tek bir `index.html` içinde (HTML + CSS + JS) yaşar. Örnek: `sumo/index.html`.
3. **Çevrimdışı çalışmalı.** Dosya internetsiz, çift tıklanarak açılınca (file://) da çalışmalı.
4. **Türkçe.** Arayüz metinleri, hata mesajları ve belgeler Türkçe olmalı; Türkçe karakterleri (ç, ğ, ı, ö, ş, ü) doğru kullanın.
5. **Erişilebilirlik.** Etiketler, `aria-*` nitelikleri, klavye ile kullanım ve yeterli renk karşıtlığı gözetin.
6. **Lisans.** Katkınız projenin lisansı olan [0BSD](LICENSE) ile yayımlanır.

## Nasıl katkı verilir?

1. Depoyu fork’layın ve yeni bir dal açın (örn. `labirent-simulatoru`).
2. Değişikliğinizi yapın. Yeni simülatör ekliyorsanız `<ad>/index.html` oluşturun, ana `index.html` içinde kartını ekleyin ve `README.md` tablosunu güncelleyin.
3. Tarayıcıda dosyayı doğrudan açıp deneyin; konsolda hata olmamalı.
4. Ne değiştiğini ve nedenini kısaca anlatan bir pull request açın; mümkünse ekran görüntüsü ekleyin.

## Hata bildirimi ve fikirler

Issue açarken şunları yazın: kullandığınız tarayıcı ve sürümü, hatayı oluşturan adımlar, beklediğiniz ve gördüğünüz sonuç. Yeni simülatör önerilerinde hangi yarışma kategorisini hedeflediğini ve öğrencilerin neyi öğreneceğini belirtin.

## Kod stili

- Okunabilir, yorumlu ve sade kod tercih edilir. Öğrenciler kaynak kodu okuyabilir.
- Girintiler 2 boşluktur.
- Fizik birimleri açıkça belirtilmeli (cm, sn, g gibi).
