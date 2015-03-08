**Team Mc.IoT - (Yogyakarta)**
BigData Hackathon

# Problems
Tingginya emisi gas CO2 telah menjadi permasalahan yang serius di daerah urban seperti Jakarta. Selain membuat suasana kurang nyaman, polusi CO2 juga berdampak buruk bagi kesehatan. Hal ini akan berbahaya jika terjadi di daerah hunian.
Ironisnya, penyebab dari tingginya emisi gas CO2 berasal dari aktifitas masyarakat urban itu sendiri. Oleh karena itu, menyelesaikan masalah ini merupakan tugas dari tiap individu yang menyumbangkan emisi CO2 ke lingkungan di sekitarnya.
Lalu, bagaimana kita dapat mengatasinya? Nampaknya gerakan "satu orang satu pohon" sulit untuk dilakukan di daerah urban. Padatnya penduduk tidak menyisakan ruang untuk penghijauan.
Dengan memanfaatkan mikroalga, masyarakat urban tidak memerlukan lahan untuk melakukan penghijauan. Aqua-culture atau aqua-farming dapat dilakukan dengan memanfaatkan bioreaktor sederhana yang tidak mahal dan ramah lingkungan.
Dengan demikian, kami mencoba membuat sistem untuk (1) memberikan informasi mengenai tingkat polusi CO2 di daerah tinggal tiap user, (2) mengurangi kadar polusi, dan (3) memberikan informasi mengenai seberapa banyak kadar CO2 yang dikurangi oleh user.

# Aim
Project ini dibuat untuk mengajak masyarakat memonitoring kondisi udara sekitar dan turut serta berkontribusi menyerap emisi CO2 dengan membuat DIY Algae Reactor 

#Ideate
The idea of this project is:
* Involve crowd
* Assess personal environment condition
* Reduce personal CO2 emission
* Use less space
* Give information to people, how is their environment condition and what they can do with it.

# Design
Kami membuat sistem monitoring untuk DIY Algae Reactor / Carbon eater. Sensor yang dibuat dan digunakan yaitu:
* CO2 absorption sensor via DIY Spektrofotometri 
* Nutrient sensor via Moist sensor hack
* Temperature monitoring
* Environmental CO2
* Cahaya lingkungan (dimmer)

