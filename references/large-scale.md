# Büyük ölçekli fan-out (21-100 alt ajan)

Bu dosya, 50-100 işçiyi ana oturumu boğmadan çalıştırmak için map-reduce tarifidir.

## Dizin yapısı

```
.opencode/parallel-runs/<isim>-<YYYYMMDD-HHMM>/
├── manifest.json          # iş paketlerinin tek kaynağı
├── results/
│   ├── P001.md
│   └── ...
├── batches/
│   ├── batch-01.md
│   └── ...
└── summary.md             # kullanıcıya sunulan nihai özet
```

## manifest.json şeması

```json
{
  "run": "repo-tarama-20261125-1430",
  "packages": [
    {
      "id": "P001",
      "goal": "src/auth içindeki token akışını incele",
      "scope": ["src/auth/**"],
      "worker": "parallel-researcher",
      "model": "evren/deepseek-v4.1-flash",
      "expected_output": "5 bulgu + dosya:satır referansı",
      "result_file": "results/P001.md"
    },
    {
      "id": "P002",
      "goal": "src/api/client.ts içinde retry ekle",
      "scope": ["src/api/client.ts"],
      "worker": "parallel-implementer",
      "model": "evren/glm-5.3",
      "expected_output": "değiştirilen satırların listesi",
      "result_file": "results/P002.md"
    }
  ]
}
```

Kurallar:
- `id` benzersiz ve sabit (`P001` … `P100`); yeniden denemeler aynı ID'yi kullanır.
- `scope` mutlaka verilir. İki paketin `scope`'u çakışıyorsa implementasyon paketi sayılmaz, researcher/reviewer yapılır.
- `model` havuzdan gelir; listeyi sırayla döndürerek 100 pakete dağıt.
- `worker` sadece şu rollerden biri olabilir: `parallel-researcher`, `parallel-implementer`, `parallel-reviewer`, `parallel-verifier`, `parallel-general`.

## Lead çağrısı (ana ajan tarafından)

10 lead, her biri 10 paket:

```json
{
  "agent": "parallel-lead",
  "description": "Parti 1: P001-P010",
  "prompt": "manifest_path=.opencode/parallel-runs/<run>/manifest.json; batch_index=1; paketler=P001-P010; run_dir=.opencode/parallel-runs/<run>. Talimat: manifest'ten sadece bu aralığı oku. İşçileri en fazla 8'lik dalgalarla subagent ile çağır; her işçiye kendi worker/model/goal/scope bilgisini ve result_file yolunu ver. Her işçi sonucu kendi results/<id>.md dosyasına yazsın ve sana en fazla 5 satır rapor döndürsün. Hata alan paketi farklı modelle bir kez yeniden dene. Tüm paketler bitince batches/batch-01.md dosyasına yapılandırılmış özet yaz ve bana en fazla 15 satır döndür.",
  "model": "evren/mimo-v2.6-pro",
  "background": true
}
```

Lead modellerini çeşitlendir: `evren/mimo-v2.6-pro`, `evren/deepseek-v4.1-flash`, `evren/glm-5.3`. İşçiler `evren/qwen3.8-flash-next`, `evren/glm-5.3`, `evren/deepseek-v4.1-flash` arasından döndürülür; görsel varsa `evren/gemma-4-31b`.

## Lead'in iç döngüsü

1. Manifest dosyasını oku, kendi ID aralığını filtrele.
2. 8 işçiyi tek mesajda `subagent` ile çağır (her biri farklı model, `background: true`).
3. Gelen 5 satırlık raporları topla; ayrıntı için `results/*.md` dosyalarını oku.
4. Sonraki 8 işçi dalgasını başlat.
5. Çelişen bulguları `batches/<n>.md` içinde "çatışma" olarak işaretle; sessizce birini seçme.
6. Ana ajana kısa özet döndür.

## Ana ajanın birleştirmesi

- Tüm lead özetleri gelince `summary.md` yaz: paket sayısı, başarılı/başarısız, ana bulgular, çatışmalar, sonraki adım önerisi.
- Çatışmalar için 2-3 `parallel-reviewer` çalıştır (farklı modellerle).
- Kullanıcıya verilen cevap `summary.md` üzerinden olur; ham işçi raporları eklenmez.

## Limit ve maliyet notları

- Eşzamanlı işçi sayısı: 8-10. Lead sayısı: paket/10. 100 paket → 10 lead, toplam 110 oturum (kademeli).
- Bir model rate-limit verirse aynı paketi havuzdaki bir sonraki modele geçir; aynı modele tekrar tekrar yükleme.
- Havuz sadece EVREN modelleridir; ücretsiz OpenCode/Google modelleri kullanılmaz. EVREN modellerinin maliyet bilgisi listelenmiyor; 100'lü çalıştırmalarda kullanıcıyı maliyet açısından bilgilendir.
- Oturum geçmişi büyürse yeni lead'ler aç; tek lead 10'dan fazla işçi yönetmesin.
