---
name: Paralel Alt Ajan Orkestrasyonu
description: Bir görev birden fazla bağımsız parçaya ayrılabildiğinde, araştırma/kod incelemesi/test/dokümantasyon işleri eşzamanlı yapılabildiğinde veya 50-100 alt ajana kadar büyük ölçekli fan-out gerektiğinde kullan. EVREN AI modellerini alt ajan olarak otomatik çağırıp sonuçları birleştirir.
---

# Paralel Alt Ajan Orkestrasyonu

Amaç: bağımsız işleri aynı anda farklı modellerle çalıştırıp toplam süreyi kısaltmak. Kullanıcıdan onay bekleme; görev paralelleştirilebilir ise bu skill'i uygula. 50-100 alt ajan dahil desteklenir; büyük ölçekte hiyerarşik map-reduce kullanılır. Model havuzu **yalnızca EVREN AI** modelleridir.

## Ne zaman kullanılır

- 2+ bağımsız alt görev varsa (farklı dosyaları inceleme, farklı modülleri yazma, test + review + doküman).
- Geniş kod tabanlı keşif, çok dosyalı arama, gereksinim analizi.
- Aynı soruna farklı modellerden çözüm/ikinci görüş isteme.
- 20+ iş paketi: büyük repo taraması, toplu dosya dönüşümü, çoklu test senaryosu, 50-100 kaynak/ dosya doğrulama.

Kullanılmaz: tek satırlık değişiklik, birbirine sıkı bağımlı adımlar, aynı dosyayı düzenleyen işler.

## Model havuzu

Her çağrıda `model` alanını açıkça ver. Tam havuz, güçlü/zayıf eşleştirmesi ve rotasyon kuralları: `references/model-pool.md`.

- **EVREN AI:** `evren/deepseek-v4.1-flash`, `evren/qwen3.8-flash-next`, `evren/mimo-v2.6-pro`, `evren/glm-5.3`, `evren/gemma-4-31b`
- **Ücretsiz OpenCode:** `opencode/iceman-free`, `opencode/flint-40b-free`, `opencode/minimax-m3.1-flash-free`, `opencode/nemotron-3.5-super-vl-free`, `opencode/beam-free`, `opencode/mimo-v2.6-flash-free`, `opencode/deepseek-v4.1-flash-free`, `opencode/glm-5.3-flash-free`, `opencode/nemotron-3.5-lightning-free`, `opencode/big-pickle`

EVREN modelleri birincil havuzdur; ücretsiz modeller ek havuzdur. Aynı turda aynı modeli tekrar kullanma. EVREN modelleri hesap başına 1 eşzamanlı istek limitine takılabilir; slot doluysa istek bitince sıradaki başlatılır, model listeden çıkarılmaz. Ücretsiz modellerde slot sınırlaması yoktur; bir ücretsiz model geçici olarak "kullanılamıyor" dönerse listeden çıkarılmaz, havuzdaki başka bir ücretsiz model ile yeniden denenir. `inkling-2-small-free` ve `longcat-2.5-free` deprecated olduğu için çıkarıldı. EVREN modellerinin maliyet bilgisi yok; büyük çalıştırmalarda kullanıcıyı bilgilendir.

## Ajan rolleri

| Agent | Kullanım | Kısıt |
| ----- | -------- | ----- |
| `parallel-lead` | Büyük ölçekte 8-10 işçiyi yönetir, raporları sıkıştırır | Sadece worker ajanlarını çağırabilir; kendi lead çağıramaz |
| `parallel-researcher` | Kod/web araştırması, olgu toplama | Dosya değiştiremez |
| `parallel-implementer` | Belirli dosya grubunda kod yazma | Sadece verilen dosyaları düzenler |
| `parallel-reviewer` | Değişiklikleri inceleme | Dosya değiştiremez |
| `parallel-verifier` | Test/build/lint çalıştırma | Kod düzenlemez |
| `parallel-general` | Diğer çok adımlı işler | İç içe alt ajan çağıramaz |

## Ölçek seçimi

