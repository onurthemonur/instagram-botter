# Kelimelik Benzeri Çok Dilli Mobil Kelime Oyunu — Tasarım & Uygulama Planı

> iOS + Android tek kod tabanı. Online (karşılıklı 2 oyuncu) + Offline (oyuncu vs bot).
> Hedef: 15×15 tahtada, kesişen kelimelerle puanlama; çok dilli; sıfır gecikmeli, yasal olarak temiz mimari.

Bu doküman; teknoloji seçimi, oyun kuralları, harf/puan tabloları, sözlük doğrulama katmanı,
çevrimiçi altyapı, bot yapay zekâsı ve PC'de adım adım kurulum planını içerir. Kod iskeletleri
doğrudan kopyalanabilir.

---

## 1. Özet Kararlar (TL;DR)

| Konu | Karar | Gerekçe |
|---|---|---|
| **Framework** | **Flutter (Dart)** | Tek kod tabanı iOS+Android; 2D ızgara/board UI için ideal; native performans. Unity bu iş için aşırı ağır. |
| **State management** | **Riverpod** | Test edilebilir, boilerplate az, oyun durumu için temiz. |
| **Yerel veritabanı** | **SQLite** (`drift` paketi) | Tanım/etimoloji ve eşleşme verisi için 20ms altı sorgu. |
| **Kelime doğrulama** | **DAWG** (kelime listesinden derlenmiş) — tüm diller | Oyun için en doğru yöntem: O(L) arama, küçük bellek, adil turnuva sözlüğü. |
| **Türkçe morfoloji (opsiyonel)** | Hunspell (FFI) — sadece "üretken doğrulama" istenirse | Rapor öneriyor; ama oyunda overgeneration riski var (aşağıda açıklandı). |
| **Tanım/anlam** | v1: **FreeDictionaryAPI** (online) → v2: Kaikki SQLite paketi (offline) | Küçük APK; sonra indirilebilir offline paket. |
| **Online backend** | **Firebase** (Auth + Firestore + Cloud Functions) | Sıra tabanlı (turn-based) async oyun için mükemmel; matchmaking + otoriter doğrulama Functions'ta. |
| **Lisans** | Wiktionary/listeler **CC BY-SA 4.0**, Hunspell **LGPL** | Ticari kullanıma uygun; atıf + ShareAlike kurallarına dikkat. |

> **Önemli mimari notu — neden DAWG, neden Hunspell değil (varsayılan olarak):**
> Rapor, sondan eklemeli diller için Hunspell'i öne çıkarıyor. Bu bir **imla denetleyici** için doğrudur.
> Ancak bir **kelime oyununda** Hunspell *aşırı-üretim (overgeneration)* yapar: dilbilgisel olarak
> geçerli ama oyuncuların "kelime" saymayacağı binlerce çekimli/uydurma formu kabul eder ve bu
> oyunu dengesizleştirir. Rekabetçi kelime oyunları (Scrabble, Kelimelik) bu yüzden **sabit, filtrelenmiş
> turnuva sözlükleri** kullanır. Bu nedenle **birincil doğrulayıcı = kelime listesinden derlenmiş DAWG**.
> Hunspell'i yalnızca, kaliteli kelime listesi olmayan diller için veya "her geçerli çekim kabul edilsin"
> modunu açıkça istersen ikincil/fallback olarak ekle.

---

## 2. Oyun Konsepti ve Kurallar

### 2.1 Tahta
- **15×15 ızgara** (225 kare), merkez kare başlangıç noktası.
- **Premium kareler** (simetrik yerleşim):
  - **H²** = Harf ×2 (Double Letter)
  - **H³** = Harf ×3 (Triple Letter)
  - **K²** = Kelime ×2 (Double Word)
  - **K³** = Kelime ×3 (Triple Word)
  - **Merkez (★)** = Kelime ×2 (ilk hamle buradan geçmek zorunda).
- Premium çarpan, üzerine taş ilk kez konulduğunda uygulanır; sonraki turlarda etkisizdir.

### 2.2 Harf Havuzu (kullanıcı şartnamesi)
- Havuz, **oynanan dilin alfabesinin ~3 katı** taş içerir (Türkçe 29 harf → ~89 taş, bkz. `data/tr_letters.json`).
  - Salt 3 kopya/harf yerine **frekansa göre ağırlıklı** dağıtım önerilir (sesli harfler bol, nadir
    sessizler az) — toplam yine ~3×alfabe. Oynanabilirlik için kritik.
