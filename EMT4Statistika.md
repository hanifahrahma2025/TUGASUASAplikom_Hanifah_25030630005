# HANIFAH RAHMA SARI (25030630005)
# EMT untuk Statistika

Di dalam buku catatan (notebook) ini, kita akan mendemonstrasikan plot
statistik, uji statistik, dan distribusi utama yang ada di Euler.


Mari kita mulai dengan beberapa statistik deskriptif. Ini bukan
pengantar dasar statistika, sehingga Anda mungkin memerlukan sedikit
latar belakang pengetahuan untuk memahami detailnya.


Misalkan terdapat data hasil pengukuran berikut. Kita ingin menghitung
nilai rata-rata (mean) dan simpangan baku (standard deviation) dari
hasil pengukuran tersebut.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Kita dapat memplot diagram kotak-garis (box-and-whiskers plot) untuk
data tersebut. Pada kasus kita tidak terdapat pencilan (outlier).


\>aspect(1.75); boxplot(M):


Kita menghitung peluang suatu nilai lebih besar dari 1005, dengan
asumsi nilai-nilai yang diukur berasal dari distribusi normal.


Semua fungsi untuk distribusi di Euler diakhiri dengan ...dis dan
menghitung fungsi distribusi peluang kumulatif (cumulative probability
distribution / CPF).


Kita mencetak hasilnya dalam % dengan ketelitian 2 digit menggunakan
fungsi print.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          0.00 %

Untuk contoh berikutnya, kita mengasumsikan jumlah pria dalam rentang
ukuran yang diberikan berikut.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Berikut adalah plot dari distribusinya.


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


Kita dapat memasukkan data mentah tersebut ke dalam sebuah tabel.


Tabel merupakan metode untuk menyimpan data statistik. Tabel kita
harus berisi tiga kolom: awal rentang, akhir rentang, dan jumlah pria
dalam rentang tersebut.


Tabel dapat dicetak dengan tajuk (header). Kita menggunakan vektor
string untuk mengatur tajuknya.


\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
         155.5     159.5        22
         159.5     163.5        71
         163.5     167.5       136
         167.5     171.5       169
         171.5     175.5       139
         175.5     179.5        71
         179.5     183.5        32
         183.5     187.5         8

Jika kita memerlukan nilai rata-rata dan statistik lainnya dari ukuran
tersebut, kita perlu menghitung titik tengah dari rentang-rentang itu.
Kita dapat menggunakan dua kolom pertama dari tabel kita untuk hal
ini.


Simbol | digunakan untuk memisahkan kolom, fungsi writetable digunakan
untuk menulis tabel, dengan opsi labc untuk menentukan tajuk (header)
kolom.


\>(T[,1]+T[,2])/2 // the midpoint of each interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Namun lebih mudah untuk melipat (fold) rentang-rentang tersebut dengan
vektor [1/2,1/2].


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Sekarang kita dapat menghitung rata-rata dan simpangan dari sampel
dengan frekuensi yang diberikan.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Mari kita tambahkan distribusi normal dari nilai-nilai tersebut ke
plot batang di atas. Rumus untuk distribusi normal dengan rata-rata m
dan simpangan baku d adalah:


Karena nilainya berada di antara 0 dan 1, untuk memplotnya pada plot
batang nilainya harus dikalikan dengan 4 kali jumlah total data.


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


# Tabel

Di dalam direktori buku catatan (*notebook*) ini Anda akan menemukan
sebuah file berisi tabel. Data tersebut merepresentasikan hasil dari
sebuah survei. Berikut adalah empat baris pertama dari file tersebut.
Data ini berasal dari buku daring berbahasa Jerman *"Einführung in die
Statistik mit R"* oleh A. Handl.


\>printfile("table.dat",4);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    printfile:
        open(filename,"r");

Tabel tersebut berisi 7 kolom berupa angka atau token (*string*). Kita
ingin membaca tabel dari file tersebut. Pertama, kita menggunakan
terjemahan kita sendiri untuk token-token tersebut.


Untuk ini, kita mendefinisikan himpunan token. Fungsi `strtokens()`
mengambil vektor *string* dari token dari *string* yang diberikan.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Sekarang kita membaca tabel dengan terjemahan-terjemahan ini.


Argumen `tok2`, `tok4`, dll. adalah terjemahan dari kolom-kolom tabel.
Argumen-argumen ini tidak ada dalam daftar parameter `readtable()`,
sehingga Anda perlu memberikannya dengan `:=`.


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

\>load over statistics;


Untuk mencetak, kita perlu menentukan himpunan token yang sama. Kita
hanya mencetak empat baris pertama saja.


\>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


    MT is not a variable!
    Error in:
    writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,to ...
                       ^

Titik `.` merepresentasikan nilai yang tidak tersedia.


Jika kita tidak ingin menentukan token untuk terjemahan terlebih
dahulu, kita hanya perlu menentukan kolom mana saja yang berisi token
dan bukan angka.


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Fungsi `readtable()` sekarang mengembalikan sebuah himpunan token.


\>tok


    Variable tok not found!
    Error in:
    tok ...
       ^

Tabel tersebut berisi entri-entri dari file dengan token yang telah
diterjemahkan menjadi angka.


*String* khusus `NA="."` diinterpretasikan sebagai *"Not Available"*
(Tidak Tersedia), dan mendapatkan nilai `NAN` (*not a number*) di
dalam tabel. Terjemahan ini dapat diubah menggunakan parameter `NA`
dan `NAval`.


\>MT[1]


    MT is not a variable!
    Error in:
    MT[1] ...
         ^

Berikut adalah isi tabel dengan angka yang belum diterjemahkan.


\>writetable(MT,wc=5)


    Variable or function MT not found.
    Error in:
    writetable(MT,wc=5) ...
                 ^

Demi kemudahan, Anda dapat memasukkan keluaran dari `readtable()` ke
dalam sebuah daftar (*list*).


\>Table={{readtable("table.dat",ctok=ctok)}};


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Dengan menggunakan kolom token yang sama dan token yang dibaca dari
file, kita dapat mencetak tabel tersebut. Kita dapat menentukan
`ctok`, `tok`, dll. atau menggunakan daftar `Table`.


\>writetable(Table,ctok=ctok,wc=5);


    Variable or function Table not found.
    Error in:
    writetable(Table,ctok=ctok,wc=5); ...
                    ^

Fungsi `tablecol()` mengembalikan nilai-nilai dari kolom-kolom tabel
dengan melewati baris mana pun yang memiliki nilai `NAN` (`"."` di
dalam file), beserta indeks dari kolom-kolom yang memuat nilai-nilai
tersebut.


\>{c,i}=tablecol(MT,[5,6]);


    Variable or function MT not found.
    Error in:
    {c,i}=tablecol(MT,[5,6]); ...
                     ^

Kita dapat menggunakan ini untuk mengekstrak kolom-kolom dari tabel
untuk membuat tabel baru.


\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


    Variable or function i not found.
    Error in:
    j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok) ...
                              ^

Tentu saja, dalam kasus ini kita perlu mengekstrak tabel itu sendiri
dari daftar `Table`.


\>MT=Table[1];


    Table is not a variable!
    Error in:
    MT=Table[1]; ...
               ^

Tentu saja, kita juga dapat menggunakannya untuk menentukan nilai
rata-rata dari sebuah kolom atau nilai statistik lainnya.


\>mean(tablecol(MT,6))


    Variable or function MT not found.
    Error in:
    mean(tablecol(MT,6)) ...
                    ^

Fungsi `getstatistics()` mengembalikan elemen-elemen di dalam sebuah
vektor beserta jumlah kemunculannya. Kita menerapkannya pada nilai
`"m"` dan `"f"` di kolom kedua dari tabel kita.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    Variable or function MT not found.
    Error in:
    {xu,count}=getstatistics(tablecol(MT,2)); xu, count, ...
                                        ^

Kita dapat mencetak hasilnya ke dalam sebuah tabel baru.


\>writetable(count',labr=tok[xu]);


    Variable count not found!
    Error in:
    writetable(count',labr=tok[xu]); ...
                     ^

Fungsi `selecttable()` mengembalikan tabel baru dengan nilai-nilai
pada satu kolom yang dipilih berdasarkan vektor indeks. Pertama, kita
mencari indeks dari dua nilai kita di dalam tabel token.


\>v:=indexof(tok,["g","vg"])


    Variable or function tok not found.
    Error in:
    v:=indexof(tok,["g","vg"]) ...
                  ^

Sekarang kita dapat memilih baris-baris pada tabel yang memiliki salah
satu nilai di dalam `v` pada baris ke-5 mereka.


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


    Variable or function MT not found.
    Error in:
    MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5); ...
                         ^

Sekarang kita dapat mencetak tabel tersebut, dengan nilai-nilai yang
telah diekstrak dan diurutkan pada kolom ke-5.


\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


    Variable or function i not found.
    Error in:
    writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7); ...
                    ^

