# DevreDefteri — Gemini sürümü

Fotoğraftan elektronik komponent tahmini için Netlify Function ve Gemini API bağlantısı içerir.

## Çalıştırma ve yayınlama

Bu sürüm Gemini tanıması için Netlify üzerinde çalışmalıdır. `index.html` dosyasını doğrudan `file://` ile açınca yalnızca arayüz görünür; sunucu tarafı tanıma çalışmaz.

1. Bu klasörün içeriğini GitHub'a gönderip Netlify projesini bu depoya bağla veya Netlify CLI ile yayımla. `netlify.toml` yayın klasörünü `public`, Function klasörünü `netlify/functions` olarak ayarlar.
2. Google AI Studio'dan bir Gemini API anahtarı oluştur: https://aistudio.google.com/app/apikey
3. Netlify proje ayarlarında ortam değişkeni olarak `GEMINI_API_KEY` ekle. Anahtarı HTML'e, GitHub'a veya bu ZIP'e koyma.
4. Ortam değişkeni eklendikten sonra yeni bir deploy başlat.
5. Siteyi Netlify bağlantısından aç, fotoğraf seç ve **Gemini ile tanı** düğmesine bas.

Gemini API kullanımına göre Google ücret uygulayabilir; güncel bilgiyi Google'ın fiyatlandırma sayfasından kontrol et: https://ai.google.dev/gemini-api/docs/pricing

## Fotoğraf ve envanter verileri

Fotoğraf ancak **Gemini ile tanı** düğmesine basıldığında küçültülüp Gemini API'ye gönderilir. Bu site fotoğrafı sunucuda kaydetmez. Gemini'nin veri kullanımı Google AI Studio hesabı ve Gemini API şartlarına bağlıdır.

Envanter kayıtları `localStorage` ile aynı cihazın aynı tarayıcı profilinde tutulur. Başka tarayıcıya veya cihaza aktarılmaz.

Tanıma sonucu tahmindir. Envantere eklemeden önce komponent adını, kategorisini, adetini ve raf konumunu kontrol et.

