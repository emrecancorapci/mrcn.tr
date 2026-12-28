---
featured: false
title: "wrkrs"
description: "Modern bir HTTP benchmark aracı, tek bir çok çekirdekli CPU'dan yüksek yük üretebilen ve eklenebilir Lua, JavaScript ve yapılandırma dosyası motorlarıyla gelen bir wrk portası."
projectType: published
year: 2026
status: "ongoing"
version: "1.1.0"
mainTags: ["rust", "http", "cli"]
links:
  [
    { title: "GitHub'da Gör", url: "https://github.com/emrecancorapci/wrkrs", primary: true },
    { title: "crates.io'da Gör", url: "https://crates.io/crates/wrkrs" },
  ]
blocks:
  [
    {
      title: "Temel Yetenekler",
      type: "list",
      onTop: true,
      content:
        [
          "wrk için drop-in replacement, bayt uyumlu komut satırı ve rapor (`-o legacy`)",
          "Ölçeklenebilir olay bildirimiyle (epoll, kqueue) çok thread'li yük üretimi",
          "Yerleşik eklenebilir script motorları (LuaJIT, Lua 5.4, JavaScript için QuickJS)",
          "Kod gerektirmeyen request şekillendirme ve durdurma koşulları için TOML veya JSON benchmark dosyaları",
          "Benchmark dosyalarında şablon etiketleri ({{n}}, {{rand}}) ve [capture] kuralları",
          "Modern, legacy, JSON ve HTML rapor biçimleri, JSON rapor sürümlü bir şema taşıyor",
          "Conformance suite ile desteklenen motor sözleşmesi, yeni dillerin mevcut işi bozmadan eklenmesini sağlıyor",
        ],
    },
    {
      title: "Teknoloji Yığını",
      type: "records",
      onTop: false,
      content:
        [
          ["Olay döngüsü", "mio (epoll, kqueue)"],
          ["HTTP parsing", "httparse"],
          ["TLS", "rustls"],
          ["Lua motoru", "mlua (vendored LuaJIT 2.1 / Lua 5.4)"],
          ["JavaScript motoru", "rquickjs (QuickJS)"],
          ["Workspace", "wrkrs + wrkrs-engine + wrkrs-engine-tests"],
        ],
    },
    {
      title: "Etiketler",
      type: "tags",
      onTop: false,
      content:
        [
          "rust",
          "http",
          "benchmarking",
          "load-testing",
          "cli",
          "system-programming",
          "lua",
          "javascript",
          "event-driven",
        ],
    },
  ]
---

wrk fazla şey istemeyen bir benchmark programı. Çok çekirdekli bir işlemciyle saniyede yüz binlerce request üretebiliyor. Kaputun altında, her thread'in `epoll` ya da `kqueue` üzerinden kendi event loop'unu çalıştırdığı küçük bir thread havuzu var. wrkrs da bu tasarımın bir Rust portu olarak başladı. v1 release'i ile orijinal C uygulamasından geriye hiçbir kod kalmadı. Fakat program hâlâ git geçmişinde duruyor.

wrkrs'ı en baştan beri wrk'ün hiçbir değişiklik ihtiyacı duymadan yerini doldurabilecek bir program olarak tasarladım. Komut satırı wrk ile bayt uyumlu. `-o legacy` flag'i ile orijinal rapor birebir yeniden üretilebiliyor. Böylece mevcut dokümanlar, CI işleri ve el alışkanlıkları geçerliliğini koruyabiliyor. Sayılar işin kolay kısmıydı fakat düzen, boşluklar, yuvarlamalar ve istatistiklerin yazdırılma sırasını da tutturmak gerekiyor. Çıktının bir boşluk kadar farklı olması bile sorun çıkarmalı.

    wrkrs -t12 -c400 -d30s http://127.0.0.1:8080/index.html

```
Running 30s test @ http://127.0.0.1:8080/index.html
  12 threads and 400 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   635.91us    0.89ms  12.92ms   93.69%
    Req/Sec    56.20k     8.07k   62.00k    86.54%
  22464657 requests in 30.00s, 17.76GB read
Requests/sec: 748868.53
Transfer/sec:    606.33MB
```