| İş paketi sayısı | Yöntem |
| ---------------- | ------ |
| 2-5 | Doğrudan, tek mesajda paralel `subagent` çağrıları |
| 6-20 | Doğrudan çağrı, 8-10'luk dalgalar halinde; her dalga bitince sonraki |
| 21-100 | `parallel-lead` katmanı + dosya tabanlı manifest + özet birleştirme |

Her durumda eşzamanlı aktif işçi sayısını **10** ile sınırla. 100 iş = 10 lead × 10 işçi veya 1-2 dalga halinde 100 işçi.

## Küçük/orta ölçek (2-20)

1. İşi bağımlılığı olmayan parçalara böl; her parça için hedef, çıktı biçimi, dosya kapsamı yaz.
2. Farklı modeller seçip bütün `subagent` çağrılarını **aynı mesajda** yap (`background: true`, `model` açıkça verilen).
3. Raporlar gelince çelişkileri çöz, dosya değişikliklerini doğrula, gerekirse review turu ekle.

```json
{"agent":"parallel-researcher","description":"Auth modülünü incele","prompt":"src/auth dosyalarını oku; oturum akışını 5 maddede özetle. Dosya düzenleme.","model":"evren/deepseek-v4.1-flash","background":true}
{"agent":"parallel-implementer","description":"API istemcisini yaz","prompt":"src/client.ts dosyasında retry + timeout ekle. Yalnızca bu dosyayı düzenle.","model":"evren/glm-5.3","background":true}
{"agent":"parallel-reviewer","description":"Güvenlik incelemesi","prompt":"Son değişiklikleri güvenlik açısından incele; bulguları önem sırasıyla ver.","model":"evren/mimo-v2.6-pro","background":true}
```

## Büyük ölçek (21-100)

Ayrıntılı tarif ve manifest şeması: `references/large-scale.md`.

1. **Çalışma dizini aç:** `.opencode/parallel-runs/<isim>-<tarih>/` altında `manifest.json`, `results/`, `batches/` klasörleri.
2. **Manifest yaz:** Her iş paketi için benzersiz `id`, tek cümlelik `goal`, `scope` (dosya/dizin), `expected_output`, `worker` (rol), `model` (havuzdan). 100 prompt'u sohbete yapıştırma; dosyada tut.
3. **Böl:** Paketleri 8-10'luk gruplara ayır. Her grup için bir `parallel-lead` çağır (`background: true`, modele güçlü havuzdan). Lead'e sadece `manifest_path`, `batch_index`, paket ID aralığı ve çıktı yollarını ver.
4. **Lead çalışır:** Manifest'ten kendi dilimini okur; işçileri en fazla 8'lik dalgalarla `subagent` ile çağırır. Her işçi sonucu `results/<id>.md` dosyasına yazar ve liderine **en fazla 5 satır** rapor döndürür. Lead çelişkileri ayıklar, `batches/<n>.md` dosyasını yazar, sana **en fazla 15 satır** özet döndürür.
5. **Birleştir:** Lead özetleri gelince `summary.md` yaz; çakışan bulguları işaretle. Gerekirse 2-3 `parallel-reviewer` ile son çıktıya farklı modellerden ikinci görüş al.
6. **Yedekleme:** Hata/rate-limit alan iş paketini aynı ID ile farklı modelden yeniden çağır. Sonuç gelmeyen paketleri `summary.md` içinde açıkça listele; susma.

## Kurallar

- Aynı dosyayı iki işçiye verme. Implementasyon paketlerinde `scope` alanı kesin dosya listesi olmalı.
- İşçiye tam bağlam ver: hedef, kapsam, çıktı biçimi, yapılmaması gerekenler, sonuç dosyasının yolu.
- Alt ajanlar iç içe lead çağıramaz; recursion sadece bir katman (lead → worker).
- Havuz EVREN + ücretsiz OpenCode modelleridir. EVREN modeli hata verirse diğer 4 EVREN modelinden biriyle yeniden dene; EVREN modelleri değiştirilmez. Ücretsiz bir model hata verirse havuzdaki başka bir ücretsiz model ile yeniden dene.
- Uzun raporları sohbete değil dosyaya yaz; ana oturum sadece özet görsün.
- İş bittikten sonra kullanıcıya tek tutarlı cevap ver; 100 alt ajan kimliğini listeleme, kaç paket/kaç bulgu olduğunu belirt.
