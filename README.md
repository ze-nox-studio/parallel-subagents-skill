# parallel-subagents — Paralel Alt Ajan Orkestrasyonu

OpenCode için yazılmış bir skill: bir görevi bağımsız parçalara bölüp **aynı mesajda birden fazla alt ajanı farklı modellerle** çalıştırarak toplam süreyi kısaltır. 2 işçiden 100 işçiye kadar ölçeklenir; büyük ölçekte hiyerarşik map-reduce (lead + worker) kullanır.

> Not: Bu skill EVREN AI modellerini birincil havuz olarak kabul eder. Model havuzunu kendi sağlayıcılarınıza göre düzenlemek için `references/model-pool.md` dosyasını güncelleyin.

## Ne zaman kullanılır

- 2+ bağımsız alt görev varsa (farklı dosyaları inceleme, farklı modülleri yazma, test + review + doküman).
- Geniş kod tabanlı keşif, çok dosyalı arama, gereksinim analizi.
- Aynı soruna farklı modellerden ikinci görüş isteme.
- 20+ iş paketi: büyük repo taraması, toplu dosya dönüşümü, çoklu test senaryosu, 50-100 kaynak doğrulama.

Kullanılmaz: tek satırlık değişiklik, birbirine sıkı bağımlı adımlar, aynı dosyayı düzenleyen işler.

## Ölçek seçimi

| İş paketi | Yöntem |
| --- | --- |
| 2-5 | Tek mesajda doğrudan paralel `subagent` çağrıları |
| 6-20 | Doğrudan çağrı, 8-10'luk dalgalar; dalga bitince sonraki |
| 21-100 | `parallel-lead` katmanı + dosya tabanlı manifest + özet birleştirme |

Eşzamanlı aktif işçi sayısı her durumda **10** ile sınırlanır.

## Kurulum

1. `SKILL.md` ve `references/` klasörünü projenizin `.opencode/skills/parallel-subagents/` dizinine kopyalayın.
2. `instructions/parallel-subagents.instructions.md` dosyasını `.opencode/` altına koyun ve `opencode.json` içine ekleyin.
3. `opencode.json.example` içindeki `agents` bloğunu kendi `opencode.json` dosyanıza taşıyın.
4. `experimental.subagent_depth: 2` ayarını açın (lead → worker zinciri için).

```
projeniz/
├── .opencode/
│   ├── opencode.json
│   ├── parallel-subagents.instructions.md
│   └── skills/
│       └── parallel-subagents/
│           ├── SKILL.md
│           └── references/
│               ├── model-pool.md
│               └── large-scale.md
```

## Ajanlar

| Agent | Kullanım | Kısıt |
| --- | --- | --- |
| `parallel-lead` | Büyük ölçekte 8-10 işçiyi yönetir, raporları sıkıştırır | Sadece worker çağırabilir; kendini çağıramaz |
| `parallel-researcher` | Kod/web araştırması, olgu toplama | Dosya değiştiremez |
| `parallel-implementer` | Belirli dosya grubunda kod yazma | Sadece verilen dosyaları düzenler |
| `parallel-reviewer` | Değişiklik incelemesi | Dosya değiştiremez |
| `parallel-verifier` | Test/build/lint çalıştırma | Kod düzenlemez |
| `parallel-general` | Diğer çok adımlı işler | İç içe alt ajan çağıramaz |

## Hızlı örnek (küçük ölçek)

```json
{"agent":"parallel-researcher","description":"Auth modülünü incele","prompt":"src/auth dosyalarını oku; oturum akışını 5 maddede özetle. Dosya düzenleme.","model":"evren/deepseek-v4.1-flash","background":true}
{"agent":"parallel-implementer","description":"API istemcisini yaz","prompt":"src/client.ts dosyasında retry + timeout ekle. Yalnızca bu dosyayı düzenle.","model":"evren/glm-5.3","background":true}
{"agent":"parallel-reviewer","description":"Güvenlik incelemesi","prompt":"Son değişiklikleri güvenlik açısından incele; bulguları önem sırasıyla ver.","model":"evren/mimo-v2.6-pro","background":true}
```

## Büyük ölçek (21-100)

`.opencode/parallel-runs/<isim>-<tarih>/` altında `manifest.json`, `results/`, `batches/` açın; her paket için `id`, `goal`, `scope`, `expected_output`, `worker`, `model` yazın. Paketleri 8-10'luk gruplara bölüp her grup için bir `parallel-lead` çağırın. Ayrıntılar: `references/large-scale.md`.

## Temel kurallar

- Aynı dosyayı iki işçiye verme; implementasyon paketlerinde `scope` kesin dosya listesi olmalı.
- Uzun raporları sohbete değil dosyaya yaz (`results/<id>.md`); ana oturum sadece özet görsün.
- Hata alan paketi aynı ID ile farklı modelden yeniden dene; sonuç gelmeyenleri açıkça listele.
- İş bitince kullanıcıya tek tutarlı cevap ver: kaç paket, kaç bulgu, ne değişti.

## Lisans

MIT