Her thread bir mio event loop çalıştırıyor ve bağlantılardan kendi payına düşeni tutuyor. Wire formatın ayrıştırmasını httparse, TLS'li koşuları da rustls üstleniyor. Latency istatistikleri, orijinalindeki gibi davranması için portaladığım histogram matematiğinden geliyor. Yüzdelik satırları bu sayede güvenilir.

wrkrs, klasik wrk Lua API'sini harfi harfine koruyor. Lua motoru varsayılan ortamı orijinal `wrk.lua`'dan gömüyor. Tuhafları da bilerek korudum. Script argümanları `args[0]`'dan itibaren geliyor, üretilen request'lerdeki header sırası wrk'da olduğu gibi Lua tablo hashing'ini izliyor, script yüklemesi başarısız olursa wrkrs hatayı yazdırıyor ve koşu varsayılan request ile devam ediyor. Buradaki uyumluluk, tuhaflarıyla birlikte aynı şekilde davranmak demek.

```lua
counter = 0

request = function()
   path = "/" .. counter
   wrk.headers["X-Counter"] = counter
   counter = counter + 1
   return wrk.format(nil, path)
end
```

Port Lua ile sınırlı kalmadı. Script katmanını bir sözleşmeye dönüştürdüm. `wrkrs-engine` crate'i `ScriptEngine` trait'ini ve bir motorun tükettiği host servislerini tanımlıyor (thread nesnesi, `done`'a verilen stats görünümleri, kısıtlı `Value` kopyalama tipi, bildirilen capability'ler). LuaJIT (vendored), Lua 5.4 ve QuickJS cargo feature'ı olarak geliyor, `-E` binary'nin ne taşıdığını listeliyor. `wrkrs-engine-tests` içindeki conformance suite her motoru aynı kontrollerden geçiriyor (request baytları, callback kablolaması, değer aktarım kuralları, capability'lerin dürüstçe bildirilmesi). Yeşil bir koşu uyumluluk barajı. İleride başka bir dil eklemek de mevcut kodu bozmayan bir ekleme oluyor.

Bazı benchmark'lar kod istemez. Config motoru bunun yerine TOML ya da JSON dosyası alıyor.

```toml
[request]
method = "POST"
path = "/api"

[request.headers]
Content-Type = "application/x-www-form-urlencoded"

[stop]
requests = 1000
```

Şablon etiketleri (`{{n}}`, `{{rand}}`) request başına path ve body üretiyor, `[capture]` kuralı bir response header'ını (bir session cookie düşünün) sonraki request'lere kopyalıyor, `[stop]` koşulları request ya da bayt bütçesi dolduktan sonra koşuyu bitiriyor. Parser dosyayı veri olarak ele alıyor ve bu konuda titiz. Bilinmeyen alanlar varsayılana dönmek yerine koşuyu başarısızlandırıyor.

Raporlar dört biçimde geliyor. Modern biçim, yüzdelik satırlarının her zaman yer aldığı temiz bir düzen. Legacy, wrk ile bayt uyumlu. JSON, makine okunur tek bir nesne. HTML ise latency dağılımının grafiğinin çizildiği, kendi kendine yeten bir sayfa. JSON rapor, yalnızca ekleme ilkesiyle yönetilen bir `schema` sürümü taşıyor. Alan ekliyorum, var olanları yeniden adlandırmam, tipini değiştirmem ya da kaldırmam. Böylece CI tüketicisi release peşinde koşmadan raporları parse edebiliyor. `-O` raporu dosyaya yazıyor ve stdout'u temiz tutuyor.

Portlamanın en garip yanı, kararları devralmış olmaktı. Kendi kararlarımı vermek yerine her birinin neden öyle çalıştığını anlamaya çalıştım. Bu sırada event loop'ların ve histogram matematiğinin nasıl çalıştığını öğrendim, script maliyetleri hakkında da sağlam görüşler edindim. LuaJIT callback'leri mikrosaniyenin bile altında tamamlanıyor, QuickJS request başına bunun birkaç katını ödüyor. 2.0 hattı wrkrs'i orijinal aracın ötesine taşıyor. Sırada sabit rate modu, yük üretecinin kendi kendini tanılaması, eşik değerli regresyon karşılaştırması ve hat oturduktan sonra HTTP/2 var. Crate crates.io'da duruyor, `cargo install wrkrs` komutu binary'yi getiriyor.