- Her oyuncunın **rafında (rack) 7 harf** bulunur.
- Her hamleden sonra raf, havuzda kalanlardan rastgele çekilerek **tekrar 7'ye** tamamlanır.
- Harfler çekildikçe **havuz tükenir** (geri eklenmez). Havuz bitince oyun sonu koşullarına girilir.
- **Bazı sessiz harflerin puanı yüksektir** (Türkçe: J=10, Ğ=8, F/V=7, G/H/P=5 …). Tam tablo aşağıda.
- 2 adet **joker (blank)** taş opsiyonel (herhangi bir harf yerine geçer, 0 puan).

### 2.3 Puanlama
1. Konulan kelimedeki her harfin puanı toplanır; **harf çarpanları** (H²/H³) tek tek uygulanır.
2. Ardından **kelime çarpanları** (K²/K³) tüm kelimeye uygulanır.
3. Aynı hamlede oluşan **tüm yeni kelimeler** (ana + dikey/yatay kesişenler) ayrı ayrı puanlanır, toplanır.
4. Tek hamlede **7 harfin tamamı** kullanılırsa **+50 "bingo" bonusu**.

### 2.4 Tur Akışı
1. Oyuncu raftan harfleri tahtaya yerleştirir (tek satır/sütun, bitişik, mevcut taşlara değecek şekilde; ilk hamle merkezden geçer).
2. İstemci ön-doğrulama yapar (DAWG ile tüm oluşan kelimeler geçerli mi?).
3. Online modda **sunucu (Cloud Function) yeniden doğrular** (otoriter — hile önleme).
4. Puan hesaplanır, raf tekrar 7'ye tamamlanır, sıra rakibe geçer.
5. Alternatifler: **Pas geç**, **Harf değiştir** (rafı havuzla takas; sıra harcar).

