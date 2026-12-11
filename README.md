# Uzm. Dt. Hüseyin İnan · Ortodonti — Web sitesi

Tek sayfalık statik bir site. Derleme (build) adımı yok; Vercel dosyaları olduğu gibi yayınlar.

## Dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Sitenin tamamı (tasarım, 3D animasyon, TR/EN metinler) |
| `favicon.svg` | Tarayıcı sekmesindeki simge |
| `vercel.json` | Vercel ayarları: güvenlik başlıkları, temiz URL'ler |
| `robots.txt` | Arama motorlarına siteyi tarayabileceklerini söyler |
| `.vercelignore` | Yayına gitmeyecek dosyalar |

## Vercel'e yükleme

### Yol 1: Komut satırından (en hızlısı)

Bu klasörde bir terminal açın ve şunu çalıştırın:

```powershell
npx vercel
```

İlk seferde Vercel hesabınızla giriş yapmanızı ister. Soruların hepsine varsayılan cevabı (Enter) verebilirsiniz; "Framework" sorusuna **Other** deyin. Bu komut bir önizleme adresi verir. Asıl yayın için:

```powershell
npx vercel --prod
```

### Yol 2: GitHub üzerinden

1. Bu klasörü bir GitHub deposuna yükleyin.
2. vercel.com → **Add New… → Project** → depoyu seçin.
3. **Framework Preset: Other**. Build Command ve Output Directory alanlarını boş bırakın.
4. **Deploy**'a basın. Bundan sonra depoya her gönderimde site kendiliğinden güncellenir.

### Alan adı bağlama

Vercel'de proje → **Settings → Domains** bölümüne alan adınızı yazın (ör. `ortodontisthuseyininan.com`) ve Vercel'in gösterdiği DNS kayıtlarını alan adı firmanızın panelinde girin.

## Yayından önce

- **WhatsApp:** `index.html` içinde `WHATSAPP_NUMBER = ""` satırına numarayı ülke koduyla, boşluksuz yazın (ör. `"905xxxxxxxxx"`). Boş kalırsa form, ziyaretçiye kliniği aramasını söyler.
- **Fotoğraflar:** Doktor ve klinik fotoğrafları şu an DoktorTakvimi'nden, tedavi görselleri Unsplash'ten doğrudan bağlantıyla geliyor. Kalıcı olması ve kullanım izni açısından, doktordan orijinal fotoğrafları alıp siteyle birlikte saklamak daha doğru olur.
- **Önce/Sonra:** Şu anki görseller temsili 3D çizimler. Gerçek hasta fotoğrafı eklenecekse hastanın yazılı onayı gerekir.
