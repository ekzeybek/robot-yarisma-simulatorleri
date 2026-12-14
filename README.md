# Robot Yarışma Simülatörleri

Robot yarışmalarına hazırlanan öğrenciler ve öğretmenler için **tarayıcıda çalışan, kurulum gerektirmeyen, Türkçe eğitim simülatörleri**. Her simülatör tek bir HTML dosyasıdır; dış kütüphane, CDN veya yazı tipi kullanmaz ve internetsiz de çalışır.

🔗 **Canlı demo:** <https://ekzeybek.github.io/robot-yarisma-simulatorleri/>

## Simülatörler

| Simülatör | Durum | Bağlantı |
| --- | --- | --- |
| Sumo robot (mini sumo dohyo) | ✅ Hazır | [sumo/index.html](sumo/index.html) |
| Çizgi izleyen robot (PID) | ✅ Hazır (kendi deposunda) | [Demo](https://ekzeybek.github.io/cizgi-izleyen-robot-pid/) · [Depo](https://github.com/ekzeybek/cizgi-izleyen-robot-pid) |
| Labirent çözen robot | ✅ Hazır | [labirent/index.html](labirent/index.html) |
| Denge robotu | ✅ Hazır | [denge/index.html](denge/index.html) |
| Engelden kaçan robot | ✅ Hazır | [engel/index.html](engel/index.html) |
| Robot kol kinematiği | ✅ Hazır | [kol/index.html](kol/index.html) |

### Sumo robot simülatörü neler sunar?

- Kuşbakışı mini sumo dohyosu (siyah daire, beyaz kenar çizgisi) ve iki robot.
- Öğrenci robotunda 2 zemin sensörü (sol ön, sağ ön) ve ayarlanabilir menzil/açıya sahip mesafe sensörleri (ön, sol, sağ).
- Strateji ayarları: arama deseni (yerinde dönme, daire, zikzak), saldırı hızı, kenardan kaçış (geri gitme süresi ve dönüş açısı), 5 saniyelik başlangıç gecikmesi.
- Rakip davranışları: duran, rastgele gezen, agresif takipçi, kenar tutucu.
- Basit fizik: diferansiyel sürüş, kütle, itişme ve sürtünme. Ringden çıkan tur kaybeder. Üç turluk maç (önce 2 galibiyet).
- Canlı sensör değerleri, motor PWM çubukları ve olay günlüğü.
- **Kod modu:** `function strateji(s) { return { sol, sag }; }` fonksiyonunu kendin yaz; hatalar Türkçe gösterilir.
- Sayfanın altında **ders deneyleri** (sensör menzili, arama desenleri, hız–kenar dengesi).

### Labirent çözen robot

- 8×8, 12×12 ve 16×16 rastgele labirent. Aynı tohum sayısı her zaman aynı labirenti verir, böylece sınıfta herkes aynı labirentte çalışabilir.
- Hedef ortadaki 2×2 alan (micromouse gibi) ya da sağ üst köşe. İstenirse bazı iç duvarlar kaldırılarak döngülü labirent yapılır.
- Sağ el kuralı, sol el kuralı ve taşma (flood-fill) algoritması. Taşmada robot önce keşfeder, başlangıca döner, sonra bildiği en kısa yoldan hızlı koşu yapar.
- Adım sayısı, ziyaret edilen hücre, yol uzunluğu, simülasyon süresi ve en kısa yol. Hız ayarı ve tek adım düğmesi var.
- "Algoritmaları karşılaştır" düğmesi sonuçları bir tabloda yan yana gösterir.
- **Kod modu:** `function adim(s) { return 'ileri'; }` ile kendi algoritmanı yaz (`'ileri'`, `'sag'`, `'sol'`, `'geri'`, `'dur'`).

### Denge robotu

- İki tekerlekli denge robotu, ters sarkaç modeliyle yandan görünüş.
- Kp, Ki, Kd ve hedef açı kaydırıcıları; P, I ve D katkıları ayrı ayrı görünür.
- Sola/sağa itme düğmeleri (darbe büyüklüğü ayarlanır), sensör gürültüsü, motor gücü ve kontrol döngüsü süresi (5–50 ms).
- Son 10 saniyenin eğim açısı ve motor çıkışı grafiği.
- **Kod modu:** `function kontrol(s) { return pwm; }` ile kendi denetleyicini yaz.

### Engelden kaçan robot

- 3 m × 2 m arena, diferansiyel sürüşlü robot ve üç ultrasonik mesafe sensörü (HC-SR04 gibi). Menzil, ses konisi, yan sensör yönü ve ölçüm gürültüsü ayarlanır.
- Hazır arenalar (oda, koridor, masa ayakları, boş), tohumlu rastgele arena ve fareyle kutu/silindir ekleyip silme.
- Hazır strateji: güvenli mesafe, seyir ve dönüş hızı, engel görünce hangi yöne döneceği.
- Ölçümler: çarpma sayısı, alınan yol, kapsama (gezilen alan yüzdesi), ortalama hız. Kapsama haritası ve iz gösterilebilir.
- **Kod modu:** `function surus(s) { return { sol, sag }; }` ile kendi stratejini yaz.

### Robot kol kinematiği

- Yandan görünen 2 veya 3 eklemli düzlemsel kol. Kol boyları ve eklem sınırları değiştirilebilir.
- İleri kinematik: açı kaydırıcılarıyla eklemleri çevir, uç noktasının koordinatlarını gör.
- Ters kinematik: çizim alanına tıkla/sürükle ya da X, Z değerini yaz. Dirsek yukarı/aşağı seçimi, 3 eklemde uç açısını sabit tutma.
- Çalışma alanı gösterimi, servo hızı ayarı.
- 40 mm küplerle al ve bırak görevi: üç küpü yeşil alana taşı.
- **Kod modu:** `git(x, z)`, `eklem(t1, t2, t3)`, `kavra()`, `birak()`, `bekle(ms)`, `ucAcisi(derece)` komutlarıyla kol programı yaz.

Her simülatörün altında o konuya göre hazırlanmış **ders deneyleri** bulunur.

## Çevrimdışı çalıştırma

1. Depoyu indir: **Code → Download ZIP** (ya da `git clone https://github.com/ekzeybek/robot-yarisma-simulatorleri.git`).
2. Klasörü aç ve `index.html` dosyasına çift tıkla; ya da doğrudan istediğin simülatörün klasöründeki `index.html` dosyasını aç (örneğin `labirent/index.html`).
3. Kurulum, derleme veya internet bağlantısı gerekmez. Güncel bir Chrome, Edge, Firefox veya Safari yeterlidir.

İstersen yerel sunucu da kullanabilirsin: `python3 -m http.server` ve ardından tarayıcıda `http://localhost:8000` adresini aç.

## Katkıda bulunma

Hata bildirimi, yeni simülatör fikri ve düzeltmelere açığız. Lütfen önce [CONTRIBUTING.md](CONTRIBUTING.md) dosyasını oku. Kısaca: **bağımlılık yok, her simülatör tek dosya, arayüz ve belgeler Türkçe.**

## Yol haritası

- [x] Sumo robot simülatörü
- [x] Çizgi izleyen robot (PID) simülatörü (ayrı depo)
- [x] Labirent çözen robot (sağ el, sol el ve flood-fill karşılaştırması)
- [x] Denge robotu (ters sarkaç, PID)
- [x] Engelden kaçan robot (ultrasonik sensör)
- [x] Robot kol kinematiği (ileri ve ters kinematik)
- [ ] İngilizce arayüz seçeneği
- [ ] Öğretmenler için ders etkinliği kâğıtları

## Lisans

[0BSD](LICENSE): dilediğin gibi kullanabilir, değiştirebilir ve dağıtabilirsin. © 2026 Enderhan Kocazeybek