Untuk statistik berikutnya, kita ingin menghubungkan dua kolom dari
tabel. Jadi, kita mengekstrak kolom ke-2 dan ke-4 lalu mengurutkan
tabel tersebut.


\>i=sortedrows(MT,[2,4]);  ...  
\>     writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


    Variable or function MT not found.
    Error in:
    i=sortedrows(MT,[2,4]);    writetable(tablecol(MT[i],[2,4])',c ...
                   ^

Dengan `getstatistics()`, kita juga dapat menghubungkan jumlah
kemunculan pada dua kolom tabel satu sama lain.


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


    Variable or function MT not found.
    Error in:
    MT24=tablecol(MT,[2,4]); {xu1,xu2,count}=getstatistics(MT24[1] ...
                    ^

Sebuah tabel dapat ditulis ke dalam sebuah file.


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


    Variable or function count not found.
    Error in:
    filename="test.dat"; writetable(count,labr=tok[xu1],labc=tok[x ...
                                         ^

Kemudian kita dapat membaca tabel tersebut dari file.


\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


    Could not open the file
    test.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Dan menghapus file.


\>fileremove(filename);


# Distribusi

Dengan `plot2d`, terdapat metode yang sangat mudah untuk memplot
distribusi dari data eksperimental.


\>p=normal(1,1000); //1000 random normal-distributed sample p

\>plot2d(p,distribution=20,style="\\/"); // plot the random sample p

\>plot2d("qnormal(x,0,1)",add=1): // add the standard normal distribution plot


Harap perhatikan perbedaan antara *bar plot* (diagram batang) sebagai
sampel dan kurva normal (distribusi sebenarnya). Masukkan kembali
ketiga perintah tersebut untuk melihat hasil *sampling* (penarikan
sampel) yang lain.


Berikut adalah perbandingan dari 10 simulasi yang masing-masing
terdiri atas 1000 nilai berdistribusi normal menggunakan apa yang
disebut *box plot* (diagram kotak garis). Plot ini menampilkan median,
kuartil 25% dan 75%, nilai minimum dan maksimum, serta pencilan
(*outlier*).


\>p=normal(10,1000); boxplot(p):


Untuk menghasilkan bilangan bulat acak, Euler memiliki fungsi
`intrandom`. Mari kita simulasikan lemparan dadu dan plot
distribusinya.


Kita menggunakan fungsi `getmultiplicities(v,x)`, yang menghitung
seberapa sering elemen-elemen pada `v` muncul di dalam `x`. Lalu, kita
memplot hasilnya menggunakan `columnsplot()`.


\>k=intrandom(1,6000,6);  ...  
\>   columnsplot(getmultiplicities(1:6,k));  ...  
\>   ygrid(1000,color=red):


Meskipun `intrandom(n,m,k)` mengembalikan bilangan bulat berdistribusi
seragam dari 1 hingga `k`, kita dapat menggunakan distribusi bilangan
bulat lainnya yang diberikan dengan `randpint()`.


Pada contoh berikut, probabilitas untuk 1, 2, dan 3 masing-masing
adalah 0,4, 0,1, dan 0,5.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Euler dapat menghasilkan nilai acak dari lebih banyak distribusi.
Silakan lihat dokumentasi referensinya.


Sebagai contoh, kita mencoba distribusi eksponensial. Suatu variabel
acak kontinu $X$ dikatakan memiliki distribusi eksponensial jika
fungsi kepadatan probabilitasnya (PDF) diberikan oleh




dengan parameter


\>plot2d(randexponential(1,1000,2),\>distribution):


Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi
serta inversnya.


\>plot2d("normaldis",-4,4): 


Berikut adalah salah satu cara untuk memplot kuantil.


\>plot2d("qnormal(x,1,1.5)",-4,6);  ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):




Probabilitas untuk berada di area hijau adalah sebagai berikut.


\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Ini dapat dihitung secara numerik menggunakan integral berikut.


\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Mari kita bandingkan distribusi binomial dengan distribusi normal yang
memiliki rata-rata (*mean*) dan simpangan (*deviation*) yang sama.
Fungsi `invbindis()` menyelesaikan interpolasi linear di antara
nilai-nilai bilangan bulat.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Fungsi `qdis()` adalah densitas (*density*) dari distribusi
*chi-square* (khi-kuadrat). Seperti biasa, Euler memetakan vektor ke
fungsi ini. Dengan demikian, kita bisa mendapatkan plot dari semua
distribusi *chi-square* dengan derajat kebebasan 5 hingga 30 secara
mudah melalui cara berikut.


\>plot2d("qchidis(x,(5:5:50)')",0,50):


Euler memiliki fungsi yang akurat untuk mengevaluasi distribusi. Mari
kita periksa `chidis()` dengan sebuah integral.


Penamaannya diupayakan konsisten. Sebagai contoh:


* 
distribusi *chi-square* (khi-kuadrat) adalah `chidis()`,

* 
fungsi inversnya adalah `invchidis()`,

* 
densitasnya (*density*) adalah `qchidis()`.


Komplemen dari distribusi tersebut (*upper tail* / ekor atas) adalah
`chicdis()`.


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.52763
    0.52763

# Distribusi Diskrit

Untuk mendefinisikan distribusi diskrit Anda sendiri, Anda dapat
menggunakan metode berikut.


Pertama, kita menetapkan fungsi distribusinya.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

Artinya, dengan probabilitas `wd[i+1]-wd[i]` kita menghasilkan nilai
acak `i`.


Ini hampir menyerupai distribusi seragam. Mari kita definisikan
pembangkit bilangan acak untuk ini. Fungsi `find(v,x)` mencari nilai
`x` di dalam vektor `v`. Fungsi ini juga berfungsi untuk vektor `x`.


\>function wrongdice (n,m) := find(wd,random(n,m))


Kesalahannya begitu halus sehingga baru terlihat setelah dilakukan
iterasi dalam jumlah yang sangat banyak.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


Berikut adalah fungsi sederhana untuk memeriksa distribusi seragam
dari nilai-nilai `1...K` di dalam `v`. Kita menerima hasilnya jika
untuk semua frekuensi.


\>function checkrandom (v, delta=1) ...


      K=max(v); n=cols(v);
      fr=getfrequencies(v,1:K);
      return max(fr/n-1/K)<delta/sqrt(n);
      endfunction
</pre>
Memang benar, fungsi tersebut menolak distribusi seragam.


\>checkrandom(wrongdice(1,1000000))


    0

Dan fungsi tersebut menerima pembangkit bilangan acak bawaan
(*built-in random generator*).


\>checkrandom(intrandom(1,1000000,6))


    1

Kita dapat menghitung distribusi binomial. Pertama, terdapat
`binomialsum()`, yang mengembalikan probabilitas terjadinya `i`
keberhasilan atau kurang dari `n` percobaan.


\>bindis(410,1000,0.4)


    0.751401349654

Fungsi invers Beta digunakan untuk menghitung interval kepercayaan
Clopper-Pearson bagi parameter `p`. Tingkat signifikansi *default*-nya
adalah `alpha`.


Makna dari interval ini adalah jika `p` berada di luar interval
tersebut, maka hasil pengamatan sebanyak 410 dari 1000 merupakan
kejadian yang jarang (*rare*).


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

Perintah-perintah berikut adalah cara langsung untuk memperoleh hasil
di atas. Namun, untuk nilai `n` yang besar, penjumlahan langsung
(*direct summation*) menjadi kurang akurat dan lambat.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

Ngomong-ngomong, `invbinsum()` menghitung invers dari `binomialsum()`.


\>invbindis(0.75,1000,0.4)


    409.932733047

Dalam permainan Bridge, kita mengasumsikan ada 5 kartu yang belum
diketahui posisinya (dari 52 kartu) di dua tangan (26 kartu). Mari
kita hitung probabilitas pembagian yang lebih buruk daripada 3:2
(misalnya 0:5, 1:4, 4:1, atau 5:0).


\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

Terdapat juga simulasi untuk distribusi multinomial.


\>randmultinomial(10,1000,[0.4,0.1,0.5])


              381           100           519 
              376            91           533 
              417            80           503 
              440            94           466 
              406           112           482 
              408            94           498 
              395           107           498 
              399            96           505 
              428            87           485 
              400            99           501 

# Memplot Data

Untuk memplot data, kita mencoba hasil pemilihan umum di Jerman sejak
tahun 1990, yang diukur dalam jumlah kursi.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


Untuk nama-nama partai, kita menggunakan *string* berisi nama-nama
tersebut.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Mari kita cetak persentasenya dengan rapi.


Pertama, kita mengekstrak kolom-kolom yang diperlukan. Kolom 3 sampai
7 adalah jumlah kursi tiap partai, dan kolom 2 adalah jumlah total
kursi. Kolom 1 adalah tahun pemilu.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Kemudian kita mencetak statistik tersebut dalam bentuk tabel. Kita
menggunakan nama-nama tersebut sebagai judul kolom (*column headers*),
dan tahun-tahun sebagai judul baris (*row headers*). Lebar *default*
untuk kolom adalah `wc=10`, tetapi kita menginginkan keluaran yang
lebih padat. Lebar kolom akan diperluas untuk menyesuaikan label kolom
jika diperlukan.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

Perkalian matriks berikut mengekstrak jumlah persentase dari dua
partai besar, yang menunjukkan bahwa partai-partai kecil telah
memperoleh pijakan di parlemen hingga tahun 2009.


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

Terdapat juga plot statistik sederhana. Kita menggunakannya untuk
menampilkan garis dan titik secara bersamaan. Alternatifnya adalah
memanggil plot2d dua kali dengan opsi &gt;add.


\>statplot(YT,BT1,"b"):


Definisikan beberapa warna untuk setiap partai.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Sekarang kita dapat memplot hasil pemilu tahun 2009 dan perubahannya
ke dalam satu plot menggunakan figure. Kita dapat menambahkan vektor
kolom ke setiap plot.


\>figure(2,1);  ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...  
\>   figure(0):


Plot data menggabungkan baris-baris data statistik ke dalam satu plot.


Baris data statistik merepresentasikan tiap pengamatan atau periode
(seperti tahun pemilu) yang disatukan dalam satu tampilan grafik agar
perbandingannya mudah dibaca.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP);  ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


Plot kolom 3D menampilkan baris-baris data statistik dalam bentuk
kolom. Kita menyediakan label untuk baris dan kolom. `angle` adalah
sudut pandang (*viewing angle*).


Plot kolom 3D membantu memvisualisasikan perbandingan nilai lintas
kategori (kolom) dan pengamatan atau periode (baris) secara spasial.


`angle`mengatur orientasi atau sudut pandang kamera agar kolom-kolom
di bagian depan tidak menutupi kolom di belakangnya.


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=30°,ccols=CP):


Representasi lainnya adalah *mosaic plot*. Perlu diperhatikan bahwa
kolom pada plot ini merepresentasikan kolom dari matriks. Karena
panjang label `CDU/CSU`, kita menggunakan jendela (*window*) yang
lebih kecil dari biasanya.


Mosaic plot memvisualisasikan proporsi kategori secara proporsional
melalui luas kotak/blok, dengan kolom grafik yang sesuai dengan kolom
matriks.


Ukuran jendela yang lebih kecil membantu memberi ruang proporsional
agar label panjang seperti `CDU/CSU` tetap terbaca rapi tanpa tumpang
tindih.


\>shrinkwindow(\>smaller);  ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


Kita juga dapat membuat diagram lingkaran (pie chart). Karena warna
hitam dan kuning membentuk koalisi, kita menyusun ulang urutan
elemennya.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


Berikut adalah jenis plot lainnya.


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


Beberapa plot pada `plot2d` sangat cocok untuk statistika. Berikut
adalah *impulse plot* dari data acak yang terdistribusi seragam pada
`[0,1]`.


Impulse plot menampilkan setiap nilai data sebagai garis vertikal
tipis dari sumbu dasar menuju titik data, sehingga mudah mengamati
nilai diskret atau sampel acak berdampingan.


Terdistribusi seragam pada `[0,1]` berarti setiap nilai acak memiliki
peluang yang sama untuk muncul di seluruh rentang antara `0` dan `1`.


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


Namun untuk data yang terdistribusi secara eksponensial, kita mungkin
memerlukan plot logaritmik.


\>logimpulseplot(1:10,-log(random(1,10))\*10):


Fungsi columnsplot() lebih mudah digunakan karena hanya memerlukan
sebuah vektor nilai. Selain itu, fungsi ini dapat mengatur labelnya
menjadi apa saja yang kita inginkan, seperti yang sudah kita tunjukkan
sebelumnya dalam tutorial ini.


Berikut adalah aplikasi lainnya, di mana kita menghitung karakter
dalam sebuah kalimat dan memplot statistiknya.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


Kita juga dapat mengatur sumbu (axes) secara manual.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Binomial distribution","with p=0.4"]):


Berikut adalah cara untuk memplot frekuensi angka-angka di dalam
sebuah vektor.


Kita membuat sebuah vektor berisi bilangan bulat acak dari 1 sampai 6.


\>v:=intrandom(1,10,10)


    [8,  5,  8,  8,  6,  8,  8,  3,  5,  5]

Kemudian ekstrak angka-angka unik di dalam v.


\>vu:=unique(v)


    [3,  5,  6,  8]

Dan plot frekuensi-frekuensi tersebut ke dalam sebuah columns plot.


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


Kita ingin mendemonstrasikan fungsi-fungsi untuk distribusi empiris
dari nilai-nilai.


* 
Distribusi empiris menggambarkan sebaran kumulatif atau proporsi
* data aktual yang diamati pada sampel tanpa mengasumsikan bentuk
* distribusi teoretis tertentu terlebih dahulu.

* 
Fungsi distribusi empiris di Euler Math Toolbox membantu memeriksa
* nilai persentil, kuantil, atau proporsi pengamatan yang berada di
* bawah ambang batas tertentu secara langsung dari data.


\>x=normal(1,20);


Fungsi empdist(x,vs) memerlukan larik nilai yang sudah terurut. Jadi,
kita harus mengurutkan x terlebih dahulu sebelum dapat menggunakannya.


\>xs=sort(x);


Kemudian kita memplot distribusi empiris dan beberapa batang densitas
ke dalam satu plot. Alih-alih menggunakan bar plot untuk
distribusinya, kali ini kita menggunakan sawtooth plot.


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...  
\>   figure(0):


Plot sebar (scatter plot) mudah dibuat di Euler menggunakan plot titik
biasa (point plot). Grafik berikut menunjukkan bahwa X dan X+Y jelas
berkorelasi positif.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


Sering kali, kita ingin membandingkan dua sampel dari distribusi yang
berbeda. Hal ini dapat dilakukan dengan quantile-quantile-plot (Q-Q
plot).


Untuk pengujian, kita mencoba distribusi Student-t dan distribusi
eksponensial.


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


Plot tersebut dengan jelas menunjukkan bahwa nilai-nilai yang
terdistribusi normal cenderung lebih kecil pada bagian ujung
ekstremnya.


Jika kita memiliki dua distribusi dengan ukuran yang berbeda, kita
dapat memperluas (*expand*) distribusi yang lebih kecil atau
menyusutkan (*shrink*) distribusi yang lebih besar. Fungsi berikut
cocok untuk kedua cara tersebut. Fungsi ini mengambil nilai median
dengan persentase antara `0` dan `1`.


* 
Perbedaan ukuran distribusi pada *Q-Q plot* atau perbandingan sampel
* diatasi dengan menyamakan jumlah titik kuantil melalui
* interpolasi/pengambilan nilai median pada persentase antara `0` dan
* `1`.

* 
Memperluas atau menyusutkan sampel memungkinkan dua distribusi
* dengan panjang berbeda dibandingkan secara sejajar tanpa kehilangan
* struktur kuantil utamanya.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Mari kita bandingkan dua distribusi yang sama.


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


# Regresi dan Korelasi

Regresi linear dapat dilakukan dengan fungsi `polyfit()` atau berbagai
fungsi *fit* lainnya.


Sebagai langkah awal, kita mencari garis regresi untuk data univariat
dengan `polyfit(x,y,1)`.


* 
Regresi linear (`polyfit(x,y,1)`) mencocokkan polinomial berderajat
* `1` (garis lurus) ke pasangan titik data `(x,y)` untuk memodelkan
* hubungan linear sederhana.

* 
Fungsi *fit* alternatif di Euler Math Toolbox menyediakan pendekatan
* lain untuk menyesuaikan model regresi sesuai jenis data atau kriteria
* penyesuaian yang dibutuhkan.


\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])


             x         y
             1         2
             2         3
             3         1
             4         5
             5         6
             6         3
             7         7
             8         8
             9         9
            10         8

