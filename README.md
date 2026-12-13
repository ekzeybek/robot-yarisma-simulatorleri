# Robot Yarışma Simülatörleri

Robot yarışmalarına hazırlanan öğrenciler ve öğretmenler için **tarayıcıda çalışan, kurulum gerektirmeyen, Türkçe eğitim simülatörleri**. Her simülatör tek bir HTML dosyasıdır; dış kütüphane, CDN veya yazı tipi kullanmaz ve internetsiz de çalışır.

🔗 **Canlı demo:** <https://ekzeybek.github.io/robot-yarisma-simulatorleri/>

## Simülatörler

| Simülatör | Durum | Bağlantı |
| --- | --- | --- |
| Sumo robot (mini sumo dohyo) | ✅ Hazır | [sumo/index.html](sumo/index.html) |
| Çizgi izleyen robot (PID) | ✅ Ayrı depoda | [Demo](https://ekzeybek.github.io/cizgi-izleyen-robot-pid/) · [Depo](https://github.com/ekzeybek/cizgi-izleyen-robot-pid) |
| Labirent çözen robot | ⏳ Yakında | – |
| Denge robotu | ⏳ Yakında | – |
| Engelden kaçan robot | ⏳ Yakında | – |
| Robot kol kinematiği | ⏳ Yakında | – |

### Sumo robot simülatörü neler sunar?

- Kuşbakışı mini sumo dohyosu (siyah daire, beyaz kenar çizgisi) ve iki robot.
- Öğrenci robotunda 2 zemin sensörü (sol ön, sağ ön) ve ayarlanabilir menzil/açıya sahip mesafe sensörleri (ön, sol, sağ).
- Strateji ayarları: arama deseni (yerinde dönme, daire, zikzak), saldırı hızı, kenardan kaçış (geri gitme süresi ve dönüş açısı), 5 saniyelik başlangıç gecikmesi.
- Rakip davranışları: duran, rastgele gezen, agresif takipçi, kenar tutucu.
- Basit fizik: diferansiyel sürüş, kütle, itişme ve sürtünme. Ringden çıkan tur kaybeder. Üç turluk maç (önce 2 galibiyet).
- Canlı sensör değerleri, motor PWM çubukları ve olay günlüğü.
- **Kod modu:** `function strateji(s) { return { sol, sag }; }` fonksiyonunu kendin yaz; hatalar Türkçe gösterilir.
- Sayfanın altında **ders deneyleri** (sensör menzili, arama desenleri, hız–kenar dengesi).

## Çevrimdışı çalıştırma

1. Depoyu indir: **Code → Download ZIP** (ya da `git clone https://github.com/ekzeybek/robot-yarisma-simulatorleri.git`).
2. Klasörü aç ve `index.html` dosyasına çift tıkla; ya da doğrudan `sumo/index.html` dosyasını aç.
3. Kurulum, derleme veya internet bağlantısı gerekmez. Güncel bir Chrome, Edge, Firefox veya Safari yeterlidir.

İstersen yerel sunucu da kullanabilirsin: `python3 -m http.server` ve ardından tarayıcıda `http://localhost:8000` adresini aç.

## Katkıda bulunma

Hata bildirimi, yeni simülatör fikri ve düzeltmelere açığız. Lütfen önce [CONTRIBUTING.md](CONTRIBUTING.md) dosyasını oku. Kısaca: **bağımlılık yok, her simülatör tek dosya, arayüz ve belgeler Türkçe.**

## Yol haritası

- [x] Sumo robot simülatörü
- [x] Çizgi izleyen robot (PID) simülatörü (ayrı depo)
- [ ] Labirent çözen robot (sağ el kuralı ve flood-fill karşılaştırması)
- [ ] Denge robotu (ters sarkaç, PID)
- [ ] Engelden kaçan robot (ultrasonik sensör)
- [ ] Robot kol kinematiği (ileri ve ters kinematik)
- [ ] İngilizce arayüz seçeneği
- [ ] Öğretmenler için ders etkinliği kâğıtları

## Lisans

[0BSD](LICENSE): dilediğin gibi kullanabilir, değiştirebilir ve dağıtabilirsin. © 2026 Enderhan Kocazeybek
