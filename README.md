# BG Dernek Kiosk: güncelleme paketleri

Bulgaristan Türkleri Kültür Derneği'nin üyelik aidatı kioskunun **güncelleme kanalıdır**. Bu repoda program kodu bulunmaz. Yalnızca kurulu kioskların indirdiği **şifreli ve imzalı güncelleme (fark) paketleri** yayınlanır.

| Dosya | İçerik |
|---|---|
| `surumler.json` | Son sürüm, hangi sürümden hangisine paket olduğu, her paketin özeti (sha256) ve imzası |
| `paketler/bgdernek-<önceki>-<sürüm>.json` | Fark paketi: yalnızca değişen ve silinen dosyalar |
| `paketler/bgdernek-<sürüm>-tam.json` | Son sürümün tam paketi (onarım için) |

## Nasıl çalışır

- **Gizlilik:** paket içeriği AES-256 ile şifrelidir. Anahtar yalnızca kurulu kiosklarda bulunur, bu repoda yoktur.
- **Doğrulama:** her paket imzalıdır (Ed25519). Kiosk imzası tutmayan paketi uygulamaz.
- **Güncelleme adımları:**
  1. Kiosk 5 dakikada bir yeni sürüm olup olmadığına bakar. İnternet yoksa bir sonraki kontrolü bekler.
  2. Ödeme sürerken güncelleme yapılmaz.
  3. Atlanan sürümlerin paketleri sırayla uygulanır.
  4. Önce cihazda testler çalışır. Bir test bile geçmezse önceki sürüme dönülür.
  5. Kiosk ana ekranda en az 60 saniye boş kalınca kendiliğinden yeni sürümle yeniden açılır.
- **Gizli kalanlar:** kişisel veri, ödeme kaydı, POS terminal bilgisi ve yönetici şifresi yalnızca cihazda durur. Paketler bunları içermez.

Paketler proje sahibi tarafından hazırlanır. Bu repoya elle dosya eklenmez; sorun bildirimi ve değişiklik isteği kabul edilmez.