Objek atau parameter yang akan diukur adalah gas CO2, sehingga sensor yang digunakan adalah sensor CO2. Sensor akan dihubungkan dengan perangkat mikrokontroler, yaitu Arduino, untuk diambil hasil pengukuran dan mengolahnya untuk siap dikirim ke web menggunakan Ethernet Shield. Data akan ditampilkan dalam bentuk grafik dan tabel, sehingga rekaman hasil pengukuran per periode (per jam atau per menit) dapat dilihat pengaruhnya terhadap lingkungan. 
Selain CO2, parameter lain juga perlu diukur untuk menjaga kkehidupan mikroalga. Parameter yang perlu diukur berupa temperatur, intensitas cahaya, dan densitas mikroalga.
![](https://dchtm6r471mui.cloudfront.net/hackpad.com_cynrPE3wgPF_p.332809_1425793253606_Mc.Iot.png)
![](https://dchtm6r471mui.cloudfront.net/hackpad.com_cynrPE3wgPF_p.332809_1425797694747_11047165_10202782144789524_1496676374_n.jpg)

# Alat & Bahan
* Toples
* Tupperware (Box Donat)
* Cable Ties
* Pompa air
* Aerator
* LED Super Bright
* Ethernet Shield
* Arduino based module
* Temperature sensor
* CO2 sensor
* Power supply
* Photo sensor
* Photo transmitter
* Starter algae
* Pupuk
* Selang

# Our First Hackathon Product
![](https://dchtm6r471mui.cloudfront.net/hackpad.com_cynrPE3wgPF_p.332809_1425795110050_DSCF6126.JPG)

# Online monitoring & SMS report provided by API Telkom
* Online monitoring dapat dilihat di: https://plot.ly/~mc.iot/11
* Dengan menggunakan API Telkom, user akan diberi report mengenai seberapa banyak CO2 yang dia serap setiap minggunya.

# Benefit
* Satu pohon menyerap 20 kg CO2 per tahunnya. Kita dapat memperoleh hal yang sama dengan 350 liter alga. Dengan demikian, Mikroalga dapat mengurangi CO2 dan menghasilkan O2, pada kondisi urban yang padat.
* Biomassa dari mikroalga dapat dimanfaatkan untuk pangan, medis, dan energi
* Desain bioreactor untuk urban dengan memperhatikan estetika, misal sebagai Lampu Tidur
* Pada tahap pengembangan selanjutnya, pengkulturan mikroalga dapat dikembangkan dengan model bisnis sociopreneur. Ditambah dengan adanya IoT, kami dapat memantau kualitas dari mikroalga. Selain itu kami juga dapat mengarahkan pasar (pembeli biomassa mikroalga) kepada pengkultur mikroalga.

# Community Involvement
* Dengan membuka (open) project ini, tiap masyarakat yang ingin berpartisipasi dapat mendesain Algae Reactornya sendiri.
* Masyarakat ikut berperan untuk memonitor lingkungan mereka sendiri
* City Hack: Tiap orang dapat berkontribusi untuk membuat peta pengurangan emisi CO2
* Project ini diharapkan dapat meningkatkan awareness dan membuat movement untuk mengurangi emisi CO2


# Team Profile
* Huda Kurniawan (Team Leader & Hardware)
* Galeh Dp (Data Acquisition & Software)
* Yakub Fahim Luckyarno (Sensor Hacking & Software)
* Matin Nuhamunada (DIYBio & Wet Labs)

# Log
## Hardware Hacking Log
### Hacking Box Donat (13.00 – 15.00)
Box donat berfungsi sebagai wadah electronic component. Tutup box donat dibuat lubang dengan diameter 16 cm untuk menempatkan Bioreaktor.  Lubang kemudian diisi dengan bowl plastik sebagai tempat duduk bioreaktor, berfungsi untuk menjaga keseimbangan dan melindungi komponen elektronik.
![](https://dchtm6r471mui.cloudfront.net/hackpad.com_cynrPE3wgPF_p.332809_1425766525764_DSCF6062.JPG)

### Stand Sensor (15.00 – 17.00)
Stand Sensor dibuat dari karton dengan ukuran seperti pada gambar 1. Desain dibuat supaya bagian Tutup Bioreaktor dapat dibuka/tutup.
![](https://dchtm6r471mui.cloudfront.net/hackpad.com_cynrPE3wgPF_p.332809_1425766612477_DSCF6059.JPG)
![](https://dchtm6r471mui.cloudfront.net/hackpad.com_cynrPE3wgPF_p.332809_1425766611414_DSCF6060.JPG)

### Bioreaktor (v)
Bioreaktor dibuat dari toples bening, sehingga mampu menggunakan cahaya secara optimal. Usahakan menggunakan toples dengan tutup yang memiliki karet, sehingga meminimalisir kontaminasi kultur alga dari lingkungan. 
 
### Tutup Bioreaktor (15.00 – 17.00)
Selain untuk mengurangi kontaminasi, tutup bioreaktor merupakan tempat untuk memasang input sensor dan sumber cahaya. Buat lubang sesuai gambar 2. Pada version ini, tutup toples dilubangi dan ditempeli dengan plastik untuk memperoleh permukaan yang datar.
#### Sumber cahaya
Sumber cahaya (dipasang pada tutup), dengan menggunakan LED putih 10 watt. Sumber cahaya diatur dengan dimmer, sebagai upaya efisiensi energi. Ketika cahaya terang, maka intensitas cahaya dari LED akan berkurang.
#### Input dan exhaust aerator
Input dari aerator dibuat dari selang dan air valve (lihat gambar)
![](https://dchtm6r471mui.cloudfront.net/hackpad.com_cynrPE3wgPF_p.332809_1425766712333_DSCF6105.JPG)

## Sensor Hacking Log
1. Sensor suhu Celup (stream)
Sensor suhu celup (submersible) menggunakan DS18B20. Sensor digunakan untuk mengukur suhu dari kultur dan memberikan informasi bagi user mengenai kondisi kultur.
2. Sensor nutrisi
Sensor nutrisi dibuat dengan melakukan hacking terhadap moist sensor. Moist sensor mengukur konduktivitas berdasarkan kadar air yang ada. Medium mikroalga mengandung pupuk yang kaya akan ion NH3+, dan membuat medium bersifat elektrolit. Selama pertumbuhan, mikroalga akan menyerap NH3+ dari medium, sehingga konduktivitas medium akan menurun. 
3. Sensor CO2
4. Sensor Absorpsi CO2 (Indirect Method)
Sensor yang digunakan untuk mengukur CO2 yang diabsorpsi oleh user berupa densitometer, atau spektrofotometer yang dibuat dengan menggunakan sumber cahaya berupa LED IR dan Fotodioda
 
## Software Development Log
Dapat dilihat disini: https://github.com/mciot/Microalgae-Data-Monitoring/blob/master/raw.js
 
# Updates
* Pengkulturan bibit mikroalgae oleh Matin Nuhamunada
* Uji coba DIY density sensor oleh Huda Kurniawan 
* Uji coba sensor CO2 oleh Yakub Fahim Luckyarno dan Matin Nuhamunada
* Persiapan pengiriman data online melalui mikrokontroler oleh Yakub Fahim Luckyarno 
* Pengumpulan data online dan plot oleh Galeh Dp 
* Semua anggota dari tim Mc.IoT bisa hadir di event BDW Hackaton
* Hacking Begins 7/03/2015 13:00 WIB
* Temperature sensor mengalami arus pendek
 
# Suggestion 
Tuliskan saran dan pertanyaan anda untuk tim kami!