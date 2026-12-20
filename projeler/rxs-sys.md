[Eser Gültaş](https://github.com/EserGultas) / `rxs-sys`

# RXS Systems

[Görev panosunun canlı demosunu aç](https://rxs-systems-demo.vercel.app/)

Bu ayrı demoda örnek verilerle çalışma alanını değiştirebilir, görev ekleyebilir ve ilerlemeyi takip edebilirsin. Değişiklikler sayfa yenilenince sıfırlanır.

**Kişisel işler ve şirket ekipleri için Türkçe çalışma alanı**

Birden fazla ekiple çalışan biri her şirketin projelerini ayrı tutarken kişisel görevlerine de aynı hesapla ulaşabilir.

## Örnek kullanım

Bir ekip yöneticisi sunucu bakım projesi açar, teslim tarihini belirler ve envanter kontrolünü bir ekip üyesine atar. Üye alt görevleri tamamladıkça proje ilerleme oranı güncellenir. Yönetici, belirli bir sorumluya ait açık işleri filtreleyip görünümü kaydedebilir.

## Çalışma alanları nasıl ayrılıyor?

- **Üyelik** · E-posta hesabına bağlı, tek kullanımlık davet yedi gün geçerlidir. Şirket içinde sahip, yönetici, üye ve görüntüleyici rolleri bulunur.
- **Veri erişimi** · Çerez son seçilen alanı hatırlar. Sunucu her okuma ve yazma işleminde oturum sahibinin üyeliğini yeniden kontrol eder.
- **Veri bütünlüğü** · Veritabanı kısıtları bir görevin başka çalışma alanındaki projeye, üyeye veya üst göreve bağlanmasını engeller.

**Teknolojiler** · Next.js · React · TypeScript · Better Auth · Prisma · PostgreSQL
