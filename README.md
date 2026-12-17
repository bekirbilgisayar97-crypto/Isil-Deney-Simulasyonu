# Isil Deney Simulasyonu

Bu proje, C dili ile hazirlanmis konsol tabanli bir malzeme isil deneyleri simulasyonudur.

## Icerik
Programda sekiz malzeme icin dokuz deney bulunur:
1. Isi miktari
2. Sicaklik degisimi
3. Kutle olcumu
4. Isi sigasi
5. Boyca uzama
6. Hacimce genlesme
7. Isi iletimi
8. Isitici suresi
9. Isil denge (kalorimetre)

## Calistirma
- Code::Blocks ile `main.c` dosyasini acin.
- Build ve Run seceneklerini kullanin.
- Program muhendis adi ve sicil numarasini sorar.
- Menüden deney secilir. `0` secenegi programi kapatir.

## Teknik notlar
- Malzeme bilgileri paralel dizilerde tutulur.
- Deneyler ayri fonksiyonlarda hesaplanir.
- Sonuc dizileri malloc ile ayrilir ve free ile serbest birakilir.
- Dizi elemanlarina pointer aritmetigi ile erisilir.
- En yuksek ve en dusuk sonuc ortak fonksiyonla bulunur.

## Not
Proje raporunda kullanilan kaynaklar ve alinan yardimlar, dersin proje dokumaninda istendigi sekilde acikca belirtilmelidir.