Kita ingin membandingkan fit tidak terbobot (non-weighted fit) dan fit
terbobot (weighted fit). Pertama, koefisien dari fit linear.


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Sekarang, koefisien dengan bobot yang menekankan nilai-nilai terakhir.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

Kita menggabungkan semuanya ke dalam satu plot untuk titik-titik data
dan garis-garis regresi, serta untuk bobot-bobot yang digunakan.


\>figure(2,1);  ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


Untuk contoh lainnya, kita membaca survei siswa—meliputi usia mereka,
usia orang tua mereka, dan jumlah saudara kandung—dari sebuah berkas.


Tabel ini memuat `"m"` dan `"f"` pada kolom kedua. Kita menggunakan
variabel `tok2` untuk mengatur terjemahan yang sesuai alih-alih
membiarkan `readtable()` mengumpulkan terjemahan tersebut secara
otomatis.


* 
Membaca data survei dengan `readtable()` memuat kolom numerik (usia
* siswa, usia orang tua, jumlah saudara kandung) dan kolom kategoris
* (seperti jenis kelamin `"m"` dan `"f"`) dari berkas data ke dalam
* workspace Euler Math Toolbox.

* 
Penggunaan `tok2` memungkinkan pemetaan label atau token pada kolom
* kedua ditentukan secara eksplisit, sehingga konsistensi kategori tetap
* terjaga saat data diolah lebih lanjut.