### 2.5 Oyun Sonu
- Havuz boş + bir oyuncu rafını boşaltırsa, **veya** üst üste 2 (online'da 2 tur boyunca) pas geçilirse oyun biter.
- Bitişte: rafta kalan taşların puanı her oyuncunun skorundan **düşülür**; rafını bitiren oyuncuya rakiplerin
  kalan taşları **eklenir** (Scrabble standardı). En yüksek skor kazanır.

---

## 3. Harf & Puan Tabloları

Tam veri `data/tr_letters.json` ve `data/en_letters.json` dosyalarında (kopyala-yapıştır hazır).
Yeni dil eklemek = aynı şemada yeni bir JSON dosyası.

### 3.1 Türkçe (toplam ~89 taş, resmi Türkçe Scrabble puanları)

| Puan | Harfler |
|---|---|
| 1 | A, E, İ, K, L, N, R, T |
| 2 | I, O, U, M, S |
| 3 | Ü, D, Y, B |
| 4 | Ç, Ş, C, Z |
| 5 | H, G, P |
| 7 | Ö, F, V |
| 8 | Ğ |
| 10 | J |

Sesli harfler (A, E, İ, I, O, U, Ü, Ö) havuzda **bol**; nadir sessizler (J, Ğ, F, V) birer tane. Detay JSON'da.

### 3.2 İngilizce (toplam ~80 taş, Scrabble standardı)
Detay `data/en_letters.json`. (Q, Z = 10; J, X = 8; K = 5 …)

> Yeni dil eklerken kural: **count** alanları toplamı ≈ 3 × alfabe boyutu; sesliler bol, nadir sessizler yüksek puan + az adet.

---

## 4. Mimari Katmanlar

```
┌─────────────────────────────────────────────────────────────┐
│  UI (Flutter Widgets) — Board, Rack, Skorlar, Menü, Sözlük   │
├─────────────────────────────────────────────────────────────┤
│  State (Riverpod) — GameController, MatchController           │
├─────────────────────────────────────────────────────────────┤
│  Domain — Tile, LetterBag, Board, Move, Scoring, RuleEngine  │
├──────────────┬──────────────────────┬───────────────────────┤
│ Validation   │  Definition          │  Multiplayer          │
│ (DAWG/Hunspell) │ (API + SQLite)    │  (Firebase)           │
├──────────────┴──────────────────────┴───────────────────────┤
│  Bot AI (DAWG move-generation) — offline rakip               │
└─────────────────────────────────────────────────────────────┘
```

### Önerilen proje yapısı (Flutter)
```
kelimelik/
├── pubspec.yaml
├── assets/
│   ├── lexicons/            # tr.dawg, en.dawg (derlenmiş binary sözlükler)
│   ├── letters/             # tr_letters.json, en_letters.json
│   └── board/               # premium_layout.json
├── lib/
│   ├── main.dart
│   ├── app.dart
│   ├── core/                # sabitler, hata tipleri, l10n
│   ├── domain/
│   │   ├── tile.dart
│   │   ├── letter_bag.dart
│   │   ├── board.dart
│   │   ├── move.dart
│   │   ├── scoring.dart
│   │   └── rule_engine.dart
│   ├── data/
│   │   ├── lexicon/dawg.dart           # DAWG yükleyici + arama
│   │   ├── lexicon/lexicon_repo.dart
│   │   ├── definitions/dictionary_api.dart
│   │   └── definitions/offline_db.dart # SQLite (drift)
│   ├── features/
│   │   ├── game/            # GameController, board widget'ları
│   │   ├── bot/             # MoveGenerator (GADDAG/anchor algoritması)
│   │   ├── match/           # online maç, matchmaking
│   │   └── menu/
│   └── l10n/                # arb dosyaları
└── tools/
    └── build_dawg.dart      # kelime listesi (.txt) → .dawg derleyici (offline script)
```

---

## 5. Domain Modeli (Dart iskeletleri)

```dart
// lib/domain/tile.dart
class Tile {
  final String letter;   // 'A'..'Z' veya Türkçe 'Ç','Ğ',...  (boş ise blank)
  final int points;
  final bool isBlank;
  const Tile(this.letter, this.points, {this.isBlank = false});
}

// lib/domain/letter_bag.dart
import 'dart:math';

class LetterBag {
  final List<Tile> _tiles = [];
  final Random _rng;

  LetterBag.fromConfig(Map<String, dynamic> cfg, {int? seed})
      : _rng = Random(seed) {
    for (final t in cfg['tiles']) {
      for (int i = 0; i < t['count']; i++) {
        _tiles.add(Tile(t['letter'], t['points']));
      }
    }
    for (int i = 0; i < (cfg['blankTiles'] ?? 0); i++) {
      _tiles.add(const Tile('', 0, isBlank: true));
    }
    _tiles.shuffle(_rng);
  }

  int get remaining => _tiles.length;
  bool get isEmpty => _tiles.isEmpty;

  /// Raftaki eksiği 7'ye tamamlayacak kadar (ya da kalanlar kadar) taş çeker.
  List<Tile> draw(int count) {
    final n = min(count, _tiles.length);
    return List.generate(n, (_) => _tiles.removeLast());
  }

  /// Harf değiştirme: eldekiler havuza geri konur, karıştırılır, yenisi çekilir.
  List<Tile> exchange(List<Tile> returned) {
    final drawn = draw(returned.length);
    _tiles.addAll(returned);
    _tiles.shuffle(_rng);
    return drawn;
  }
}
```

```dart
// lib/domain/board.dart
enum Premium { none, dl, tl, dw, tw, center }

class Square {
  final Premium premium;
  Tile? tile;        // yerleşmiş taş
  bool justPlaced;   // bu turda mı kondu (çarpan uygulansın mı)
  Square(this.premium) : tile = null, justPlaced = false;
}

class Board {
  static const size = 15;
  final List<List<Square>> grid;
  Board(this.grid);

  factory Board.standard(Map<String, dynamic> layout) {
    // premium_layout.json'dan 15x15 premium haritasini yukler
    ...
  }

  bool get isEmpty => grid.every((r) => r.every((s) => s.tile == null));
}
```

```dart
// lib/domain/move.dart
class PlacedTile {
  final int row, col;
  final Tile tile;
  PlacedTile(this.row, this.col, this.tile);
}

class Move {
  final List<PlacedTile> tiles;   // bu turda konulan taşlar (tek satır/sütun, bitişik)
  Move(this.tiles);
}
```

### 5.1 Kural motoru (yerleşim geçerliliği)
`RuleEngine.validatePlacement(board, move)`:
1. Taşlar tek bir satır **veya** tek bir sütunda mı, boşluksuz bitişik mi?
2. İlk hamle merkezden geçiyor mu? Sonraki hamleler mevcut taşa değiyor mu (anchor)?
3. Oluşan **tüm** kelimeleri çıkar (ana eksen + her kesişen dikey/yatay).
4. Her kelime DAWG'da var mı? Biri bile yoksa hamle reddedilir.
5. Geçerliyse `Scoring.score(...)` ile puan hesapla.

### 5.2 Puanlama (iskelet)
```dart
// lib/domain/scoring.dart
int scoreWords(List<List<PlacedTile>> words, Board board, int placedCount) {
  int total = 0;
  for (final word in words) {
    int wordScore = 0, wordMult = 1;
    for (final pt in word) {
      int letterScore = pt.tile.points;
      if (board.isJustPlaced(pt.row, pt.col)) {
        switch (board.premiumAt(pt.row, pt.col)) {
          case Premium.dl: letterScore *= 2; break;
          case Premium.tl: letterScore *= 3; break;
          case Premium.dw: case Premium.center: wordMult *= 2; break;
          case Premium.tw: wordMult *= 3; break;
          default: break;
        }
      }
      wordScore += letterScore;
    }
    total += wordScore * wordMult;
  }
  if (placedCount == 7) total += 50; // bingo bonusu
  return total;
}
```

---

## 6. Katman 1 — Çevrimdışı Kelime Doğrulama (DAWG)

### 6.1 Kelime listeleri (kaynaklar)
- **Türkçe:** `kamilmielnik/scrabble-dictionaries` (tr) veya TDK tabanlı listeler (`TDK_Sözlük_Kelime_Listesi.txt`).
- **İngilizce:** `dwyl/english-words` (`words_alpha.txt`) veya turnuva listeleri (ENABLE/SOWPODS).
- Lisans: çoğu CC BY-SA 4.0 / kamu malı türevi → **atıf** zorunlu (bkz. §10).

### 6.2 DAWG nedir, neden?
- Düz `.txt` taraması O(N) — oyun döngüsünde kabul edilemez.
- **DAWG (Directed Acyclic Word Graph)**: kelime arama O(L) (L = kelime uzunluğu), bellek minimal
  (ortak ön/son ekler paylaşılır). Hem doğrulama hem **bot hamle üretimi** için aynı yapı kullanılır.

### 6.3 İş akışı
1. **Offline derleme (PC'de, bir kez):** `tools/build_dawg.dart` ile `tr.txt` → `assets/lexicons/tr.dawg`
   (sıkıştırılmış binary). Bu adım yayınlamadan önce yapılır, kullanıcı cihazında değil.
2. **Çalışma anında:** uygulama açılışında ilgili dilin `.dawg` dosyası bellek-eşlemeli (mmap benzeri)
   yüklenir; `lexicon.contains(word)` saniyenin binde biri sürer.

```dart
// lib/data/lexicon/dawg.dart  (yükleyici + arama iskeleti)
class Dawg {
  final Uint8List _nodes; // serileştirilmiş düğümler
  Dawg(this._nodes);

  static Future<Dawg> load(String assetPath) async {
    final bytes = await rootBundle.load(assetPath);
    return Dawg(bytes.buffer.asUint8List());
  }

  bool contains(String word) {
    // kökten başlayarak harf harf düğüm geçişi; sonda "terminal" bit kontrolü
    ...
    return isTerminal;
  }
}
```

> **Türkçe morfoloji opsiyonu:** "üretken" doğrulama (her dilbilgisel çekim kabul) istersen,
> `tdd-ai/hunspell-tr` `.aff`/`.dic` dosyalarını `dart:ffi` ile `libhunspell`'e bağla; yalnızca
> `spell()` (Boolean) çağrısı kullan (öneri üretme — yavaş). Ama varsayılan = DAWG (adil oyun).

---

## 7. Katman 2 — Tanım / Anlam Görüntüleme

Kelime onaylanıp puan verildikten **sonra** (gecikme oyunu bozmaz):

- **v1 — Online (küçük APK):** `GET https://api.dictionaryapi.dev/api/v2/entries/{lang}/{word}`
  veya FreeDictionaryAPI (`/entries/{language}/{word}`). JSON'dan tanım, örnek cümle, fonetik, ses URL'si
  alınıp UI'da gösterilir. Rate limit: IP başına ~1000/saat → istemciden değil, mümkünse Cloud Function
  proxy + önbellek üzerinden çağır.
- **v2 — Offline (uçak modu):** Kaikki.org / `cstr/*-wiktionary-sqlite-full` türevi normalize SQLite
  paketi **indirilebilir dil paketi** olarak (oyun içi indirme). `word + lang + pos` B-Tree indeksiyle
  20ms altı sorgu.

```dart
// lib/data/definitions/dictionary_api.dart
Future<WordEntry?> fetchDefinition(String lang, String word) async {
  final r = await http.get(Uri.parse(
    'https://api.dictionaryapi.dev/api/v2/entries/$lang/$word'));
  if (r.statusCode == 200) return WordEntry.fromJson(jsonDecode(r.body));
  return null; // offline veya bulunamadı
}
```

---

## 8. Katman 3 — Online Çok Oyunculu (Firebase)

Oyun **sıra tabanlı / asenkron** (Words With Friends gibi) — gerçek zamanlı soket gerekmez → Firestore ideal.

### 8.1 Bileşenler
- **Auth:** anonim + Google/Apple Sign-In.
- **Firestore:** maç durumu (tahta, raflar, havuz, skorlar, sıra).
- **Cloud Functions:** matchmaking, **otoriter hamle doğrulama** (sunucuda DAWG ile yeniden kontrol →
  hile önleme), havuzdan taş çekme (gizli bilgi sunucuda tutulur, rakibin rafı istemciye gönderilmez).
- **FCM:** "sıra sende" push bildirimi.

### 8.2 Firestore şeması (öneri)
```
matches/{matchId}
  ├─ language: "tr"
  ├─ players: [uidA, uidB]
  ├─ turn: uidA
  ├─ board: <serialized 15x15>
  ├─ bagSeed / bagRemaining (sunucu tarafı gizli)
  ├─ racks: { uidA: [...], uidB: [...] }   # güvenlik kuralı: sadece sahibi okur
  ├─ scores: { uidA: 0, uidB: 0 }
  ├─ status: "active" | "finished"
  ├─ lastMove: {...}
  └─ updatedAt
matches/{matchId}/moves/{moveId}   # hamle geçmişi (tekrar oynatma/itiraz)
```
> **Güvenlik:** Firestore Security Rules ile her oyuncu yalnız kendi rafını okuyabilmeli; hamleler
> Cloud Function üzerinden yazılmalı (istemci doğrudan `scores`/`bag` yazamaz).

### 8.3 Eşleştirme (matchmaking)
- Basit: bir `queues/{lang}` koleksiyonunda bekleyenler; Function iki kişiyi eşleştirip maç oluşturur.
- Davet: arkadaş kodu / paylaşılabilir link.

---

## 9. Bot (Offline Rakip)

Bot, çevrimdışı modda DAWG üzerinde **hamle üretimi** yapar.

- **Algoritma:** Appel–Jacobson "anchor + cross-check" veya **GADDAG** tabanlı hamle üretici.
  Tahtadaki "çapa (anchor)" karelerinden başlayıp, raftaki harflerle DAWG'da yürünerek tüm geçerli
  hamleler üretilir; her biri `Scoring` ile puanlanır.
- **Zorluk seviyeleri:**
  - Kolay: üretilen geçerli hamlelerden düşük/orta puanlı birini seç.
  - Orta: en iyi N hamleden rastgele.
  - Zor: en yüksek puanlı hamle (+ raf dengesi/leave değerlendirmesi).
- Aynı DAWG hem doğrulama hem üretim için kullanıldığından ek veri yok.

> GADDAG belleği DAWG'dan ~5× büyüktür ama her yönde üretim sağlar. Mobilde basit anchor+cross-check
> yöntemi yeterli ve hafiftir; önce onu uygula.

---

## 10. Lisans & Yasal Uyum (ticari yayın için)

| Kaynak | Lisans | Yükümlülük |
|---|---|---|
| Wiktionary / Kaikki / FreeDictionaryAPI / SQLite türevleri | **CC BY-SA 4.0** | **Atıf** (Hakkında ekranı + mağaza sayfasında kaynak & lisans linki) + **ShareAlike** (türetilmiş veri seti aynı lisansla yayınlanmalı) |
| Hunspell motoru | **LGPL/GPL/MPL** | **Dinamik bağla** (shared lib) → kapalı kaynak oyun güvenli. Statik bağlama GPL viral riski taşır. |
| Kelime listeleri (dwyl, kamilmielnik) | Genelde CC BY-SA / kamu malı | Atıf; kaynağı belirt. |
| Merriam-Webster / Wordnik (ücretsiz katman) | **Ticari kullanım YASAK**, caching yasak | **Kullanma.** Sadece FreeDictionaryAPI/açık veri tercih et. |

**Yapılacaklar:** "Hakkında" ekranına `© Wiktionary contributors, CC BY-SA 4.0` ve lisans URL'si;
Hunspell kullanırsan dinamik linkle ve LGPL bildirimi ekle.

---

## 11. Çok Dillilik (Localization)

- **Arayüz dili:** Flutter `intl` + `.arb` dosyaları (tr, en, …).
- **Oyun dili (sözlük):** her dil için `{lang}_letters.json` + `{lang}.dawg` + (opsiyonel) `{lang}.sqlite`.
- Yeni dil eklemek = 3 dosya bırakmak + kayıt tablosuna eklemek; kod değişmez.
- Arayüz dili ile oyun dili **bağımsız** (TR arayüz, İngilizce oyun oynayabilir).

---

## 12. Aşamalı Yol Haritası (PC'de uygulama sırası)

**Milestone 0 — Kurulum**
- Flutter SDK kur, `flutter create kelimelik`, klasör yapısını oluştur.
- `pubspec.yaml`: `flutter_riverpod`, `drift` + `sqlite3_flutter_libs`, `http`, `intl`, `path_provider`.

**Milestone 1 — Offline çekirdek (en kritik, önce bu)**
1. `data/*_letters.json` ekle (bu repodan kopyala).
2. Domain: `Tile`, `LetterBag`, `Board`, `Move`, `RuleEngine`, `Scoring`.
3. `tools/build_dawg.dart` ile bir kelime listesinden `tr.dawg` üret; `Dawg.load/contains` yaz.
4. Board UI + Rack UI (drag & drop taş yerleştirme).
5. Tek cihazda **2 oyuncu (hot-seat)** ile tam tur döngüsü çalışsın. ← İlk oynanabilir sürüm.

**Milestone 2 — Bot**
6. Anchor + cross-check hamle üretici; 3 zorluk seviyesi. "Oyuncu vs Bot" modu.

**Milestone 3 — Tanımlar**
7. FreeDictionaryAPI entegrasyonu; kelime onaylanınca tanım kartı.

**Milestone 4 — Online**
8. Firebase Auth + Firestore + Cloud Functions (otoriter doğrulama + matchmaking) + FCM bildirimleri.

**Milestone 5 — Cila**
9. Çok dil paketleri, ses/animasyon, mağaza hazırlığı, lisans/atıf ekranı.

---

## 13. İlk Bağımlılıklar (pubspec.yaml)
```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.5.0
  drift: ^2.18.0
  sqlite3_flutter_libs: ^0.5.0
  path_provider: ^2.1.0
  http: ^1.2.0
  intl: ^0.19.0
dev_dependencies:
  drift_dev: ^2.18.0
  build_runner: ^2.4.0
```

---

## 14. Sonraki Adım

Bu plan PC'de uygulanmak üzere hazır. İstersen bir sonraki turda şunlardan birini **çalışan kod**
olarak üretebilirim:
- `tools/build_dawg.dart` (kelime listesi → DAWG derleyici) + `Dawg` yükleyici,
- Tam `RuleEngine` + `Scoring` (kesişen kelime çıkarımı dahil) + birim testleri,
- `premium_layout.json` (15×15 standart premium harita),
- Bot hamle üreticinin tam implementasyonu,
- Firestore güvenlik kuralları + örnek Cloud Function (otoriter hamle doğrulama).

Hangisini önce istiyorsan söyle; doğrudan kopyalanabilir dosyalar olarak vereyim.
