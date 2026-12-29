# Pasif Harmonik Filtre Tasarımı ve Güç Kalitesi Analizi
Bu projede tek fazlı şebekeden beslenen ve kontrollü doğrultucu (rectifier) üzerinden sürülen bir DC motor sisteminin şebeke tarafındaki güç kalitesi analizleri MATLAB/Simulink ortamında gerçekleştirilmiştir. Yarı iletken anahtarlama elemanlarının yarattığı non-lineer yük etkisini kompanze etmek, güç katsayısını düzeltmek ve şebeke akımındaki harmonik bozulmaları endüstriyel standartların (THD < %3) altına indirmek amacıyla, sisteme özel çok kollu bir pasif harmonik filtre tasarlanmıştır.

Sistem; kaynak empedansına (RL) sahip tek fazlı AC şebeke, AC/DC kontrollü dönüştürücü, alan sargısı uyarımı olan bir DC motor ve güç analiz (P, Q, RMS, THD) bloklarından oluşmaktadır. Filtre devreye alınmadan önceki sürekli hal durumunda sistemde şu problemler tespit edilmiştir:

- **Yüksek Harmonik Bozulma:** Şebeke akımının Toplam Harmonik Bozulma (THD) değeri **%13.16** gibi yüksek bir seviyedeydi ve akım dalga şekli sinüzoidal formdan oldukça uzaktı.
- **Aşırı Reaktif Güç Talebi:** Non-lineer yükün şebekeden çektiği reaktif güç (Q) **5546 VAr** seviyesindeydi.
- **Gerilim Çökmesi:** Yüksek reaktif akım talebi şebeke empedansı üzerinde ciddi bir kayba yol açarak kaynak RMS gerilimini **152.6 V** seviyelerine kadar düşürüyordu.

<img width="1535" height="682" alt="Ekran görüntüsü 2026-12-29 113054" src="https://github.com/user-attachments/assets/253eb857-bf8d-488f-bf19-65a372cd31fc" />

Şebeke parametrelerine müdahale edilmeden, alt sistem (subsystem) içerisine şebekeye paralel (shunt) bağlanacak bir filtre modülü dizayn edilmiştir.

- Tasarlanan filtre, bozucu harmonik akımlara düşük empedanslı bir yol (rezonans) sunarak bu akımların şebekeye akmasını engellemek amacıyla 5 paralel RLC kolundan ve sönümleyici bir koldan oluşturulmuştur.
- Filtredeki kondansatör ve bobin değerleri, sistemin **5546 VAr**'lık başlangıç reaktif güç ihtiyacını baz alarak ve sürekli hal koşullarına göre özel olarak hesaplanmış, böylece sistemin güç katsayısının (Power Factor) iyileştirilmesi hedeflenmiştir.

<img width="1180" height="692" alt="Ekran görüntüsü 2026-12-29 113410" src="https://github.com/user-attachments/assets/7b385c41-8af4-482f-b5b3-39bdae9b21f4" />

FİLTRE TASARIMINA İLİŞKİN MATLAB KODLARI:

Qf_dusuk=1;

Qf_yuksek=35;

Q = 5546 ; %VAr

V = 152.6 ; %V

f = 50; %Hz

%Q ve V değerleri filtre takılmadan önce ölçülmüş değerlerdir.

C_toplam = Q/(2*pi*f*V^2);

C = C_toplam/6


%3.harmonik;

Xc3 = 1/(2*pi*f*3*C);

L3 = Xc3 / (2*pi*f*3)

R3 = Xc3/Qf_yuksek

%5.harmonik;

Xc5 = 1/(2*pi*f*5*C);

L5 = Xc5 / (2*pi*f*5)

R5 = Xc5/Qf_yuksek

%7.harmonik;

Xc7 = 1/(2*pi*f*7*C);

L7 = Xc7 / (2*pi*f*7)

R7 = Xc7/Qf_yuksek

%9.harmonik;

Xc9 = 1/(2*pi*f*9*C);

L9 = Xc9 / (2*pi*f*9)

R9 = Xc9/Qf_yuksek

%11.harmonik;

Xc11 = 1/(2*pi*f*11*C);

L11 = Xc11 / (2*pi*f*11)

R11 = Xc11/Qf_yuksek


%13.harmonik ve üzeri;

Xc13 = 1/(2*pi*f*13*C);

L13 = Xc13 / (2*pi*f*13)

R13 = Xc13*Qf_dusuk

Tasarlanan filtrenin devreye alınmasıyla birlikte ana devre topolojisinde hiçbir değişiklik yapılmadan şu başarılı sonuçlar elde edilmiştir:

- **THD Optimizasyonu:** Şebeke akımı THD değeri proje hedefi olan sınırın altına inerek **%2.921** seviyesine düşürülmüştür. Akım mükemmele yakın bir sinüs formuna kavuşmuştur.
- **Reaktif Güç Kompanzasyonu:** Sistemin reaktif güç talebi **35.45 VAr**'a gerileyerek şebekeye binen endüktif yük tamamen sıfırlanmıştır (tam kompanzasyon).
- **Gerilim Regülasyonu:** Reaktif gücün artık şebeke yerine filtreden sağlanmasıyla kaynak gerilimi (RMS) toparlanarak **216.9 V** seviyesine ulaşmış ve motorun ihtiyacı olan aktif gücün (P) daha sağlıklı bir şekilde aktarılması sağlanmıştır.

<img width="1562" height="700" alt="Ekran görüntüsü 2026-12-29 113403" src="https://github.com/user-attachments/assets/c7a79149-7d67-433f-8fcd-468bc69237be" />
