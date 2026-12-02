# Alt Ajan Model Havuzu — EVREN AI + Ücretsiz Modeller

Kullanılabilir modeller (2026-11-25 itibarıyla doğrulandı). `subagent` aracının `model` parametresine birebir bu kimlikler yazılır.

## EVREN AI (birincil havuz)

| Model ID | Önerilen rol | Kapasite |
| -------- | ------------ | -------- |
| `evren/mimo-v2.6-pro` | En güçlü: mimari karar, zor refactoring, kritik review, lead | 1M |
| `evren/deepseek-v4.1-flash` | Hızlı + geniş bağlam: büyük repo keşfi, uzun dosya analizi, lead | 1M |
| `evren/glm-5.3` | Kodlama odaklı: implementasyon, bug fix, test yazma, lead | 512K |
| `evren/qwen3.8-flash-next` | Çok hızlı: özet, arama sonuçlarını süzme, basit dönüşümler, işçi | 256K |
| `evren/gemma-4-31b` | Vision: görsel içerikli inceleme, işçi | 256K |

- EVREN modelleri hesap başına **1 eşzamanlı istek** limitine takılabilir. Slot doluysa istek bitince sıradaki başlatılır; model listeden çıkarılmaz.

## Ücretsiz OpenCode (deprecated olmayanlar)

| Model ID | Not |
| -------- | --- |
| `opencode/iceman-free` | Araştırma, olgu toplama |
| `opencode/flint-40b-free` | Kod anlama, basit hata bulma |
| `opencode/minimax-m3.1-flash-free` | Dokümantasyon, test senaryosu, tekrarlayan işler |
| `opencode/nemotron-3.5-super-vl-free` | Vision/görsel analiz |
| `opencode/beam-free` | Kısa analiz, karşılaştırma |
| `opencode/mimo-v2.6-flash-free` | Hızlı genel iş, özetleme |
| `opencode/deepseek-v4.1-flash-free` | Hızlı + geniş bağlam |
| `opencode/glm-5.3-flash-free` | Hızlı kod okuma/düzenleme |
| `opencode/nemotron-3.5-lightning-free` | Hızlı analiz |
| `opencode/big-pickle` | Genel güçlü çalışma, planlama |

- `inkling-2-small-free` ve `longcat-2.5-free` çalışma sırasında deprecated bildirildiği için çıkarıldı.
- Ücretsiz modellerde slot sınırlaması yoktur; bir model geçici olarak "kullanılamıyor" dönerse listeden çıkarılmaz, havuzdaki **başka bir ücretsiz model** ile yeniden denenir (EVREN modelleri değiştirilmez).
- EVREN modelleri değiştirilmez; ücretsiz modeller EVREN havuzuna eklenir.