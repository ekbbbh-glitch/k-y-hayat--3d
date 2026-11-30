# Supabase hesap ve bulut kayıt kurulumu

Bu özellik Supabase Auth ile e-posta/şifre hesabı ve `player_saves` tablosunu kullanır.

## 1. Supabase projesi
1. https://supabase.com adresinde ücretsiz bir proje oluştur.
2. Proje açılınca **Project Settings → API** bölümünden **Project URL** ve **anon / publishable public key** değerlerini al.
3. Depodaki `supabase-config.js` dosyasında:
   - `SUPABASE_PROJECT_URL_BURAYA` yerine Project URL'yi,
   - `SUPABASE_ANON_PUBLIC_KEY_BURAYA` yerine anon/public key'i yaz.
4. `service_role` veya secret key'i asla tarayıcıya, GitHub'a ya da bu dosyaya koyma.

## 2. Kayıt tablosu
Supabase Dashboard → **SQL Editor → New query** bölümünde `supabase-schema.sql` dosyasının tamamını çalıştır. Bu tablo her oyuncunun yalnızca kendi kaydını okuyup değiştirebilmesi için Row Level Security politikalarıyla oluşturulur.

## 3. E-posta doğrulaması
Supabase Dashboard → **Authentication → URL Configuration** bölümünde oyunun yayın adresini Site URL ve Redirect URLs listesine ekle. E-posta doğrulaması açıksa yeni hesap oluşturan oyuncu e-postasındaki bağlantıya tıklamalı.

## 4. Yayınlama
Değişiklikleri ana dala aldıktan sonra Render statik site dağıtımının tamamlanmasını bekle. Oyunda **Hesap / Bulut Kaydı** düğmesinden hesap oluştur veya giriş yap. Kayıt otomatik olarak yaklaşık 15 saniyede bir buluta gönderilir; panelde **Şimdi kaydet** düğmesi de vardır.

## Kaydedilenler
Para, yumurta/süt stoğu, hava ve gün saati, seçilen meslek, oyuncu konumu, araçların konum/yakıt bilgileri, hayvanların konum/açlık bilgileri ve hasat edilmiş ürün bilgileri.

> Not: İlk sürüm mevcut oyun verilerini koruyarak hesap ve temel ilerleme kaydını ekler. Arsa/ev satın alma, inşaat sistemi, market envanterini genişletme ve emlakçı sonraki oyun özellikleridir; bu hesap altyapısı bunlar için temel oluşturur.