\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);  ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


    Could not open the file
    table1.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Bagaimana usia-usia tersebut saling bergantung? Kesan pertama
diperoleh dari pairwise scatterplot (plot sebar berpasangan).


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


    Variable or function MS not found.
    Error in:
    scatterplots(tablecol(MS,3:5),hd[3:5]): ...
                            ^

Jelas bahwa usia ayah dan usia ibu saling bergantung. Mari kita
tentukan dan plot garis regresinya.


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    MS is not a variable!
    Error in:
    cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1) ...
                ^

Jelas bahwa ini adalah model yang keliru. Garis regresinya adalah
s=17+0.74t, dengan t menyatakan usia ibu dan s menyatakan usia ayah.
Selisih usia mungkin sedikit bergantung pada usia, tetapi tidak
sebesar itu.


Sebaliknya, kita menduga fungsi seperti s=a+t. Maka a adalah rerata
dari s-t. Nilai tersebut merupakan rata-rata selisih usia antara ayah
dan ibu.


\>da:=mean(cs[2]-cs[1])


    cs is not a variable!
    Error in:
    da:=mean(cs[2]-cs[1]) ...
                  ^

Kita plot ini ke dalam satu scatter plot.


\>plot2d(cs[1],cs[2],\>points);  ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add);  ...  
\>   plot2d("x+da",color=blue,\>add):


    cs is not a variable!
    Error in:
    plot2d(cs[1],cs[2],&gt;points);  plot2d("evalpoly(x,ps)",color=re ...
                ^

Berikut adalah box plot dari kedua usia tersebut. Plot ini hanya
menunjukkan bahwa kedua usia tersebut berbeda.


\>boxplot(cs,["mothers","fathers"]):


    Variable or function cs not found.
    Error in:
    boxplot(cs,["mothers","fathers"]): ...
              ^

Menarik bahwa selisih antar-median tidak sebesar selisih antar-rerata.


* 
Selisih antar-median yang lebih kecil menunjukkan bahwa pusat
* distribusi tipikal untuk kedua usia tidak terpisah sejauh yang
* terlihat dari rata-rata hitung.

* 
Selisih antar-rerata yang lebih besar biasanya menandakan adanya
* nilai ekstrem atau kemiringan (*skewness*) pada salah satu distribusi
* usia yang menarik nilai rata-rata lebih jauh.


\>median(cs[2])-median(cs[1])


    cs is not a variable!
    Error in:
    median(cs[2])-median(cs[1]) ...
                ^

Koefisien korelasi menunjukkan adanya korelasi positif.


\>correl(cs[1],cs[2])


    cs is not a variable!
    Error in:
    correl(cs[1],cs[2]) ...
                ^

Korelasi peringkat (rank correlation) merupakan ukuran kesamaan urutan
pada kedua vektor. Nilainya juga cukup positif.


\>rankcorrel(cs[1],cs[2])


    cs is not a variable!
    Error in:
    rankcorrel(cs[1],cs[2]) ...
                    ^

# Membuat Fungsi Baru

Tentu saja, bahasa EMT dapat digunakan untuk memprogram fungsi-fungsi
baru. Misalnya, kita mendefinisikan fungsi kemencengan (skewness).


dimana m sama dengan x.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
Seperti yang terlihat, kita dapat dengan mudah memanfaatkan bahasa
matriks untuk memperoleh implementasi yang sangat singkat dan efisien.
Mari kita coba fungsi ini.


\>data=normal(20); skew(normal(10))


    -0.198710316203

Berikut adalah fungsi lainnya, yang disebut koefisien kemencengan
Pearson (Pearson skewness coefficient).


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    -0.0801873249135

# Simulasi Monte Carlo

Euler dapat digunakan untuk menyimulasikan kejadian acak. Kita sudah
melihat contoh sederhana sebelumnya. Berikut contoh lainnya:
menyimulasikan 1.000 kali lemparan 3 dadu, lalu menanyakan distribusi
dari jumlah mata dadu tersebut.


\>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)


    [5,  17,  35,  44,  75,  97,  114,  116,  143,  116,  104,  53,  40,
    22,  13,  6]

We can plot this now.


\>columnsplot(fs,lab=3:18):


Menentukan distribusi harapan (expected distribution) tidaklah mudah.
Kita menggunakan rekursi tingkat lanjut (advanced recursion) untuk hal
ini.


Fungsi berikut menghitung banyaknya cara bilangan k dapat dinyatakan
sebagai jumlah dari n bilangan dalam rentang 1 hingga m. Fungsi ini
bekerja secara rekursif dengan cara yang jelas.


\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0; 
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
Berikut adalah hasil untuk tiga kali lemparan dadu.


\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
    255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

Kita tambahkan nilai-nilai harapan (expected values) ke dalam plot.


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


Untuk simulasi berikutnya, simpangan dari nilai rerata sebanyak n
variabel acak berdistribusi normal standar N(0,1) adalah 


\>longformat; 1/sqrt(10)


    0.316227766017

Mari kita periksa hal ini dengan simulasi. Kita membangkitkan 10.000
kali vektor acak berukuran 10.


