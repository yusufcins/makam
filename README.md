# Makam

Tarayıcıda oynanan bir siyaset ve strateji oyunu. 31 Mart 2024 yerel seçiminin ertesi günü yeni bir parti kuruyorsun: ekibini topluyor, il il teşkilatlanıyor, aday çıkarıyor ve belediyeleri tek tek kazanmaya çalışıyorsun.

Oyunun sonu yok, istediğin kadar sürer. En büyük hedef, 81 ilin belediyesini aynı anda elinde tutmak.

![Bütün illerin kazanıldığı bir oyunun haritası](81-il.jpg)

## Nasıl oynanır?

`Makam.html` dosyasını indirip çift tıkla. Kurulum yok, bütün oyun bu tek dosyanın içinde.

- Kayıtlar tarayıcında tutulur. Başka bir bilgisayara geçerken **Kayıtlar** ekranındaki kodu kopyalayıp orada yapıştır.
- Bilgisayar ekranı için tasarlandı, gerçek bir telefonda denenmedi.
- İnternet yalnızca yazı tiplerini yüklemek için kullanılır. Bağlantı yoksa oyun bilgisayarındaki yazı tipleriyle açılır.

### İlk oyun için

1. Haritanın üstündeki sarı çipi izle, sıradaki en yararlı işi söyler.
2. Önce bir Teşkilat Başkanı bul.
3. En az 41 ilde teşkilat kur, seçime girmenin şartı bu.
4. Seçime bir yıl kala "Yakın yarışlar" listesindeki yerlere aday ve kampanya ver. Az yere yüklenmek, her yere dağılmaktan iyidir.

## Neler var?

- **Gerçek harita ve veri:** 81 il, 973 ilçe, gerçek sınırlar ve 31 Mart 2024 sonuçları.
- **Parti:** 48 amblem, 10 kurucu ilke, 36 odaklı bir odak ağacı, dört kanat, kurultaylar.
- **İnsanlar:** Genel başkanın, adayların ve belediye başkanlarının yüzü, saçı, sakalı, gözlüğü ve kıyafeti parça parça değiştirilebilir.
- **Saha:** Mitingler, il gündemleri, seçim otobüsleri, araştırma masası, televizyon tartışmaları.
- **Belediye:** Dört hizmet, simge projeler, ücretler ve 5×5'lik şehir planı.
- **Siyaset:** Rakiplerle ilişkiler, seçmen açılımı, transferler, ittifaklar, Meclis ve yasalar.
- **Uzun oyun:** 12 meydan okuma, 38 başarım, 4 farklı başlangıç, 5 ek kural.

## Zorluklar

| Zorluk | Nasıl? |
|---|---|
| Kolay | Seçmen sana sıcak bakar, işler ucuzdur. |
| Normal | Dikkatli oynayan büyür. |
| Zor | Her belediye için ter dökersin. |
| Hardcore | Seçmen soğuk, her şey pahalı, rakipler acımasız. Tek kayıt vardır ve partin kapanabilir. |

81 il hedefini bilgisayara da denettik. Kolay, Normal ve Zor'da 12'şer denemenin hepsi başardı. Hardcore'da 48 denemenin hiçbiri başaramadı, en iyisi 78 ilde kaldı.

## Kısayollar

| Tuş | İşi |
|---|---|
| Boşluk | Durdur, başlat |
| 1-5 | Oyun hızı |
| Q | Yan paneli aç, kapat |
| O | Odak ağacı |
| K | Karne |
| R | Makam odası |
| M | Sıradaki harita görünümü |
| H | Bütün ülkeyi göster |
| + ve − | Yakınlaş, uzaklaş |
| Esc | Geri |

Haritada önce ile, sonra ilçeye tıkla. Tekerlekle yakınlaş, sürükleyerek gez.

## Geliştirmek için

Oyun düz HTML, CSS ve JavaScript ile yazıldı. Bağımlılığı yok, `index.html` dosyasını açman yeterli. Aşağıdaki komutlar için Node.js, `.sh` dosyaları için ayrıca Bash gerekir.

```sh
node tek-dosya.js                 # her şeyi Makam.html içinde toplar
node tek-dosya.js sarki.mp3 0.3   # aynısı, şarkıyı %30 sesle gömer
bash testler/hepsi.sh             # bütün testler
```

| Dosya | İçinde ne var? |
|---|---|
| `veri2024.js`, `harita.js` | Seçim sonuçları, nüfus ve sınırlar |
| `veri.js`, `veri-ek.js` | Olaylar, odaklar, kararlar, yasalar, başarımlar |
| `oyun.js`, `siyaset.js`, `derinlik.js` | Oyunun kuralları, ekrandan bağımsız çalışır |
| `cizim.js`, `simge.js`, `ses.js` | Harita, amblem ve portre çizimi, ses |
| `arayuz.js`, `atolye.js`, `menu.js`, `stil.css` | Ekranlar ve görünüm |
| `veri-kaynak/` | Ham veriyi `veri2024.js` dosyasına çeviren betikler |

## Kaynaklar

- **Oylar:** Yüksek Seçim Kurulu Açık Veri Portalı, 31 Mart 2024
- **Nüfus:** TÜİK 2025, turkiyeapi.dev üzerinden
- **İl ve ilçe sınırları:** HDX COD-AB Türkiye
- **Göller:** Natural Earth
- **Yazı tipleri:** Marcellus ve Barlow Semi Condensed, SIL Open Font License
- **Müzik:** Şarkılı sürümde "The Glass Horizon" çalar, hakları eser sahibine aittir. Şarkısız sürümün müziğini oyunun kendi kodu üretir.

## Kurgu uyarısı

1 Nisan 2024'ten sonraki her şey kurgudur. Kişiler, olaylar, yasalar ve partilerin oyundaki davranışları uydurmadır, gerçek partilerin görüşlerini yansıtmaz.
