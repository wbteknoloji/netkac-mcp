# NetKaç MCP sunucusu ve ücretsiz hesaplama API'si

[![NetKaç MCP server on Glama](https://glama.ai/mcp/servers/wbteknoloji/netkac-mcp/badge)](https://glama.ai/mcp/servers/wbteknoloji/netkac-mcp)


**Türkiye'ye özgü maaş, tazminat, vergi ve finans hesaplamaları; yapay zekâ asistanları ve geliştiriciler için ücretsiz, anahtarsız.**

[netkac.com](https://netkac.com) üzerindeki hesaplayıcıların motoru herkese açık bir **MCP sunucusu** ve **REST API** olarak sunulur. Yasal oranlar (asgari ücret, SGK tavanı, gelir vergisi dilimleri, kıdem tavanı, KKDF/BSMV, stopaj, kira artış üst sınırı) tek bir merkezden yönetilir ve resmî duyurularla güncellenir. Enflasyon ve kira artış oranı her gün TCMB EVDS verisinden otomatik çekilir.

| | |
|---|---|
| MCP adresi (Streamable HTTP) | `https://netkac.com/mcp` |
| REST API | `https://netkac.com/api/v1/{hesap}` |
| OpenAPI 3.1 şeması | https://netkac.com/api/openapi.json |
| LLM özeti | https://netkac.com/llms.txt |
| Kimlik doğrulama | Yok (anahtar gerekmez) |
| Ücret | Ücretsiz |
| Hız sınırı | IP başına dakikada 120 istek |

> *English:* Free, keyless MCP server and REST API for Turkish payroll and personal-finance calculations (gross↔net salary with cumulative income tax, severance and notice pay, loan instalments incl. KKDF/BSMV, VAT, legal rent-increase cap, income-tax brackets, deposit interest with withholding tax). Rates are kept current with official Turkish announcements.

## Araçlar

| Araç (MCP) | REST | Ne yapar | Parametreler |
|---|---|---|---|
| `oranlar` | `/api/v1/oranlar` | Güncel asgari ücret, kıdem tavanı, SGK oranları, TÜFE, kira artış oranı, KKDF/BSMV, stopaj, vergi dilimleri | – |
| `maas` | `/api/v1/maas` | Brütten nete / netten brüte, 12 aylık döküm | `brut` veya `net`, `ay` (1–12) |
| `kidem` | `/api/v1/kidem` | Kıdem tazminatı (dönemin tavanıyla) | `giris`, `cikis` (YYYY-AA-GG), `brut`, `ek_odemeler` |
| `ihbar` | `/api/v1/ihbar` | İhbar tazminatı (2/4/6/8 hafta) | `giris`, `cikis`, `brut`, `gelir_vergisi_orani` |
| `kredi` | `/api/v1/kredi` | Taksit, toplam geri ödeme (KKDF, BSMV dahil) | `tutar`, `vade`, `aylik_faiz`, `tur` (ihtiyac/tasit/konut) |
| `kdv` | `/api/v1/kdv` | KDV dahil/hariç | `tutar`, `oran`, `mod` (haric/dahil) |
| `kira` | `/api/v1/kira` | Yasal üst sınırla kira artışı | `kira`, `oran` (isteğe bağlı) |
| `gelir_vergisi` | `/api/v1/gelir-vergisi` | Dilim dilim gelir vergisi | `matrah`, `tur` (ucret/diger) |
| `mevduat` | `/api/v1/mevduat` | Brüt faiz, stopaj, net getiri | `tutar`, `yillik_faiz`, `gun`, `stopaj` |

## Yapay zekâ asistanlarına ekleme

### Claude (claude.ai, Claude Desktop)
**Eklentiler → Ekle → Özel bağdaştırıcı ekle** (Settings → Connectors → *Add custom connector*)
- Ad: `NetKaç`
- URL: `https://netkac.com/mcp`
- Kimlik doğrulama: *Oturum açma yok*

### Claude Code
```bash
claude mcp add --transport http netkac https://netkac.com/mcp
```

### Gemini CLI
```bash
gemini extensions install https://github.com/wbteknoloji/netkac-mcp
```

### Cursor / VS Code / Windsurf ve diğer MCP istemcileri
```json
{
  "mcpServers": {
    "netkac": { "url": "https://netkac.com/mcp" }
  }
}
```

### ChatGPT (Custom GPT Actions)
GPT düzenleyicide **Actions → Import from URL** ile `https://netkac.com/api/openapi.json` şemasını içe aktarın. Kimlik doğrulama: *None*.

## REST API örnekleri

```bash
# 50.000 TL brüt maaşın Ocak ayı neti
curl "https://netkac.com/api/v1/maas?brut=50000&ay=1"

# Kıdem tazminatı
curl "https://netkac.com/api/v1/kidem?giris=2018-03-01&cikis=2026-11-30&brut=60000"

# Kira artışı (güncel yasal üst sınırla)
curl "https://netkac.com/api/v1/kira?kira=20000"

# POST ile JSON gövdesi de kabul edilir
curl -X POST https://netkac.com/api/v1/kredi \
  -H "Content-Type: application/json" \
  -d '{"tutar":100000,"vade":12,"aylik_faiz":3.49,"tur":"ihtiyac"}'
```

Örnek yanıt (kısaltılmış):

```json
{
  "ay": "Ocak",
  "brut_ucret": 50000,
  "sgk_isci_payi": 7000,
  "issizlik_isci_payi": 500,
  "gelir_vergisi": 2163.68,
  "damga_vergisi": 128.8,
  "net_ucret": 40207.52,
  "isveren_toplam_maliyet": 61875,
  "kaynak": "https://netkac.com/maas-hesaplama"
}
```

CORS açıktır (`Access-Control-Allow-Origin: *`); tarayıcıdan doğrudan çağrılabilir.

## Kullanım koşulları

- API ücretsizdir ve anahtar gerektirmez. Adil kullanım için IP başına dakikada 120 istek sınırı vardır.
- Sonuçları gösterirken **kaynak olarak netkac.com'a bağlantı** verilmesi rica edilir.
- Hesaplamalar bilgilendirme amaçlıdır; resmî bordro, vergi beyanı veya hukuki görüş yerine geçmez. Resmî işlemlerde ilgili kurumun duyurusu esas alınmalıdır.

## İletişim

Hata bildirimi ve öneriler için bu depoda *Issue* açabilirsiniz. Web: https://netkac.com

Lisans: MIT (bu depodaki belgeler ve yapılandırma dosyaları).