\>M=normal(10000,10); dev(mean(M)')


    0.319493614817

\>plot2d(mean(M)',\>distribution):


Median dari 10 bilangan acak berdistribusi normal standar N(0,1)
memiliki simpangan yang lebih besar.


\>dev(median(M)')


    0.374460271535

Karena kita dapat dengan mudah membangkitkan random walk, kita dapat
menyimulasikan proses Wiener (Wiener process / gerak Brown standar).
Kita mengambil 1.000 langkah dari 1.000 proses, lalu memplot simpangan
baku dan rerata dari langkah ke-$n$ proses-proses tersebut bersama
nilai harapan berwarna merah.


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


# Tests

Uji statistik merupakan perangkat penting dalam statistika. Di Euler,
banyak uji sudah diimplementasikan. Semua uji ini mengembalikan nilai
galat yang kita terima jika kita menolak hipotesis nol.


Sebagai contoh, kita menguji lemparan dadu terhadap distribusi
seragam. Pada 600 lemparan, kita memperoleh nilai-nilai berikut, yang
kemudian kita masukkan ke dalam uji chi-kuadrat.


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.49883

Uji chi-square (chi-kuadrat) juga memiliki mode yang menggunakan
simulasi Monte Carlo untuk menguji statistik tersebut. Hasilnya
seharusnya hampir sama. Parameter &gt;p menafsirkan vektor y sebagai
vektor probabilitas.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.513

Galat ini terlalu besar. Jadi, kita tidak dapat menolak distribusi
seragam. Hal ini tidak membuktikan bahwa dadu kita adil. Namun, kita
tidak dapat menolak hipotesis kita.


Berikutnya, kita membangkitkan 1.000 lemparan dadu menggunakan
pembangkit bilangan acak, lalu melakukan uji yang sama.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.79801

Mari kita uji nilai rerata 100 menggunakan uji-t (t-test).


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.19539

Fungsi ttest() memerlukan nilai rerata (mean), simpangan baku
(deviation), banyaknya data (number of data), serta nilai rerata yang
ingin diuji (mean value to test for).


Sekarang mari kita periksa dua pengukuran untuk rerata yang sama. Kita
menolak hipotesis bahwa keduanya memiliki rerata yang sama jika
hasilnya kurang dari 0,05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.034691

Jika kita menambahkan bias (bias) pada salah satu distribusi, kita
akan memperoleh lebih banyak penolakan (rejections). Ulangi simulasi
ini beberapa kali untuk melihat efeknya.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    0.0002021

Pada contoh berikutnya, kita membangkitkan 20 lemparan dadu acak
sebanyak 100 kali dan menghitung banyaknya angka satu di dalamnya.
Rata-rata harus ada 20/6 = 3,3 angka satu.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.19

Sekarang kita membandingkan banyaknya angka satu dengan distribusi
binomial. Pertama, kita memplot distribusi dari banyaknya angka satu
tersebut.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):

\>t=count(R,21);


Kemudian kita menghitung nilai-nilai harapan (expected values).


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


Kita perlu menggabungkan beberapa angka menjadi kategori agar
ukurannya cukup besar.


\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);


Uji chi-square (chi-kuadrat) menolak hipotesis bahwa distribusi kita
merupakan distribusi binomial jika hasilnya kurang dari 0,05.


\>chitest(t1,b1)


    0.53984

Contoh berikut memuat hasil dua kelompok orang (misalnya laki-laki dan
perempuan) yang memilih salah satu dari enam partai.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

Kita ingin menguji independensi pilihan suara dari jenis kelamin. Uji
tabel *chi^2* (*chi-square table test*) melakukan hal ini. Hasilnya
jauh terlalu besar untuk menolak independensi. Jadi, dari data ini
kita tidak dapat menyatakan apakah pilihan suara bergantung pada jenis
kelamin.


* 
Uji independensi pada tabel kontingensi (`chi^2` tabel): Digunakan
* untuk memeriksa apakah distribusi pilihan partai berbeda secara
* signifikan antar-kelompok jenis kelamin, dengan hipotesis nol bahwa
* pilihan suara bersifat independen dari jenis kelamin.

* 
Nilai hasil yang jauh terlalu besar:Nilai *p-value* yang besar
* menunjukkan bahwa perbedaan proporsi suara antar-kelompok masih berada
* dalam batas variasi acak yang wajar di bawah independensi.

* 
Kesimpulan data: Karena independensi tidak dapat ditolak, data ini
* belum memberikan bukti adanya ketergantungan pilihan suara terhadap
* jenis kelamin—bukan berarti ketergantungan tersebut mustahil ada,
* melainkan belum terdeteksi oleh data ini.


\>tabletest(A)


    0.990701632326

Berikut adalah tabel harapan (*expected table*), jika kita
mengasumsikan frekuensi teramati (*observed frequencies*) dari hasil
pemungutan suara.


* 
Dasar perhitungan tabel harapan pada uji independensi: Pada tabel
* kontingensi berukuran 
*   r \times c 
* (misalnya `2` kelompok jenis kelamin dikali `6` partai), frekuensi
* harapan pada sel baris ke-i dan kolom ke-j di bawah hipotesis
* independensi dihitung dari total baris, total kolom, dan total
* keseluruhan:


* 
Perbandingan dengan frekuensi teramati: Tabel harapan ini
* menunjukkan sebaran suara yang diperkirakan muncul jika jenis kelamin
* dan pilihan partai benar-benar saling bebas, sehingga selisihnya
* terhadap tabel observasi menjadi dasar perhitungan statistik
* *chi-square*.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

Kita dapat menghitung koefisien kontingensi terkoreksi (corrected
contingency coefficient). Karena nilainya sangat dekat dengan 0, kita
menyimpulkan bahwa pilihan suara tidak bergantung pada jenis kelamin.


\>contingency(A)


    0.0427225484717

# Beberapa Uji Tambahan

Berikutnya, kita menggunakan analisis varians (variance analysis /
uji-F) untuk menguji tiga sampel data berdistribusi normal agar
memiliki nilai rerata yang sama. Metode ini disebut ANOVA (analysis of
variance). Di Euler, digunakan fungsi varanalysis().


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

Ini berarti kita menolak hipotesis kesamaan nilai rerata. Kita
melakukannya dengan probabilitas galat sebesar `1,3%`.


Terdapat juga uji median (*median test*), yang menolak sampel data
dengan sebaran rerata yang berbeda dengan menguji median dari sampel
gabungan.


* 
Probabilitas galat `1,3%` (`p = 0,013`): Karena peluang galat ini
* berada di bawah ambang umum `5%` (`0,05`), perbedaan rerata
* antar-sampel dinilai signifikan secara statistik sehingga hipotesis
* kesamaan rerata ditolak.

* 
Prinsip uji median (*median test*): Menggabungkan seluruh sampel
* menjadi satu kumpulan data, menghitung median gabungannya, lalu
* membandingkan proporsi pengamatan di atas dan di bawah median tersebut
* pada tiap kelompok—menjadi alternatif nonparametrik ketika asumsi
* normalitas atau varians pada ANOVA kurang sesuai.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Uji kesamaan lainnya adalah uji peringkat (rank test). Uji ini jauh
lebih tajam daripada uji median (median test).


\>ranktest(a,b)


    0.00199969612469

Dalam contoh berikut, kedua distribusi memiliki nilai rerata yang
sama.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.129608141484

Sekarang kita menyimulasikan dua perlakuan (a dan b) yang diterapkan
pada orang-orang yang berbeda (dua kelompok independen).


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


Uji tanda (signum test / sign test) memutuskan apakah perlakuan a
lebih baik daripada b.


\>signtest(a,b)


    0.0546875

Galatnya terlalu besar. Kita tidak dapat menolak bahwa perlakuan `a`
sama baiknya dengan `b`.


Uji Wilcoxon lebih tajam daripada uji ini, tetapi bergantung pada
nilai kuantitatif dari selisihnya.


* 
Mengapa galat terlalu besar (tidak menolak kesamaan `a` dan `b`):
* *P-value* yang dihasilkan uji tanda berada di atas ambang signifikansi
* umum `0,05`, sehingga bukti sampel belum cukup kuat untuk menyatakan
* bahwa perlakuan `a` berbeda dari `b`—sebagian karena uji tanda
* mengabaikan besarnya selisih antar-pengamatan.

* 
Keunggulan uji Wilcoxon: Uji Wilcoxon (baik uji peringkat bertanda
* Wilcoxon untuk data berpasangan/selisih maupun uji jumlah peringkat
* Wilcoxon/Mann-Whitney untuk dua sampel independen) mengurutkan
* besarnya selisih atau nilai pengamatan, sehingga memanfaatkan
* informasi kuantitatif peringkat lebih baik daripada sekadar tanda `+`
* atau `-` dan umumnya memiliki daya uji (*power*) lebih tinggi.

* 
Konsekuensi ketergantungan pada nilai kuantitatif: Karena
* menggunakan besar kecilnya selisih/peringkat, uji Wilcoxon lebih peka
* terhadap perubahan besar selisih antar-observasi dibanding uji tanda,
* meski tetap lebih tahan terhadap distribusi non-normal dibanding uji-t
* murni.


\>wilcoxon(a,b)


    0.0296680599405

Kita coba dua uji lagi menggunakan deret data yang dibangkitkan
(generated series) di Euler Math Toolbox.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.0068706451766

\>wilcoxon(normal(1,20),normal(1,20))


    0.275145971064

# Bilangan Acak

Berikut adalah pengujian untuk pembangkit bilangan acak (random number
generator). Euler menggunakan pembangkit yang sangat baik, sehingga
kita tidak perlu memperkirakan adanya masalah.


Pertama, kita membangkitkan sepuluh juta bilangan acak pada selang [0,
1].


\>n:=10000000; r:=random(1,n);


Berikutnya, kita menghitung jarak antara dua bilangan berurutan yang
bernilai kurang dari 0,05 pada deret bilangan acak seragam [0, 1]
tersebut.


\>a:=0.05; d:=differences(nonzeros(r<a));


Akhirnya, kita memplot frekuensi kemunculan tiap jarak (gap) dan
membandingkannya dengan nilai harapan teoretisnya.


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


Clear the data.


\>remvalue n;


# Pengantar bagi Pengguna Proyek R

Jelas bahwa Euler Math Toolbox (EMT) tidak bersaing dengan R sebagai
paket statistik khusus. Namun, banyak prosedur dan fungsi statistik
juga tersedia di EMT, sehingga EMT dapat memenuhi kebutuhan dasar.
Terlebih lagi, EMT dilengkapi paket numerik dan sistem aljabar
komputer (*computer algebra system*).


Catatan ini ditujukan bagi Anda yang sudah familiar dengan R, tetapi
perlu mengetahui perbedaan sintaks antara EMT dan R. Pembahasan ini
memberikan gambaran hal-hal yang tampak jelas maupun yang kurang
kentara yang perlu diketahui.


Selain itu, kita juga melihat cara bertukar data antara kedua sistem.


* 
Peran komplementer EMT vs. R: R unggul dalam ekosistem statistik dan
* analisis data spesifik, sedangkan EMT menggabungkan komputasi numerik
* matriks, fungsi statistik dasar, dan aljabar simbolik dalam satu
* lingkungan terpadu.

* 
Perbedaan sintaks dan konvensi: Pengguna R perlu menyesuaikan diri
* dengan perbedaan notasi operasi matriks/vektor, indeks, pengelompokan
* blok, serta penamaan fungsi di EMT dibanding R.

* 
Pertukaran data antar-sistem: Data tabular atau numerik dapat
* dipindahkan antara R dan EMT melalui format pertukaran umum (seperti
* CSV/teks terdelimitas atau matriks numerik) agar analisis lanjutan
* dapat dijalankan di lingkungan yang paling sesuai.


Note that this is a work in progress.


# Sintaks Dasar

Hal pertama yang dipelajari di R adalah membuat vektor. Di EMT,
perbedaan utamanya adalah operator : dapat menerima ukuran langkah
(step size). Selain itu, operator ini memiliki prioritas ikatan
(binding power / precedence) yang rendah.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

Fungsi c() tidak ada di Euler Math Toolbox (EMT). Kita dapat
menggunakan vektor (atau notasi penggabungan vektor/matriks) untuk
menggabungkan elemen-elemen.


Contoh berikut—seperti banyak contoh lainnya—berasal dari dokumen
"Introduction to R" yang disertakan bersama proyek R. Jika Anda
membaca PDF tersebut, Anda akan melihat bahwa alur tutorial ini
mengikuti jalur yang sama.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

Operator kolon dengan ukuran langkah di Euler Math Toolbox (EMT)
digantikan oleh fungsi seq() di R. Kita dapat menulis fungsi tersebut
di EMT.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

Fungsi rep() pada R tidak tersedia di Euler Math Toolbox (EMT). Untuk
input berupa vektor, fungsi tersebut dapat ditulis sendiri di EMT
dengan mengulang elemen atau menyusun salinan vektor sesuai kebutuhan.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Di Euler Math Toolbox (EMT), operator = atau := digunakan untuk
penugasan (assignment), sedangkan operator -&gt; dipakai untuk konversi
atau penulisan satuan (units).


\>125km -\> " miles"


    77.6713990297 miles

Operator &lt;- untuk penugasan memang sering membingungkan—terutama di R,
karena spasi menentukan apakah a &lt;- 4 berarti penugasan atau a &lt; -4
berarti perbandingan "apakah a kurang dari -4".


Di Euler Math Toolbox (EMT), hal tersebut tidak menjadi masalah
penugasan karena EMT memakai = atau := untuk menetapkan nilai. Jika
menulis ekspresi yang membandingkan a dengan -4 di EMT, ekspresi
tersebut langsung dibaca sebagai uji relasional: apakah nilai a lebih
kecil daripada -4 (menghasilkan 1 jika benar dan 0 jika salah).


Plaintext


\>a=2; a<-4


    0

Di R, ekspresi `a&lt;-4&lt;3` dapat berjalan, tetapi `a&lt;-4&lt;-3` tidak. Saya
juga mengalami ambiguitas serupa di EMT, tetapi perlahan mencoba
menghilangkannya sedikit demi sedikit.


EMT dan R sama-sama memiliki vektor bertipe boolean. Namun di EMT,
angka `0` dan `1` digunakan untuk menyatakan salah (*false*) dan benar
(*true*). Di R, nilai benar dan salah tetap dapat digunakan dalam
operasi aritmetika biasa sama seperti di EMT.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

Di Euler Math Toolbox (EMT), perilaku saat menemui operasi
bermasalah—seperti pembagian dengan nol atau domain fungsi yang tidak
valid—dapat mengeluarkan galat (error) atau menghasilkan NAN
(Not-a-Number) bergantung pada pengaturan flag errors.


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

String sama di R dan EMT. Keduanya berada dalam *locale* saat ini,
bukan dalam Unicode.


Di R ada paket-paket untuk Unicode. Di EMT, sebuah string dapat berupa
string Unicode. String Unicode dapat diterjemahkan ke pengkodean lokal
dan sebaliknya. Selain itu, `u"..."` dapat memuat entitas HTML.


\>u"&#169; Ren&eacut; Grothmann"


    Â© RenÃ© Grothmann

Kalimat berikut mungkin dapat atau mungkin tidak dapat ditampilkan
dengan benar pada sistem Anda sebagai huruf A dengan titik dan garis
di atasnya. Hal tersebut bergantung pada fon yang Anda gunakan.


\>chartoutf([480])


    Ç 

Penggabungan string dilakukan dengan + atau |. Operasi ini dapat
menyertakan angka, yang akan dicetak sesuai format yang sedang aktif.


\>"pi = "+pi


    pi = 3.14159265359

# Pengindeksan

Sebagian besar waktu, hal ini akan bekerja seperti di R.


Namun, EMT akan mengartikan indeks negatif dari belakang vektor,
sedangkan R mengartikan x[-n] (atau x[n] pada konteks pengecualian
indeks) sebagai x tanpa elemen ke-n.


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

Perilaku seperti di R tersebut dapat dicapai di Euler Math Toolbox
(EMT) menggunakan fungsi drop().


\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Vektor logika tidak diperlakukan secara khusus sebagai indeks di Euler
Math Toolbox (EMT), berbeda dengan R. Di EMT, kita perlu mengambil
indeks elemen yang bernilai bukan nol (non-zero) terlebih dahulu.


\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

Sama seperti di R, vektor indeks di Euler Math Toolbox (EMT) dapat
berisi elemen berulang.


\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

Nama untuk indeks (named indices) tidak tersedia secara bawaan di
Euler Math Toolbox (EMT). Pada paket statistik seperti R, vektor
bernama (names(x) atau akses x["nama"]) sering dipakai agar pembacaan
dan pengambilan elemen lebih jelas.


Untuk meniru perilaku tersebut di EMT, kita dapat menyimpan daftar
nama (vektor string) berdampingan dengan vektor nilai, lalu membuat
fungsi pencari indeks berdasarkan nama.


\>function sel (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["first","second","third","fourth"]; sel(x,["first","third"],s)


    
    Trying to overwrite protected function sel!
    Error in:
    function sel (v,i,s) := v[indexof(s,i)]; ... ...
                 ^
    [10.4,  3.1]

# Tipe Data

Euler Math Toolbox (EMT) memiliki tipe data yang lebih tetap (fixed)
dibandingkan R. Di R, vektor dapat tumbuh secara dinamis: kita bisa
memulai dari vektor kosong lalu langsung memberi nilai pada elemen
ke-17 seperti v[17] &lt;- 5 (dan R otomatis mengisi posisi di antaranya
dengan NA). Hal ini tidak dapat dilakukan langsung di EMT.


Memperbesar vektor di EMT secara berulang—misalnya dengan
menggabungkan elemen satu per satu di dalam perulangan (v = [v,
nilai])—memang kurang efisien karena setiap langkah dapat
mengalokasikan atau menyalin ulang memori vektor.


\>v=[]; for i=1 to 10000; v=v|i; end;


Di Euler Math Toolbox (EMT), cara yang kurang efisien tersebut bekerja
dengan menyusun vektor baru berisi v dan elemen tambahan i di atas
stack, lalu menyalin vektor hasil tersebut kembali ke variabel global
v.


Pendekatan yang lebih efisien adalah mendefinisikan (mengalokasikan)
vektor tersebut terlebih dahulu sebelum diisi nilainya.


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


Untuk mengubah tipe data (data types) di Euler Math Toolbox (EMT),
kita dapat menggunakan fungsi konversi tipe seperti complex().


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Konversi ke string hanya dimungkinkan untuk tipe data elementer saja.
Format yang sedang aktif digunakan untuk penggabungan string
sederhana. Namun, tersedia fungsi seperti print() atau frac().


Untuk vektor, Anda dapat dengan mudah menulis fungsi Anda sendiri.


\>function tostr (v) ...


    s="[";
    loop 1 to length(v);
       s=s+print(v[#],2,0);
       if #<length(v) then s=s+","; endif;
    end;
    return s+"]";
    endfunction
</pre>
\>tostr(linspace(0,1,10))


    [0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]

Untuk komunikasi dengan Maxima, terdapat fungsi convertmxm(), yang
juga dapat digunakan untuk memformat sebuah vektor untuk keluaran
(output).


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

Untuk LaTeX, perintah tex dapat digunakan untuk mendapatkan
kode/perintah LaTeX.


\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

# Faktor dan Tabel

Dalam Introduction to R, terdapat contoh mengenai apa yang disebut
faktor (factors).


Berikut ini adalah daftar wilayah (territories) dari 30 negara bagian
(states).


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];


Misalkan kita memiliki data pendapatan (incomes) yang bersesuaian
untuk masing-masing dari 30 negara bagian tersebut.


\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Sekarang kita ingin menghitung rata-rata pendapatan untuk tiap
wilayah. Sebagai program statistik, R memiliki factor() dan tapply()
untuk keperluan ini.


Di Euler Math Toolbox (EMT), kita dapat melakukannya dengan mencari
indeks setiap wilayah di dalam daftar wilayah unik (unique list).


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Pada tahap tersebut, kita dapat menulis fungsi loop sendiri untuk satu
faktor saja.


Atau, kita bisa meniru fungsi tapply() dengan cara berikut.


\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
Memang sedikit kurang efisien jika daftar kategori unik (unique(f))
dihitung ulang pada setiap iterasi atau pemanggilan terpisah, tetapi
cara tersebut tetap berjalan dengan baik dan mudah dipahami.


\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

Catatan tersebut tepat: pendekatan ini bekerja untuk vektor kategori
wilayah mana pun yang diberikan, selama panjang vektor nilai dan
vektor kategori bersesuaian.


\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

Paket statistik di Euler Math Toolbox (EMT) juga mendukung struktur
tabel mirip seperti di R, dengan fungsi seperti readtable() dan
writetable() untuk input dan keluaran.


Dengan struktur tabel atau keluaran terformat tersebut, kita dapat
menampilkan rata-rata pendapatan negara bagian per wilayah secara rapi
dan mudah dibaca.


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

Kita juga dapat mencoba meniru perilaku R secara lengkap.


Faktor-faktor tersebut sebaiknya disimpan secara jelas dalam sebuah
koleksi beserta tipe dan kategorinya (negara bagian dan wilayah dalam
contoh kita). Untuk EMT, kita menambahkan indeks yang sudah dihitung
terlebih dahulu (*pre-computed indices*).


\>function makef (t) ...


    ## Factor data
    ## Returns a collection with data t, unique data, indices.
    ## See: tapply
    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);


Sekarang elemen ketiga dari koleksi tersebut akan berisi
indeks-indeksnya.


\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Sekarang kita dapat meniru tapply() dengan cara berikut. Fungsi
tersebut akan mengembalikan sebuah tabel sebagai koleksi yang berisi
data tabel dan judul kolom (column headings).


\>function tapply (t:vector,tf,f$:call) ...


    ## Makes a table of data and factors
    ## tf : output of makef()
    ## See: makef
    uf=tf[2]; f=tf[3]; x=zeros(length(uf));
    for i=1 to length(uf);
       ind=nonzeros(f==i);
       if length(ind)==0 then x[i]=NAN;
       else x[i]=f$(t[ind]);
       endif;
    end;
    return {{x,uf}};
    endfunction
</pre>
Kita belum menambahkan banyak pemeriksaan tipe (type checking) di
sini. Satu-satunya tindakan pencegahan berkaitan dengan kategori
(faktor) yang tidak memiliki data. Namun, kita sebaiknya memeriksa
kesesuaian panjang vektor target (t) serta validitas struktur koleksi
faktor (tf).


Tabel ini kemudian dapat dicetak sebagai tabel menggunakan
writetable().


\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

# Array

Di Euler Math Toolbox (EMT), array hanya memiliki dua dimensi dan tipe
datanya disebut matriks (matrix). Namun, menulis fungsi untuk dimensi
yang lebih tinggi atau pustaka C untuk keperluan tersebut tergolong
mudah.


R mendukung lebih dari dua dimensi. Di R, array pada dasarnya adalah
sebuah vektor yang memiliki atribut dimensi (dim).


Di EMT, vektor adalah matriks dengan satu baris, dan dapat diubah
menjadi matriks berdimensi lain menggunakan redim().


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

Ekstraksi baris dan kolom, atau submatriks (sub-matrices), di Euler
Math Toolbox (EMT) sangat mirip dengan di R.


\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

Namun, di R kita dapat menetapkan satu nilai ke daftar indeks tertentu
pada sebuah vektor secara langsung. Di Euler Math Toolbox (EMT), hal
yang sama hanya dapat dilakukan menggunakan loop.


\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
Hal ini menunjukkan bahwa matriks di Euler Math Toolbox (EMT)
dilewatkan berdasarkan referensi (pass by reference) ke dalam fungsi.
Jika Anda tidak ingin mengubah matriks asli M, Anda perlu menyalinnya
terlebih dahulu di dalam fungsi.


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

Produk luar (outer product) di Euler Math Toolbox (EMT) hanya dapat
dilakukan antarvektor. Operasi ini terjadi secara otomatis karena
sifat bahasa matriksnya: satu vektor harus berupa vektor kolom (n × 1)
dan vektor lainnya berupa vektor baris (1 × m).


\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

Pada PDF pengantar untuk R terdapat sebuah contoh yang menghitung
distribusi dari ab - cd untuk a, b, c, dan d yang dipilih secara acak
dari 0 sampai n. Solusi di R adalah membentuk matriks berdimensi 4 dan
menjalankan table() di atasnya.


Tentu saja, hal ini dapat dicapai dengan loop. Namun, loop tidak
efektif di EMT maupun di R. Di EMT, kita bisa menulis loop tersebut
dalam bahasa C dan itu akan menjadi solusi tercepat.


Akan tetapi, kita ingin meniru perilaku R. Untuk itu, kita perlu
meratakan (flatten) hasil perkalian ab dan membuat matriks dari ab -
cd.


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


Selain multiplisitas eksak tiap nilai unik, Euler Math Toolbox (EMT)
juga dapat menghitung frekuensi dalam vektor secara langsung
menggunakan fungsi bawaan seperti count().


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

Cara termudah untuk memplot vektor nilai atau frekuensi tersebut
sebagai distribusi di Euler Math Toolbox (EMT) adalah menggunakan
fungsi plot bawaan seperti plot2d(..., histogram=...) atau
columns(...) / barplot(...) pada vektor hasil perataan.


\>plot2d(q,distribution=11):


Kita juga dapat menghitung jumlah data pada interval yang dipilih
terlebih dahulu. Tentu saja, langkah berikutnya menggunakan
`getfrequencies()` secara internal.


Karena fungsi `histo()` mengembalikan frekuensi, kita perlu
menskalakannya agar integral di bawah grafik batang sama dengan `1`.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


# List (Lists)

Di Euler Math Toolbox (EMT), terdapat dua jenis list. Satu adalah list
global yang dapat diubah (mutable), dan satunya lagi adalah tipe list
yang tidak dapat diubah (immutable). Kita tidak membahas list global
di sini.


Tipe list yang tidak dapat diubah di EMT disebut koleksi (collection).
Koleksi berperilaku seperti struct di bahasa C, tetapi
elemen-elemennya hanya bernomor dan tidak memiliki nama.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

Saat ini elemen-elemen koleksi tidak memiliki nama, meskipun nama
dapat ditetapkan untuk keperluan khusus. Elemen-elemen tersebut
diakses menggunakan nomor indeks.


\>(L[4])[2]


    1992

# File Input dan Output (Membaca dan Menulis Data)

Kita sering ingin mengimpor matriks data dari sumber lain ke Euler
Math Toolbox (EMT). Bagian tutorial ini membahas berbagai cara
melakukannya, dan fungsi dasarnya adalah writematrix() serta
readmatrix().


Mari kita tunjukkan cara membaca dan menulis sebuah vektor bilangan
real ke berkas.


\>a=random(1,100); mean(a), dev(a),


    0.50908
    0.30116

Untuk menulis data ke berkas, gunakan fungsi writematrix().


Karena berkas pengantar ini kemungkinan besar berada di direktori yang
tidak memiliki izin tulis (write access), data ditulis ke direktori
home pengguna. Untuk notebook milik Anda sendiri, langkah ini tidak
diperlukan karena berkas data akan ditulis ke direktori yang sama.


\>filename="test.dat";


Sekarang kita menulis vektor kolom a' ke berkas. Hal ini menghasilkan
satu angka pada setiap baris berkas tersebut.


\>writematrix(a',filename);


Untuk membaca data tersebut, kita menggunakan readmatrix().


\>a=readmatrix(filename)';


Lalu kemudian menghapus file.


\>fileremove(filename);

\>mean(a), dev(a),


    0.49815
    0.28037

Fungsi writematrix() maupun writetable() di Euler Math Toolbox (EMT)
dapat dikonfigurasi untuk pengaturan bahasa atau lokal lain.


Sebagai contoh, pada sistem berbahasa Indonesia (menggunakan koma
sebagai pemisah desimal), Excel membutuhkan nilai desimal berkoma yang
dipisahkan oleh titik koma (;) di dalam berkas CSV—berbeda dari bawaan
comma-separated values (koma ,). Berkas test.csv berikut akan muncul
di folder aktif Anda.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");


Sekarang Anda dapat membuka berkas tersebut secara langsung
menggunakan Excel dengan pengaturan lokal bahasa Indonesia.


\>fileremove(filename);


Terkadang kita memiliki string yang berisi token-token seperti contoh
berikut.


\>s1:="f m m f m m m f f f m m f";  ...  
\>   s2:="f f f m m f f";


Untuk melakukan tokenisasi pada string di Euler Math Toolbox (EMT),
kita mendefinisikan vektor token atau pemisah yang ingin diproses dan
dipisahkan dari string sumber.


\>tok:=["f","m"]


    f
    m

Setelah token dipisahkan ke dalam vektor, kita dapat menghitung jumlah
kemunculan (frekuensi) tiap token unik di dalam string dan
menampilkannya sebagai tabel di Euler Math Toolbox (EMT).


\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));


Tuliskan tabel tersebut dengan header token.


\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

Untuk keperluan statistika, Euler Math Toolbox (EMT) dapat membaca dan
menulis tabel secara langsung.


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();


Berkas tabel tersebut tampak seperti ini.


\>printfile(file)


    A,B,C
    0.7003664386138074,0.1875530821001213,0.3262339279660414
    0.5926249243193858,0.1522927283984059,0.368140583062521
    0.8065535209872989,0.7265910840408142,0.7332619844597152
    

Fungsi readtable() dalam bentuknya yang paling sederhana dapat membaca
berkas tersebut dan mengembalikan sebuah koleksi (collection) berisi
nilai-nilai data serta baris-baris judul (heading lines).


\>L=readtable(file,\>list);


Koleksi hasil pembacaan tersebut dapat dicetak dengan writetable()
langsung ke notebook Euler Math Toolbox (EMT) maupun ditulis ke sebuah
berkas.


\>writetable(L,wc=10,dc=5)


             A         B         C
       0.70037   0.18755   0.32623
       0.59262   0.15229   0.36814
       0.80655   0.72659   0.73326

Matriks nilai-nilainya berada pada elemen pertama koleksi L (L{1}).
Perlu diperhatikan bahwa fungsi mean() di Euler Math Toolbox (EMT)
menghitung nilai rata-rata dari baris-baris sebuah matriks.


\>mean(L[1])


      0.40472 
      0.37102 
      0.75547 

# CSV Files

First, let us write a matrix into a file. For the output, we generate a file in the current
working directory. 


\>file="test.csv";  ...  
\>   M=random(3,3); writematrix(M,file);


Here is the content of this file.


\>printfile(file)


    0.8221197733097619,0.821531098722547,0.7771240608094004
    0.8482947121863489,0.3237767724883862,0.6501422353377985
    0.1482301827518109,0.3297459716109594,0.6261901074210923
    

This CVS can be opened on English systems into Excel by a double click. If you get such a file
on a German system, you need to import the data into Excel taking care of the decimal dot.


But the decimal dot is the default format for EMT too. You can read a matrix from a file with
readmatrix().


\>readmatrix(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

It is possible to write several matrices to one file. The open() command can open a file for
writing with the "w" parameter. The default is "r" for reading.


\>open(file,"w"); writematrix(M); writematrix(M'); close();


The matrices are separated by a blank line. To read the matrices, open the file and call
readmatrix() several times.


\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

In Excel or similar spreadsheets, you can export a matrix as CSV (comma separated values). In
Excel 2007, use "save as" and "other formats", then select "CSV". Make sure, the current table
contains only data you wish to export.


Here is an example.


\>printfile("excel-data.csv")


    Could not open the file
    excel-data.csv
    for reading!
    Try "trace errors" to inspect local variables after errors.
    printfile:
        open(filename,"r");

As you can see, my German system has used a semicolon as separator and a decimal comma. You
can can change this in the system settings or in Excel, but it is not necessary for reading
the matrix into EMT.


The easiest way to read this into Euler is readmatrix(). All commas are replaced by dots with
the parameter &gt;comma. For English CSV, simply omit this parameter.


\>M=readmatrix("excel-data.csv",\>comma)


    Could not open the file
    excel-data.csv
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readmatrix:
        if filename&lt;&gt;"" then open(filename,"r"); endif;

Let us plot this.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


There are more elementary ways to read data from a file. You can open the file and read the
numbers line by line. The function getvectorline() will read numbers from a line of data. By
default, it expects a decimal dot. But it can also use a decimal comma, if you call
setdecimaldot(",") before you use this function.


The following function is an example for this. It will stop at the end of the file or an empty
line.


\>function myload (file) ...


    open(file);
    M=[];
    repeat
       until eof();
       v=getvectorline(3);
       if length(v)>0 then M=M_v; else break; endif;
    end;
    return M;
    close(file);
    endfunction
</pre>
\>myload(file)


      0.82212         0   0.82153         0   0.77712 
      0.84829         0   0.32378         0   0.65014 
      0.14823         0   0.32975         0   0.62619 

It would also be possible to read all numbers in that file with getvector().


\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


      0.82212         0   0.82153 
            0   0.77712   0.84829 
            0   0.32378         0 

Thus it is very easy to save a vector of values, one value in each line and read back this
vector.


\>v=random(1000); mean(v)


    0.50303

\>writematrix(v',file); mean(readmatrix(file)')


    0.50303

# Using Tables

Tables can be used to read or write numerical data. For an example, we write a table with
row and column headers to a file.


\>file="test.tab"; M=random(3,3);  ...  
\>   open(file,"w");  ...  
\>   writetable(M,separator=",",labc=["one","two","three"]);  ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
          0.09,      0.39,      0.86
          0.39,      0.86,      0.71
           0.2,      0.02,      0.83

This can be imported into Excel.


To read the file in EMT, we use readtable().


\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
          0.09      0.39      0.86
          0.39      0.86      0.71
           0.2      0.02      0.83

# Analyzing a Line

You could even evaluate each line by hand. Suppose, we have a line of the following format.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

First we can tokenize the line.


\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

Then we can evaluate each element of the line using appropriate evaluations.


\>day(vt[1]),  ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

Using regular expressions, it is possible to extract almost any information from a line of
data.


Assume we have the following line an HTML document.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

To extract this, we use a regular expression, which searches for


 - a closing bracket &gt;,  
 - any string not containing brackets with a sub-match "(...)",  
 - an opening and a closing bracket using the shortest solution,  
 - again any string not containing brackets,  
 - and an opening bracket &lt;.  

Regular expressions are somewhat difficult to learn but very powerful.


\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");


The result is the position of the match, the matched string, and a vector of strings for
sub-matches.


\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

Here is a function, which reads all numerical items between &lt;td&gt; and
&lt;/td&gt;.


\>function readtd (line) ...


    v=[]; cp=0;
    repeat
       {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
       until pos==0;
       if length(vt)>0 then v=v|vt[1]; endif;
       cp=pos+strlen(s);
    end;
    return v;
    endfunction
</pre>
\>readtd(line+"<td\>non-numerical</td\>")


    1145.45
    5.6
    -4.5
    non-numerical

# Membaca dari Web

Sebuah situs web atau berkas dengan URL dapat dibuka di EMT dan dibaca
baris demi baris.


Pada contoh tersebut, kita membaca versi terkini dari situs EMT. Kita
menggunakan ekspresi reguler untuk memindai "Version ..." pada sebuah
judul (heading).


\>function readversion () ...


    urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
    repeat
      until urleof();
      s=urlgetline();
      k=strfind(s,"Version ",1);
      if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
    end;
    urlclose();
    endfunction
</pre>
\>readversion


    Version 2024-01-12

# Variabel Keluar dan Masuk

Anda dapat menuliskan sebuah variabel dalam bentuk definisi Euler
(pernyataan penugasan yang siap dijalankan kembali di EMT) ke sebuah
berkas maupun langsung ke baris perintah (command line).


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

Untuk keperluan uji coba, kita membuat sebuah berkas Euler di
direktori kerja (work directory) Euler Math Toolbox (EMT).


\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];

Sekarang kita dapat memuat berkas tersebut. Eksekusinya akan
mendefinisikan matriks M.


\>load(file); show M,


    M = 
      0.59918   0.79603 
      0.51672   0.29967 

Jika writevar() digunakan pada sebuah variabel di Euler Math Toolbox
(EMT), fungsi ini akan mencetak definisi variabel tersebut lengkap
dengan nama variabelnya.


\>writevar(M); writevar(inch$)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];
    inch$ = 0.0254;

Kita juga dapat membuka berkas baru atau menambahkan (append) isi ke
berkas yang sudah ada. Pada contoh ini, kita menambahkan data/definisi
baru ke berkas yang sebelumnya telah dibuat.


\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 = 
      0.30287   0.15372 
       0.7504   0.75401 
    M2 = 
      0.27213 
     0.053211 
      0.70249 

Untuk menghapus berkas di Euler Math Toolbox (EMT), gunakan fungsi
fileremove().


\>fileremove(file);


Sebuah vektor baris di dalam berkas tidak memerlukan koma jika setiap
angkanya ditempatkan pada baris baru tersendiri. Di Euler Math Toolbox
(EMT), kita dapat membuat berkas seperti ini dengan membuka berkas
lalu menulis setiap elemen baris demi baris menggunakan writeln().


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.344851384551
    0.0807510017715
    0.876519562911
    0.754157709472
    0.688392638934
    ];

\>load(file); M


    [0.34485,  0.080751,  0.87652,  0.75416,  0.68839]

