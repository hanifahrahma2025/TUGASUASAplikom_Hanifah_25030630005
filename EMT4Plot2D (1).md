# Hanifah Rahma Sari (25030630005)
# Menggambar Grafik 2D dengan EMT

Notebook ini menjelaskan tentang cara menggambar berbagaikurva dan
grafik 2D dengan software EMT. EMT menyediakan fungsi plot2d() untuk
menggambar berbagai kurva dan grafik dua dimensi (2D).


## Plot Dasar/Grafik Dasar

Terdapat fungsi-fungsi yang sangat mendasar dari plot. Ada koordinat
layar, yang selalu berkisar dari 0 hingga 1024 pada setiap sumbu,
tidak peduli apakah layarnya berbentuk persegi atau tidak. Dan ada
koordinat plot, yang dapat diatur menggunakan setplot(). Pemetaan
antar koordinat tersebut bergantung pada jendela plot yang aktif.
Sebagai contoh, fungsi bawaan shrinkwindow() memberikan ruang untuk
label sumbu dan judul plot.


Pada contoh ini, kita hanya menggambar beberapa garis acak dengan
berbagai warna. Untuk rincian lebih lanjut mengenai fungsi-fungsi ini,
pelajari fungsi-fungsi inti dari EMT.


\>clg; // clear screen

\>window(0,0,1024,1024); // use all of the window

\>setplot(0,1,0,1); // set plot coordinates

\>hold on; // start overwrite mode

\>n=100; X=random(n,2); Y=random(n,2);  // get random points

\>colors=rgb(random(n),random(n),random(n)); // get random colors

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // plot

\>hold off; // end overwrite mode

\>insimg; // insert to notebook

\>reset;


Kita perlu menahan grafik (hold), karena perintah plot() akan
menghapus isi jendela plot.


Untuk menghapus semua yang telah kita buat, kita menggunakan perintah
reset().


Untuk menampilkan gambar hasil plot di layar notebook, perintah
plot2d() dapat diakhiri dengan titik dua (:). Cara lain adalah
perintah plot2d() diakhiri dengan titik koma (;), kemudian menggunakan
perintah insimg() untuk menampilkan gambar hasil plot.


Sebagai contoh lain, kita menggambar sebuah plot sebagai sisipan
(insert) di dalam plot lainnya. Hal ini dilakukan dengan
mendefinisikan jendela plot yang lebih kecil. Perhatikan bahwa jendela
ini tidak menyediakan ruang untuk label sumbu di luar jendela plot.
Kita harus menambahkan sedikit margin untuk hal tersebut sesuai
kebutuhan. Perhatikan juga bahwa kita menyimpan dan mengembalikan
ukuran jendela penuh, serta menahan plot saat ini ketika kita
menggambar plot sisipan tersebut.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):

\>hold off;

\>window(ow);


Plot dengan beberapa figur/tampilan (multiple figures) dapat dibuat
dengan cara yang sama. Terdapat fungsi utilitas figure() untuk
kebutuhan ini.


## Rasio Aspek Plot (Plot Aspect)

Plot bawaan menggunakan jendela plot berbentuk persegi. Anda dapat
mengubahnya menggunakan fungsi aspect(). Jangan lupa untuk
mengembalikan (reset) rasio aspeknya nanti. Anda juga dapat mengubah
pengaturan bawaan ini melalui menu "Set Aspect" ke rasio aspek
tertentu atau disesuaikan dengan ukuran jendela grafik saat ini.


Namun, Anda juga bisa mengubahnya khusus untuk satu plot saja. Untuk
melakukan ini, ukuran area plot saat ini akan diubah, dan jendela
diatur sedemikian rupa sehingga label memiliki cukup ruang.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):

\>aspect();

\>reset;


Fungsi reset() mengembalikan pengaturan bawaan (default) plot,
termasuk rasio aspeknya.


# Grafik 2D di Euler

EMT Math Toolbox memiliki fitur plot 2D, baik untuk data maupun
fungsi. EMT menggunakan fungsi plot2d. Fungsi ini dapat memplot fungsi
dan data.


Plotting juga dapat dilakukan di Maxima menggunakan Gnuplot atau di
Python menggunakan Matplotlib.


Euler dapat menampilkan grafik 2D dari


* 
ekspresi

* 
fungsi, variabel, atau kurva parametrik

* 
vektor nilai x-y


* 
kumpulan titik (cloud of points) pada bidang

* 
kurva implisit dengan tingkat (levels) atau daerah tingkat (level
* regions)


* 
fungsi kompleks.


Gaya plot mencakup berbagai gaya untuk garis dan titik, plot batang
(bar plots), serta plot diarsir (shaded plots).


# Plot Ekspresi atau Variabel

Sebuah ekspresi tunggal dalam variabel "x" (misalnya "4*x^2") atau
nama suatu fungsi (misalnya "f") akan menghasilkan grafik dari fungsi
tersebut.


Berikut adalah contoh paling dasar, yang menggunakan rentang bawaan
(default range) serta mengatur rentang-y yang sesuai agar pas dengan
grafik fungsi tersebut.


Catatan: Jika Anda mengakhiri baris perintah dengan tanda titik dua
(":"), plot akan disisipkan ke dalam jendela teks. Jika tidak, tekan
tombol TAB untuk melihat plot jika jendela plot tertutup.


\>plot2d("x^2"):

\>aspect(1.5); plot2d("x^3-x"):

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 25 baris


Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya
gambar plot menggunakan sumbu X dengan rentang nilai dari -2 sampai
dengan 2. Untuk mengubah rentang nilai X dan Y, Anda dapat menambahkan
nilai-nilai batas X (dan Y) di belakang ekspresi yang digambar.


Rentang plot diatur dengan parameter terdistribusi (assigned
parameters) berikut


* 
a,b: rentang-x (default: -2,2)

* 
c,d: rentang-y (default: disesuaikan otomatis dengan nilai)

* 
r: opsi alternatif berupa jari-jari (radius) di sekitar titik pusat
* plot

* 
cx,cy: koordinat titik pusat plot (default: 0,0)


\>plot2d("x^3-x",-1,2):

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


Alternatif selain tanda titik dua adalah perintah insimg(baris), yang
menyisipkan plot sesuai dengan jumlah baris teks yang ditentukan.


Pada bagian opsi, plot dapat diatur agar muncul


- di dalam jendela tersendiri yang ukurannya dapat diubah (resizable
window)


- di dalam jendela notebook


Gaya-gaya tampilan lainnya dapat diperoleh dengan menggunakan
perintah-perintah plot tertentu.


Bagaimanapun juga, tekan tombol Tab untuk melihat plot jika plot
tersebut tersembunyi.


Untuk membagi jendela menjadi beberapa plot, gunakan perintah
figure(). Pada contoh ini, kita memplot x^1 hingga x^4 ke dalam 4
bagian jendela. figure(0) mengembalikan jendela ke tampilan bawaan
(default).


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


Pada plot2d(), terdapat pilihan gaya alternatif yang tersedia
menggunakan grid=x. Untuk memberikan gambaran umum, kami menampilkan
berbagai gaya kisi (grid) dalam satu figur (lihat di bawah untuk
penggunaan perintah figure()). Gaya grid=0 tidak disertakan, yang mana
gaya tersebut tidak menampilkan kisi maupun bingkai.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


Jika argumen untuk plot2d() berupa sebuah ekspresi yang diikuti oleh
empat angka, angka-angka tersebut merupakan rentang sumbu-x dan
sumbu-y untuk plot tersebut.


Sebagai alternatif, a, b, c, d dapat ditentukan sebagai parameter
terdistribusi seperti a=... dan seterusnya.


Pada contoh berikut, kita mengubah gaya kisi (grid), menambahkan
label, dan menggunakan label vertikal untuk sumbu-y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


Gambar-gambar yang dihasilkan dari penyisipan plot ke dalam jendela
teks disimpan di direktori yang sama dengan notebook, secara bawaan
(default) berada di dalam subdirektori bernama "images". Gambar-gambar
tersebut juga digunakan saat melakukan ekspor ke HTML.


Anda dapat menandai gambar apa saja secara langsung dan menyalinnya ke
papan klip (clipboard) menggunakan tombol Ctrl-C. Tentu saja, Anda
juga dapat mengekspor grafik yang sedang aktif menggunakan
fungsi-fungsi yang tersedia di menu File.


Fungsi atau ekspresi di dalam plot2d dievaluasi secara adaptif. Untuk
kecepatan yang lebih tinggi, matikan pemplotan adaptif dengan
&lt;adaptive dan tentukan jumlah subinterval dengan n=.... Hal ini
biasanya hanya diperlukan dalam kasus-kasus tertentu saja.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):

\>plot2d("x^x",r=1.2,cx=1,cy=1):


Perhatikan bahwa x^x tidak terdefinisi untuk x&lt;=0. Fungsi plot2d
menangkap kesalahan ini dan mulai membuat plot segera setelah fungsi
tersebut terdefinisi. Hal ini berlaku untuk semua fungsi yang
mengembalikan nilai NAN di luar rentang definisinya.


\>plot2d("log(x)",-0.1,2):


Parameter square=true (atau &gt;square) memilih rentang-y secara otomatis
sehingga hasilnya berupa jendela plot berbentuk persegi. Perhatikan
bahwa secara bawaan (default), Euler menggunakan ruang berbentuk
persegi di dalam jendela plot.


\>plot2d("x^3-x",\>square):

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


Jika Anda membutuhkan ruang lebih untuk label-y, panggil
shrinkwindow() dengan parameter smaller, atau atur nilai positif untuk
parameter smaller di dalam plot2d().


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


Ekspresi simbolik juga dapat digunakan, karena ekspresi tersebut
disimpan sebagai ekspresi teks (string) sederhana.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):

\>a:=5.6; expr &= exp(-a\*x^2)/a; // define expression

\>plot2d(expr,-2,2): // plot from -2 to 2

\>plot2d(expr,r=1,thickness=2): // plot in a square around (0,0)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // add another plot

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot in rectangle

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // keep plot square

\>plot2d("x^2",0,1,steps=1,color=red,n=10):

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


# Fungsi dalam Satu Parameter

Fungsi pemplotan paling penting untuk plot bidang (planar plots)
adalah plot2d(). Fungsi ini diimplementasikan dalam bahasa Euler di
dalam berkas "plot.e", yang diunggah (load) pada saat awal program
dijalankan.


Berikut adalah beberapa contoh penggunaan suatu fungsi. Seperti biasa
di EMT, untuk fungsi yang bekerja dengan fungsi atau ekspresi lain,
Anda dapat meneruskan parameter tambahan (selain $x$) yang bukan
merupakan variabel global ke fungsi tersebut menggunakan parameter
titik koma (semicolon parameters) atau dengan koleksi pemanggilan
(call collection).


\>function f(x,a) := x^2/a+a\*x^2-x; // define a function

\>a=0.3; plot2d("f",0,1;a): // plot with a=0.3

\>plot2d("f",0,1;0.4): // plot with a=0.4

\>plot2d({{"f",0.2}},0,1): // plot with a=0.2

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot with 0.1

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


Berikut adalah ringkasan fungsi-fungsi yang diterima:


* 
Ekspresi atau ekspresi simbolik dalam x

* 
Fungsi atau fungsi simbolik berdasarkan nama seperti "f"

* 
Fungsi simbolik hanya dengan nama f


Fungsi plot2d() juga menerima fungsi simbolik. Untuk fungsi simbolik,
pengunaan nama fungsinya saja sudah dapat bekerja.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


Tentu saja, untuk ekspresi atau ekspresi simbolik, nama variabelnya
saja sudah cukup untuk memplotnya.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


Untuk gaya garis (line style), terdapat berbagai opsi yang tersedia.


* 
style="...". Pilih dari "-", "--", "-.", ".", ".-.", "-.-".

* 
color: Lihat di bawah untuk pilihan warna.

* 
thickness: Nilai bawaan (default) adalah 1.


Warna dapat dipilih sebagai salah satu warna bawaan (default), atau
sebagai warna RGB.


* 
0..15: indeks warna bawaan (default).

* 
konstanta warna: white, black, red, green, blue, cyan, olive,
* lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue,
* lightorange, yellow

* 
rgb(red,green,blue): parameter berupa bilangan riil dalam rentang
* [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


Berikut adalah tampilan warna-warna bawaan (predefined colors) dari
EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


Namun, Anda dapat menggunakan warna apa pun.


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


# Menggambar Beberapa Kurva pada bidang koordinat yang sama

Memplot lebih dari satu fungsi (beberapa fungsi sekaligus) ke dalam
satu jendela dapat dilakukan dengan berbagai cara. Salah satu
metodenya adalah menggunakan parameter &gt;add pada setiap pemanggilan
plot2d berikutnya setelah pemanggilan yang pertama. Kita telah
menggunakan fitur ini pada contoh-contoh di atas.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


Salah satu kegunaan &gt;add adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


Kita menambahkan titik potong dengan sebuah label (pada posisi "cl"
untuk center left / tengah kiri), lalu menyisipkan hasilnya ke dalam
notebook. Kita juga menambahkan judul pada plot tersebut.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Intersection Demo");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


Pada demonstrasi berikut, kita memplot fungsi {sinc}(x)=\sin(x)/x
beserta deret ekspansi Taylor ke-8 dan ke-16 dari fungsi tersebut.
Kita menghitung ekspansi ini menggunakan Maxima melalui ekspresi
simbolik.


Pemplotan ini dilakukan menggunakan perintah beberapa baris
(multi-line command) berikut dengan tiga kali pemanggilan plot2d().
Pemanggilan kedua dan ketiga memiliki bendera (flag) &gt;add, yang
membuat plot tersebut menggunakan rentang yang telah ditetapkan
sebelumnya.


Kita juga menambahkan kotak label yang menjelaskan fungsi-fungsi
tersebut.


\>$taylor(sin(x)/x,x,0,4)

\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


Pada contoh berikut, kita membangkitkan Polinomial Bernstein


\>plot2d("(1-x)^10",0,1); // plot first function

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


Metode kedua adalah menggunakan sepasang matriks dari nilai-x dan
matriks dari nilai-y yang memiliki ukuran yang sama.


Kita membangkitkan matriks nilai dengan satu Polinomial Bernstein di
setiap barisnya. Untuk ini, kita cukup menggunakan vektor kolom dari
i. Silakan lihat bagian pengantar tentang bahasa matriks untuk
mempelajari rincian selengkapnya.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n is row vector, k is column vector

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y is a matrix then

\>plot2d(x,y):


Perhatikan bahwa parameter warna (color) dapat berupa sebuah vektor.
Jika demikian, masing-masing warna akan digunakan untuk setiap baris
dari matriks tersebut.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


Metode lainnya adalah menggunakan vektor dari ekspresi (string). Anda
kemudian dapat menggunakan array warna, array gaya (style), dan array
ketebalan (thickness) dengan panjang yang sam


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vector of expressions


Kita dapat memperoleh vektor tersebut dari Maxima menggunakan
makelist() dan mxm2str().


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // make list


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // get a vector of strings from the symbolic vector


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // plot functions


Alternatif lainnya adalah menggunakan bahasa matriks dari Euler.


Jika suatu ekspresi menghasilkan matriks fungsi, dengan satu fungsi di
setiap barisnya, semua fungsi ini akan diplot ke dalam satu plot.


Untuk ini, gunakan vektor parameter dalam bentuk vektor kolom. Jika
array warna ditambahkan, warna tersebut akan digunakan untuk setiap
baris pada plot.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


Ekspresi dan fungsi satu baris (one-line functions) dapat membaca
variabel global.


Jika Anda tidak dapat menggunakan variabel global, Anda perlu
menggunakan fungsi dengan parameter tambahan, lalu meneruskan
parameter ini sebagai parameter titik koma (semicolon parameter).


Berhati-hatilah untuk meletakkan semua parameter terdistribusi
tersebut di bagian paling akhir dari perintah plot2d. Pada contoh ini,
kita meneruskan a=5 ke fungsi f, yang kita plot dari rentang -10
sampai 10.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


Sebagai alternatif, gunakan koleksi (collection) yang berisi nama
fungsi beserta seluruh parameter tambahannya. Daftar khusus ini
disebut sebagai call collections, dan ini merupakan cara yang disukai
untuk meneruskan argumen ke suatu fungsi yang dirinya sendiri
diteruskan sebagai argumen ke fungsi lain.


Pada contoh berikut, kita menggunakan perulangan (loop) untuk memplot
beberapa fungsi sekaligus (silakan lihat tutorial mengenai pemrograman
untuk pembahasan tentang perulangan for).


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


Kita dapat mencapai hasil yang sama dengan cara berikut menggunakan
bahasa matriks dari EMT. Setiap baris dari matriks f(x,a) mewakili
satu fungsi. Selain itu, kita dapat mengatur warna untuk setiap baris
dari matriks tersebut. Klik dua kali pada fungsi getspectral() untuk
melihat penjelasannya.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


## Label Teks

Hiasan sederhana dapat berupa


* 
sebuah judul dengan title="..."

* 
label sumbu x dan y dengan xl="...", yl="..."


* 
label teks lainnya dengan label("...",x,y)


Perintah label akan memplot teks ke dalam plot yang aktif pada
koordinat plot (x,y). Perintah ini dapat menerima argumen posisi
(positional argument).


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


Selain itu, terdapat pula fungsi labelbox(), yang dapat menampilkan
fungsi beserta teks penjelasannya. Fungsi ini menerima vektor dari
string dan warna, dengan satu item untuk setiap fungsi.


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


Secara bawaan (default), kotak label ditempatkan dengan patokan
(anchored) di sudut kanan atas, tetapi bendera &gt;left akan
menempatkannya di sudut kiri atas. Anda dapat memindahkannya ke lokasi
mana pun yang Anda inginkan. Posisi patokan tersebut adalah sudut
kanan atas kotak, dan angka-angkanya merupakan pecahan dari ukuran
jendela grafik. Lebar kotak akan menyesuaikan secara otomatis.


Untuk plot titik (point plots), kotak label juga dapat digunakan.
Tambahkan parameter &gt;points, atau vektor bendera (vector of flags),
satu untuk setiap label.


Pada contoh berikut, hanya terdapat satu fungsi. Oleh karena itu, kita
dapat menggunakan string alih-alih vektor string. Kita mengatur warna
teks menjadi hitam untuk contoh ini.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


Gaya plot seperti ini juga tersedia pada statplot(). Seperti halnya
pada plot2d(), warna dapat diatur untuk setiap baris dari plot
tersebut. Terdapat lebih banyak plot khusus yang dirancang untuk
keperluan statistik (silakan lihat tutorial mengenai statistik).


\>statplot(1:10,random(2,10),color=[red,blue]):


Fitur yang serupa adalah fungsi textbox().


Secara bawaan (default), lebarnya adalah lebar maksimal dari
baris-baris teks tersebut. Namun, ukurannya juga dapat diatur sendiri
oleh pengguna.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


Label teks, judul, kotak label, dan teks lainnya dapat memuat string
Unicode (silakan lihat sintaks EMT untuk mempelajari lebih lanjut
tentang string Unicode).


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


Label pada sumbu-x dan sumbu-y dapat dibuat vertikal, demikian pula
dengan sumbunya.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


Anda juga dapat memplot formula LaTeX jika telah menginstal sistem
LaTeX. Disarankan menggunakan MiKTeX. Jalur (path) ke berkas biner
"latex" dan "dvipng" harus berada di system path, atau Anda perlu
mengatur LaTeX melalui menu opsi.


Perhatikan bahwa pemrosesan (parsing) LaTeX memerlukan waktu yang
relatif lambat. Jika Anda ingin menggunakan LaTeX pada plot animasi,
sebaiknya panggil fungsi latex() sekali sebelum perulangan (loop) dan
gunakan hasilnya (berupa gambar dalam matriks RGB).


Pada plot berikut, kita menggunakan LaTeX untuk label sumbu x dan y,
sebuah label teks, kotak label, serta judul dari plot tersebut.


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Function $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


Sering kali, kita menginginkan skala jarak yang tidak seragam
(non-conformal spacing) beserta label teks pada sumbu-x. Kita dapat
menggunakan xaxis() dan yaxis() seperti yang akan ditunjukkan
kemudian.


Cara termudah adalah dengan membuat plot kosong berbingkai menggunakan
grid=4, lalu menambahkan kisi-kisi (grids) menggunakan ygrid() dan
xgrid(). Pada contoh berikut, kita menggunakan tiga string LaTeX untuk
label pada sumbu-x dengan xtick().


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


Tentu saja, fungsi juga dapat digunakan.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
Parameter "map" membantu penggunaan fungsi untuk vektor. Untuk plot
ini, hal tersebut sebenarnya tidak wajib. Namun, untuk
mendemonstrasikan bahwa vektorisasi sangat berguna, kita menambahkan
beberapa titik kunci (key points) pada plot di x=-1, x=0, dan x=1.


Pada plot berikut, kita juga memasukkan beberapa kode LaTeX. Kita
menggunakannya untuk dua label dan sebuah kotak teks. Tentu saja, Anda
hanya dapat menggunakan LaTeX jika sistem LaTeX telah terinstal dengan
benar.


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


Grafik tersebut memperlihatkan kurva dari fungsi sepotong-sepotong
f(x) pada interval x dari -1 hingga 1. Untuk nilai x kurang dari atau
sama dengan 0, grafik mengikuti kurva parabola f(x) = x^2 yang
melengkung turun menuju titik asal (0,0). Sedangkan untuk nilai x
lebih dari 0, grafik dilanjutkan oleh kurva kubik f(x) = x^3 yang
bergerak naik hingga mencapai titik (1,1). Pada grafik juga ditandai
tiga titik kunci menggunakan penanda persegi kecil pada koordinat
(-1,1), (0,0), dan (1,1), serta dilengkapi kotak teks berisi rumus
f(x) beserta label persamaan di masing-masing cabang kurvanya.


## Interaksi Pengguna

Saat memplot suatu fungsi atau ekspresi, parameter &gt;user memungkinkan
pengguna untuk memperbesar/memperkecil (zoom) dan menggeser (shift)
plot menggunakan tombol panah pada papan ketik (cursor keys) atau
tetikus (mouse). Pengguna dapat


* 
memperbesar/memperkecil (zoom) dengan tombol + atau -

* 
menggeser plot dengan tombol panah (cursor keys)

* 
memilih jendela plot dengan tetikus (mouse)

* 
mengembalikan tampilan awal (reset view) dengan tombol spasi (space)

* 
keluar dengan tombol Enter (return)


Tombol spasi akan mengembalikan plot ke jendela plot semula.


Saat memplot data, bendera &gt;user hanya akan menunggu penekanan tombol
(key stroke).


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):


Grafik fungsi kubik polinomial f(x) = x^3 - x tersebut menampilkan
kurva simetris terhadap titik asal (0,0) yang memotong sumbu-x di tiga
titik, yaitu x = -1, x = 0, dan x = 1. Kurva ini memiliki titik balik
maksimum lokal di sekitar x = -0,58 dengan nilai y = 0,38, serta titik
balik minimum lokal di sekitar x = 0,58 dengan nilai y = -0,38. Dalam
interval rentang sumbu-x dari -2 hingga 2, kurva tampak bergerak naik
dari nilai negatif menuju takhingga positif seiring bertambahnya nilai
x. Judul "Press any key!" di atas plot menandakan grafik ini dipanggil
menggunakan parameter interaktif &gt;user pada perintah plot2d di Euler
Math Toolbox


\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- or cursor keys (return to exit)"):


Berikut ini mendemonstrasikan cara interaksi pengguna tingkat lanjut
(silakan lihat tutorial tentang pemrograman untuk detailnya).


Fungsi bawaan mousedrag() menunggu peristiwa (event) dari tetikus atau
papan ketik. Perintah ini melaporkan saat tetikus ditekan (mouse
down), digerakkan (mouse moved), atau dilepas (mouse up), serta
penekanan tombol papan ketik. Fungsi dragpoints() memanfaatkan fitur
ini, sehingga pengguna dapat menggeser (drag) titik mana pun pada
plot.


Kita memerlukan fungsi plot terlebih dahulu. Sebagai contoh, kita
melakukan interpolasi pada 5 titik menggunakan polinomial. Fungsi
tersebut harus memplot ke dalam area plot yang tetap.


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Drag one point, or press space or return!");
    endfunction
</pre>
Perhatikan parameter titik koma pada plot2d (d dan xp), yang
diteruskan ke evaluasi fungsi interp(). Tanpa ini, kita harus menulis
fungsi plotinterp() terlebih dahulu yang mengakses nilai-nilai
tersebut secara global.


Sekarang kita membangkitkan beberapa nilai acak, dan membiarkan
pengguna menggeser (drag) titik-titik tersebut.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


Terdapat juga sebuah fungsi yang memplot fungsi lain bergantung pada
vektor parameter, dan memungkinkan pengguna untuk menyesuaikan
parameter-parameter tersebut.


Pertama, kita memerlukan fungsi plotnya terlebih dahulu.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);


Kemudian kita memerlukan nama-nama untuk parameter, nilai awal, dan
matriks berukuran n x 2 untuk rentang nilai (ranges), serta baris
judul (heading line) sebagai opsi tambahan.


Terdapat penggeser interaktif (interactive sliders) yang dapat
digunakan oleh pengguna untuk mengatur nilai. Fungsi dragvalues()
menyediakan fitur ini.


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Drag these values:",hcolor=black):


Nilai yang digeser (dragged values) juga dapat dibatasi agar berupa
bilangan bulat (integers). Sebagai contoh, kita menulis sebuah fungsi
plot yang memplot polinomial Taylor berderajat $n$ untuk fungsi
kosinus.


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Sekarang kita mengizinkan derajat $n$ untuk bervariasi dari 0 hingga
20 dalam 20 tahapan (stops). Hasil dari dragvalues() digunakan untuk
memplot sketsa dengan nilai $n$ tersebut, lalu memasukkan plotnya ke
dalam notebook.


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>      heading="Drag the value:"); ...  
\>   plotf(nd):


Berikut ini adalah demonstrasi sederhana dari fungsi tersebut.
Pengguna dapat menggambar di atas jendela plot, meninggalkan jejak
berupa titik-titik.


\>function dragtest ...


      plot2d(none,r=1,title="Drag with the mouse, or press any key!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


## Gaya Plot 2D

Secara bawaan (default), EMT menghitung tanda centang sumbu (axis
ticks) secara otomatis dan menambahkan label pada setiap tanda centang
tersebut. Hal ini dapat diubah menggunakan parameter grid. Gaya bawaan
dari sumbu dan label juga dapat dimodifikasi. Selain itu, label dan
judul dapat ditambahkan secara manual. Untuk mengembalikan ke gaya
bawaan, gunakan reset().


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // no grid, frame or axis

\> figure(2); plot2d("x^3-x",grid=1); ... // x-y-axis

\> figure(3); plot2d("x^3-x",grid=2); ... // default ticks

\> figure(4); plot2d("x^3-x",grid=3); ... // x-y- axis with labels inside

\> figure(5); plot2d("x^3-x",grid=4); ... // no ticks, only labels

\> figure(6); plot2d("x^3-x",grid=5); ... // default, but no margin

\> figure(7); plot2d("x^3-x",grid=6); ... // axes only

\> figure(8); plot2d("x^3-x",grid=7); ... // axes only, ticks at axis

\> figure(9); plot2d("x^3-x",grid=8); ... // axes only, finer ticks at axis

\> figure(10); plot2d("x^3-x",grid=9); ... // default, small ticks inside

\> figure(11); plot2d("x^3-x",grid=10); ...// no ticks, axes only

\> figure(0):


Parameter &lt;frame mematikan bingkai (frame), dan framecolor=blue
mengatur warna bingkai menjadi biru.


Jika Anda ingin menentukan tanda centang sumbu (ticks) sendiri, Anda
dapat menggunakan style=0, lalu menambahkan semua elemen secara manual
kemudian.


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // plot

\>frame; xgrid([-1,0,1]); ygrid(0): // add frame and grid


Untuk judul plot dan label pada sumbu-sumbu, silakan lihat contoh
berikut.


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // set the text color to black

\>title(latex("y=e^x")); // title above the plot

\>xlabel(latex("x")); // "x" for x-axis

\>ylabel(latex("y"),\>vertical); // vertical "y" for y-axis

\>label(latex("(0,1)"),0,1,color=blue): // label a point


Sumbu dapat digambar secara terpisah dengan xaxis() dan yaxis().


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


Teks pada plot dapat diatur menggunakan label(). Pada contoh berikut,
"lc" berarti lower center (tengah bawah). Parameter ini menentukan
posisi label relatif terhadap koordinat plot.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // compute point of minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // add a label there


Terdapat juga kotak teks (text boxes).


\>plot2d(&f(x),-1,1,-2,2); // function

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // derivative

\>labelbox(["f","f'"],["-","--"],[black,red]): // label box

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


Untuk kontrol yang lebih penuh, sumbu-x dan sumbu-y dapat dibuat
secara manual.


Perintah fullwindow() memperluas jendela plot karena kita tidak lagi
memerlukan ruang untuk label di luar jendela plot. Gunakan
shrinkwindow() atau reset() untuk mengembalikan ke pengaturan bawaan
(default).


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


Berikut adalah contoh lain yang menggunakan string Unicode dan
sumbu-sumbu di luar area plot.


\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


# Memplot Data 2D

Jika x dan y adalah vektor data, data ini akan digunakan sebagai
koordinat x dan y dari suatu kurva. Dalam hal ini, nilai a, b, c, dan
d, atau jari-jari r dapat ditentukan, atau jendela plot akan
menyesuaikan secara otomatis dengan data tersebut. Sebagai alternatif,
bendera &gt;square dapat diatur untuk mempertahankan rasio aspek persegi
(square aspect ratio).


Memplot suatu ekspresi sebenarnya hanyalah bentuk singkat dari memplot
data. Untuk memplot data, Anda memerlukan satu atau beberapa baris
nilai-x, dan satu atau beberapa baris nilai-y. Dari rentang dan
nilai-x tersebut, fungsi plot2d akan menghitung data yang akan diplot,
secara bawaan (default) dengan evaluasi adaptif dari fungsi tersebut.
Untuk plot berupa titik-titik gunakan &gt;points, sedangkan untuk
gabungan garis dan titik gunakan &gt;addpoints.


Namun, Anda juga dapat memasukkan data secara langsung.


* 
Gunakan vektor baris untuk x dan y bagi satu fungsi.

* 
Matriks untuk x dan y diplot baris demi baris.


Berikut adalah contoh dengan satu baris untuk x dan y.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


Data juga dapat diplot sebagai titik-titik. Gunakan points=true untuk
fitur ini. Plot ini bekerja seperti poligon, tetapi hanya menggambar
titik-titik sudutnya.


-


style="...": Pilih dari "[]", "&lt;&gt;", "o", ".", "..", "+",  "*", "[]#",
"&lt;&gt;#", "o#", " ..#", "#", "|".


Untuk memplot himpunan titik, gunakan &gt;points. Jika warna berupa
vektor warna, setiap titik akan mendapatkan warna yang berbeda. Untuk
matriks koordinat dan vektor kolom, warna berlaku untuk baris-baris
matriks tersebut.


Parameter &gt;addpoints menambahkan titik pada segmen garis untuk plot
data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // lines

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // add points

\>p=polyfit(xdata,ydata,1); // get regression line

\>plot2d("polyval(p,x)",\>add,color=red): // add plot of line


# Menggambar Daerah Yang Dibatasi Kurva

Plot data sebenarnya adalah poligon. Kita juga dapat memplot kurva
atau kurva yang terisi (filled curves).


* 
filled=true mengisi warna pada bagian dalam plot.

* 
style="...": Pilih dari "#", "/", "\", "\/\".

* 
fillcolor: Lihat keterangan di atas untuk warna-warna yang tersedia.


Warna isian (fill color) ditentukan oleh argumen fillcolor, dan opsi
&lt;outline mencegah penarikan garis batas untuk semua gaya kecuali gaya
bawaan (default).


\>t=linspace(0,2pi,1000); // parameter for curve

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) and y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // plot curve

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // fill curve

\>figure(0):


Pada contoh-contoh berikut, kita memplot elips terisi (filled ellipse)
dan dua heksagon terisi (filled hexagons) menggunakan kurva tertutup
dengan 6 titik yang memiliki gaya isian (fill style) berbeda.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


Contoh lainnya adalah heptagon (segi tujuh), yang kita buat dengan 7
titik pada lingkaran satuan.


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


Berikut ini adalah himpunan nilai maksimum dari empat kondisi linear
yang kurang dari atau sama dengan 3. Ini dinyatakan sebagai A[k] x v
&lt;= 3 untuk semua baris dari A. Untuk mendapatkan sudut-sudut yang rapi
dan halus, kita menggunakan nilai n yang relatif besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


Poin utama dari bahasa matriks adalah kemudahannya dalam membuat tabel
fungsi secara langsung.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);


Sekarang kita memiliki vektor nilai x dan y. Fungsi plot2d() dapat
memplot nilai-nilai ini sebagai kurva yang menghubungkan titik-titik
tersebut. Plotnya dapat diisi warna (filled). Dalam hal ini, pengisian
warna menghasilkan hasil yang bagus karena menggunakan aturan
pembungkusan (winding rule).


\>plot2d(x,y,<grid,<frame,\>filled):


Vektor interval diplot terhadap nilai-x sebagai daerah yang terisi
(filled region) di antara nilai batas bawah dan batas atas dari
interval tersebut.


Hal ini dapat berguna untuk memplot kesalahan (error) dari suatu
perhitungan, namun dapat juga digunakan untuk memplot kesalahan
statistik (statistical errors).


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


Jika x adalah vektor yang terurut dan y adalah vektor interval, maka
plot2d akan memplot rentang terisi (filled ranges) dari
interval-interval tersebut pada bidang koordinat. Gaya isian (fill
styles) yang digunakan sama dengan gaya pada poligon.


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


Daerah nilai (regions of values) untuk fungsi tertentu juga dapat
diisi warna. Untuk melakukan hal ini, level harus berupa matriks 2 x
n. Baris pertama berisi batas-batas bawah (lower bounds) dan baris
kedua berisi batas-batas atas (upper bounds).


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


Kita juga dapat mengisi warna pada rentang nilai seperti


\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


# Grafik Fungsi Parametrik

Nilai-x tidak harus terurut. Pasangan (x,y) secara sederhana
menggambarkan suatu kurva. Jika x terurut, maka kurva tersebut
merupakan grafik dari suatu fungsi.Pada contoh berikut, kita memplot
spiral


Kita harus menggunakan sangat banyak titik untuk tampilan yang halus,
atau menggunakan fungsi adaptive() untuk mengevaluasi ekspresi
tersebut (lihat fungsi adaptive() untuk rincian lebih lanjut).


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


Sebagai alternatif, kita dapat menggunakan dua ekspresi untuk memplot
kurva. Contoh berikut memplot kurva yang sama seperti di atas.


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


Pada contoh berikutnya, kita memplot kurva


dengan


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


# Menggambar Grafik Bilangan Kompleks

Larik (array) dari bilangan kompleks juga dapat diplot. Titik-titik
kisi (grid points) kemudian akan dihubungkan. Jika jumlah garis kisi
ditentukan (atau berupa vektor 1 x 2 dari garis kisi) dalam argumen
cgrid, hanya garis-garis kisi tersebut yang akan terlihat.


Matriks bilangan kompleks secara otomatis akan diplot sebagai kisi
pada bidang kompleks.


Pada contoh berikut, kita memplot bayangan dari lingkaran satuan di
bawah fungsi eksponensial. Parameter cgrid menyembunyikan beberapa
kurva kisi tersebut.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):


Grafik tersebut menampilkan pemetaan bidang kompleks dari kisi polar
pada piringan satuan di bawah fungsi eksponensial w = e^z. Garis-garis
lingkaran konsentris dan garis radial dari lingkaran asal terpetakan
menjadi kisi kurva ortogonal berbentuk bundar yang meregang asimetris.
Kerapatan garis kisi yang lebih tinggi terlihat di sebelah kiri
sekitar titik (1,0) dan meluas semakin renggang ke arah kanan.
Tampilan kisi kompleks ini dibuat menggunakan perintah plot2d(exp(z),
cgrid=[40,10]) pada Euler Math Toolbox dengan pengaturan rasio aspek
1.25.


\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


Vektor bilangan kompleks secara otomatis diplot sebagai kurva pada
bidang kompleks dengan bagian real dan bagian imajiner.


Pada contoh ini, kita memplot lingkaran satuan dengan


\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


# Plot Statistik

Terdapat banyak fungsi yang dikhususkan untuk plot statistik. Salah
satu plot yang paling sering digunakan adalah plot kolom (column
plot).


Jumlah kumulatif (cumulative sum) dari nilai-nilai berdistribusi
normal (0,1) menghasilkan jalan acak (random walk).


\>plot2d(cumsum(randnormal(1,1000))):


Menggunakan dua baris akan menampilkan jalan acak (walk) dalam dua
dimensi.


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):

\>columnsplot(cumsum(random(10)),style="/",color=blue):


Fitur ini juga dapat menampilkan string sebagai label.


\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):

\>plot2d(normal(1,1000),\>distribution,style="O"):

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


Untuk memplot distribusi statistik eksperimental, Anda dapat
menggunakan distribution=n bersama dengan plot2d.


\>w=randexponential(1,1000); // exponential distribution

\>plot2d(w,\>distribution): // or distribution=n with n intervals


Atau Anda dapat menghitung distribusi dari data tersebut dan memplot
hasilnya menggunakan &gt;bar pada plot3d, atau dengan plot kolom (column
plot).


\>w=normal(1000); // 0-1-normal distribution

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // interval bounds v

\>plot2d(x,y,\>bar):


Fungsi statplot() mengatur gaya (style) menggunakan string sederhana.


\>statplot(1:10,cumsum(random(10)),"b"):

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


Selain itu, data dapat diplot sebagai batang (bars). Dalam hal ini,
nilai x harus terurut dan memiliki panjang satu elemen lebih banyak
daripada y. Batang-batang tersebut akan membentang dari x[i] hingga
x[i+1] dengan nilai y[i]. Jika x memiliki ukuran yang sama dengan y,
nilainya akan diperpanjang satu elemen mengikuti jarak (spacing)
terakhir.


Gaya isian (fill styles) dapat digunakan persis seperti di atas.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


Data untuk plot batang (bar=1) dan histogram (histogram=1) dapat
diberikan secara eksplisit melalui xv dan yv, atau dapat dihitung dari
distribusi eksperimental dalam xv menggunakan &gt;distribution (atau
distribution=n). Histogram dari nilai-nilai xv akan dihitung secara
otomatis dengan &gt;histogram. Jika &gt;even ditentukan, nilai xv akan
dihitung dalam rentang interval bilangan bulat.


\>plot2d(normal(10000),distribution=50):

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):

\>columnsplot(m,k):

\>plot2d(random(600)\*6,histogram=6):


Untuk distribusi, terdapat parameter distribution=n yang menghitung
nilai secara otomatis dan menampilkan distribusi relatif dengan n
sub-interval.


\>plot2d(normal(1,1000),distribution=10,style="\\/"):


Dengan parameter even=true, perhitungan ini akan menggunakan interval
bilangan bulat.


\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


Catatan: Terdapat banyak plot statistik yang mungkin berguna. Anda
dapat melihat tutorial mengenai statistik untuk informasi lebih
lanjut.


\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


Terdapat juga banyak plot khusus untuk statistik. Boxplot menampilkan
kuartil-kuartil dari distribusi ini beserta pencilan (outliers)-nya.
Berdasarkan definisinya, pencilan dalam boxplot adalah data yang
melebihi 1,5 kali jangkauan 50% data bagian tengah (interquartile
range) dari plot tersebut.


\>M=normal(5,1000); boxplot(quartiles(M)):


# Fungsi Implisit

Plot impulsif (implicit plots) menampilkan garis-garis kontur (level
lines) yang menyelesaikan persamaan f(x,y)=level, di mana level dapat
berupa nilai tunggal atau sebuah vektor nilai. Jika level="auto", akan
terdapat nc garis kontur yang tersebar merata antara nilai minimum dan
maksimum fungsi. Warna yang lebih gelap atau lebih terang dapat
ditambahkan dengan &gt;hue untuk menunjukkan nilai fungsi. Untuk fungsi
implisit, xv harus berupa fungsi atau ekspresi dari parameter x dan y,
atau sebagai alternatif, xv dapat berupa matriks nilai.


Euler dapat menandai garis-garis kontur tersebut


dari fungsi apa pun.


Untuk menggambar himpunan f(x,y)=c untuk satu atau lebih konstanta c,
Anda dapat menggunakan plot2d() dengan plot implisitnya pada bidang
datar. Parameter untuk c adalah level=c, di mana c dapat berupa vektor
garis-garis kontur. Selain itu, skema warna dapat digambar pada latar
belakang untuk menunjukkan nilai fungsi pada setiap titik dalam plot.
Parameter n menentukan tingkat kehalusan (fineness) dari plot
tersebut.


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=0): // Solutions of f(x,y)=0

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // nice

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // nicer


Hal ini berlaku juga untuk plot data. Namun, Anda harus menentukan
rentang (ranges) untuk label sumbunya.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


Sebagai alternatif, kita juga dapat mengisi himpunan


dengan rentang tingkat (level range).


Memungkinkan juga untuk mengisi daerah nilai bagi fungsi tertentu.
Untuk melakukan hal ini, level harus berupa matriks berukuran 2 x n.
Baris pertama merupakan batas-batas bawah dan baris kedua berisi
batas-batas atas.


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


Plot implisit juga dapat menampilkan rentang tingkat (ranges of
levels). Untuk itu, level harus berupa matriks berukuran 2 x n dari
interval-interval tingkat, di mana baris pertama berisi awal interval
dan baris kedua berisi akhir dari setiap interval. Sebagai alternatif,
vektor baris sederhana dapat digunakan untuk level, dan parameter dl
akan memperluas nilai-nilai tingkat tersebut menjadi bentuk interval.


\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


Selain itu, kita juga dapat menandai suatu daerah (region)


Hal ini dilakukan dengan menambahkan level yang terdiri dari dua
baris.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


Kita dapat menentukan tingkat tertentu. Sebagai contoh, kita dapat
memplot solusi dari persamaan seperti


\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):

\>function starplot1 (v, style="/", color=green, lab=none) ...  
\>  
<pre class="udf">      if !holding() then clg; endif;
      w=window(); window(0,0,1024,1024);
      h=holding(1);
      r=max(abs(v))*1.2;
      setplot(-r,r,-r,r);
      n=cols(v); t=linspace(0,2pi,n);
      v=v|v[1]; c=v*cos(t); s=v*sin(t);
      cl=barcolor(color); st=barstyle(style);
      loop 1 to n
        polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
        if lab!=none then
          rlab=v[#]+r*0.1;
          {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
          ctext(""+lab[#],col,row-textheight()/2);
        endif;
      end;
      barcolor(cl); barstyle(st);
      holding(h);
      window(w);
    endfunction
</pre>
Tidak ada kisi (grid) atau tanda centang sumbu (axis ticks) di sini.
Selain itu, kita menggunakan jendela penuh (full window) untuk plot
tersebut.


Kita memanggil reset sebelum menguji plot ini untuk mengembalikan
pengaturan bawaan grafik (graphics defaults). Hal ini tidak diperlukan
jika Anda yakin bahwa plot Anda sudah bekerja dengan benar.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


Terkadang, Anda mungkin ingin memplot sesuatu yang hampir bisa
dilakukan oleh plot2d, namun memiliki sedikit keterbatasan.


Pada fungsi berikut, kita membuat plot impuls logaritmik (logarithmic
impulse plot). plot2d dapat membuat plot logaritmik, tetapi tidak
untuk batang impuls (impulse bars).


\>function logimpulseplot1 (x,y) ...


      {x0,y0}=makeimpulse(x,log(y)/log(10));
      plot2d(x0,y0,>bar,grid=0);
      h=holding(1);
      frame();
      xgrid(ticks(x));
      p=plot();
      for i=-10 to 10;
        if i<=p[4] and i>=p[3] then
           ygrid(i,yt="10^"+i);
        endif;
      end;
      holding(h);
    endfunction
</pre>
Mari kita mengujinya dengan nilai-nilai yang berdistribusi
eksponensial.


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


Mari kita buat animasi kurva 2D menggunakan plot langsung (direct
plots). Perintah plot(x,y) cukup memplot sebuah kurva ke dalam jendela
plot. setplot(a,b,c,d) mengatur jendela ini.


Fungsi wait(0) memaksa plot untuk langsung muncul pada jendela grafik.
Jika tidak, proses penggambaran ulang (redraw) hanya akan terjadi pada
interval waktu yang jarang.


\>function animliss (n,m) ...


    t=linspace(0,2pi,500);
    f=0;
    c=framecolor(0);
    l=linewidth(2);
    setplot(-1,1,-1,1);
    repeat
      clg;
      plot(sin(n*t),cos(m*t+f));
      wait(0);
      if testkey() then break; endif;
      f=f+0.02;
    end;
    framecolor(c);
    linewidth(l);
    endfunction
</pre>
Tekan tombol apa saja untuk menghentikan animasi ini.


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


# Plot Logaritmik

EMT menggunakan parameter logplot untuk skala logaritmik.


Plot logaritmik dapat diplot baik menggunakan skala logaritmik pada
sumbu y dengan logplot=1, menggunakan skala logaritmik pada sumbu x
dan y sekaligus dengan logplot=2, atau hanya pada sumbu x dengan
logplot=3.


 - logplot=1: y-logarithmic  
 - logplot=2: x-y-logarithmic  
 - logplot=3: x-logarithmic  

\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):

\>plot2d("exp(x+sin(x))",0,100,logplot=1):

\>plot2d("exp(x+sin(x))",10,100,logplot=2):

\>plot2d("gamma(x)",1,10,logplot=1):

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


Hal ini juga berlaku untuk plot data.


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):

\> 


# Rujukan Lengkap Fungsi plot2d() 

Fungsi plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n,  ..


  logplot, grid, frame, framecolor, square, color, thickness, style,
..


  auto, add, user, delta, points, addpoints, pointstyle, bar,
histogram,  ..


  distribution, even, steps, own, adaptive, hue, level, contour,  ..


  nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor,
..


  contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..


  cgrid, vertical, smaller, dl, niveau, levels)


 Fungsi plot serbaguna untuk grafik pada bidang datar (plot 2D).  

Fungsi ini dapat membuat plot dari fungsi satu variabel, plot data,
kurva pada bidang datar, plot batang, kisi bilangan kompleks, serta
plot implisit dari fungsi dua variabel.


 Parameter  

x,y       : persamaan, fungsi, atau vektor data


a,b,c,d   : Plot area (default a=-2,b=2)


r         : jika r diatur, maka a=cx-r, b=cx+r, c=cy-r, d=cy+r


 dapat             berupa vektor [rx,ry] atau vektor
[rx1,rx2,ry1,ry2].


xmin,xmax : rentang parameter untuk kurva


auto      : Menentukan rentang-y secara otomatis (bawaan)


square    : jika benar, coba pertahankan rentang x-y berbentuk persegi


n         : jumlah interval (bawaan adalah adaptif)


grid      : 0 = tanpa kisi dan label


           1 = hanya sumbu  
            2 = kisi normal (lihat di bawah untuk jumlah garis kisi)  

           3 = sumbu di dalam  

           4 = tanpa kisi  

           5 = kisi penuh termasuk batas tepi (margin)  

           6 = tanda centang pada bingkai  

           7 = hanya sumbu  

           8 = hanya sumbu, tanda centang sekunder (sub-ticks)  



frame     : 0 = tanpa bingkai


framecolor: warna bingkai dan kisi


margin    : angka antara 0 dan 0.4 untuk batas tepi di sekitar plot


color     : Warna kurva. Jika berupa vektor warna, warna tersebut akan
digunakan untuk setiap baris matriks plot. Dalam kasus plot titik,
warna harus berupa vektor kolom. Jika vektor baris atau matriks warna
lengkap digunakan untuk plot titik, warna tersebut akan digunakan
untuk setiap titik data.


thickness : ketebalan garis untuk kurva


            Nilai ini bisa lebih kecil dari 1 untuk garis yang sangat  

tipis.


style     : Gaya plot untuk garis, penanda (markers), dan isian
(fills).


           Untuk titik, gunakan  
            "[]", "&lt;&gt;", ".", "..", "...",  
            "*", "+", "|", "-", "o"  
            "[]#", "&lt;&gt;#", "o#" (bentuk terisi)  
            "[]w", "&lt;&gt;w", "ow" (tidak transparan)  
            Untuk garis, gunakan  
            "-", "--", "-.", ".", ".-.", "-.-", "-&gt;"  
            Untuk poligon terisi atau plot batang, gunakan  
            "#", "#O", "O", "/", "\", "\/",  
            "+", "|", "-", "t"  



points    : plot titik tunggal, bukan segmen garis


addpoints : jika benar, menggambar segmen garis dan titik


add       : menambahkan plot ke plot yang sudah ada


user      : mengaktifkan interaksi pengguna untuk fungsi


delta     : ukuran langkah untuk interaksi pengguna


bar       : plot batang (x adalah batas interval, y adalah nilai
interval)


histogram : menggambar frekuensi x dalam n sub-interval


distribution=n : menggambar distribusi x dengan n sub-interval


even      : menggunakan nilai bulat untuk histogram otomatis


steps     : menggambar fungsi sebagai fungsi tangga (steps=1,2)


adaptive  : menggunakan plot adaptif (n adalah jumlah langkah minimal)


level     : menggambar garis kontur (level lines) dari fungsi implisit
dua variabel


outline   : menggambar batas rentang tingkat/kontur


Jika nilai level berupa matriks 2xn, rentang level akan digambar
dengan warna menggunakan gaya isian (fill style) yang diberikan. Jika
outline bernilai benar (true), batas akan digambar dengan warna
kontur. Menggunakan fitur ini, wilayah f(x,y) di antara batas-batas
dapat ditandai.


hue       : menambahkan warna rona (hue) ke plot level untuk
menunjukkan             nilai fungsi


contour   : Use level plot with automatic levels


nc        : Gunakan plot level dengan level otomatis


title     : judul plot (default "")


xl, yl    : label untuk sumbu x dan sumbu y


smaller   : jika &gt;0, akan ada lebih banyak ruang di sebelah kiri untuk
label.


vertical  :


  Menyalakan atau mematikan label vertikal. Ini mengubah variabel
global verticallabels secara lokal untuk satu plot. Nilai 1 hanya
mengatur teks vertikal, nilai 2 menggunakan label numerik vertikal
pada sumbu y.


filled    : mengisi area plot kurva


fillcolor : warna isian untuk batang dan kurva terisi


outline   : batas untuk poligon terisi


logplot   : mengatur plot logaritmik


            1 = logplot in y,


            2 = logplot in xy,


            3 = logplot in x


own       :


  Sebuah string yang mengarah ke rutinitas plot sendiri. Dengan &gt;user,
Anda mendapatkan interaksi pengguna yang sama seperti pada plot2d.
Rentang nilai akan diatur sebelum setiap pemanggilan ke fungsi Anda.


maps      : pemetaan ekspresi (0 lebih cepat), fungsi selalu
dipetakan.


contourcolor : warna garis kontur


contourwidth : lebar garis kontur


clipping  : mengaktifkan/mematikan pemotongan grafik (clipping,
bawaannya adalah benar/true)


title     :


  Ini dapat digunakan untuk mendeskripsikan plot. Judul akan muncul di
atas plot. Selain itu, label untuk sumbu x dan y dapat ditambahkan
dengan xl="string" atau yl="string". Label lainnya dapat ditambahkan
dengan fungsi label() atau labelbox(). Judul dapat berupa string
Unicode atau gambar dari formula LaTeX.


cgrid     :


  Menentukan jumlah garis kisi untuk plot kisi kompleks. Seharusnya
berupa pembagi dari ukuran matriks dikurangi 1 (jumlah sub-interval).
cgrid dapat berupa vektor [cx,cy].


Gambaran Umum


Fungsi ini dapat menggambar plot untuk


* 
ekspresi,

* 
kumpulan pemanggilan (call collections), atau fungsi satu variabel,

* 
kurva parametrik,

* 
data x terhadap data y,

* 
fungsi implisit,

* 
plot batang,

* 
kisi kompleks,

* 
poligon.


Jika fungsi atau ekspresi untuk xv diberikan, plot2d() akan menghitung
nilai dalam rentang yang diberikan menggunakan fungsi atau ekspresi
tersebut. Ekspresi harus berupa ekspresi dalam variabel x. Rentang
harus didefinisikan dalam parameter a dan b, kecuali jika rentang
bawaan [-2,2] yang akan digunakan. Rentang y akan dihitung secara
otomatis, kecuali jika c dan d ditentukan, atau jari-jari r, yang
menghasilkan rentang [-r,r] untuk x dan y. Untuk plot fungsi, plot2d
akan menggunakan evaluasi adaptif dari fungsi tersebut secara bawaan.
Untuk mempercepat penggambaran plot pada fungsi yang rumit, matikan
fitur ini dengan &lt;adaptive, dan secara opsional kurangi jumlah
interval n. Selain itu, plot2d() secara bawaan akan menggunakan
pemetaan (mapping). Artinya, fungsi ini akan menghitung elemen plot
demi elemen. Jika ekspresi atau fungsi Anda dapat menangani vektor x,
Anda dapat mematikannya dengan &lt;maps untuk evaluasi yang lebih cepat.


Perhatikan bahwa plot adaptif selalu dihitung elemen demi elemen. Jika
fungsi atau ekspresi untuk xv dan yv ditentukan, plot2d() akan
menggambar kurva dengan nilai xv sebagai koordinat-x dan nilai yv
sebagai koordinat-y. Dalam hal ini, rentang harus didefinisikan untuk
parameter menggunakan xmin, xmax. Ekspresi yang terdapat dalam string
harus selalu berupa ekspresi dalam variabel parameter x.


Contoh latihan soal


1. Menyelesaikan fungsi y = x^3 - 7x^2


\>function f(x) := x^3 - 7\*x^2

\>f(2)


    -20

\>&diff(x^3 - 7\*x^2, x)


    
                                    2
                                 3 x  - 14 x
    

\>&solve(x^3 - 7\*x^2 = 0, x)


    
                                [x = 0, x = 7]
    

\>plot2d("f", -3, 8, -50, 20, xl="x", yl="y", title="Grafik y = x^3 - 7x^2"):


Grafik fungsi kubik f(x) = x^3 - 7x^2 menunjukkan perilaku kurva yang
memiliki titik puncak lokal di (0,0) dan titik balik minimum lokal di
sekitar x = 4,67 dengan nilai y = -50,81. Kurva memotong sumbu-x pada
titik x = 0 dan x = 7, serta turun secara drastis menuju minus
takhingga untuk nilai x negatif dan naik secara signifikan menuju
takhingga seiring bertambahnya nilai x positif. Batas tampilan pada
variabel sumbu-x [-3, 8] dan sumbu-y [-50, 20] memperlihatkan
karakteristik utama fungsi ini secara jelas, mulai dari kurva naik,
belokan stasioner, hingga tren kenaikannya.


# TAMBAHAN MATERI

## Ekspor Grafik dan Pengaturan Resolusi (Export & Image Format)



Selain menampilkan grafik langsung di notebook menggunakan : atau
insimg(), perlu dicantumkan cara menyimpan dan mengekspor grafik ke
berkas eksternal dengan format dan ukuran spesifik:


  - writepng("filename.png", w, h): Menyimpan plot yang aktif ke dalam
berkas gambar format PNG dengan dimensi lebar ($w$) dan tinggi ($h$)
dalam piksel.


  - svgwrite("filename.svg", w, h): Menyimpan grafik dalam format
vektor SVG untuk kualitas cetak/dokumen yang sangat tajam.


  - Penyesuaian Ukuran Gambar (insimg(h, w)): Menjelaskan argumen
opsional insimg() untuk menentukan tinggi (baris teks) dan lebar
gambar yang disisipkan ke dalam notebook.


## Penanganan Titik Singularitas dan Diskontinuitas (Singularities &

Asymptotes)


Saat memplot fungsi yang memiliki titik tidak terdefinisi atau asimtot
tegak (seperti f(x) = 1/x atau f(x) - tan x):


  - Penggunaan nilai NAN: EMT secara otomatis menangani nilai tak
hingga/tidak terdefinisi dengan tidak menggambar titik tersebut.


  - Pengaturan Batas Sumbu $Y$ (c, d): Membatasi rentang nilai $y$
($c$ dan $d$) sangat krusial saat menggambarkan fungsi ber-asimtot
agar grafik tidak terdistorsi secara ekstrim.


  - Pemotongan Grafik (clipping=true): Menjelaskan bahwa parameter
clipping bawaannya aktif untuk mencegah garis kurva keluar dari kotak
bingkai plot.


## Plot Fungsi Tangga dan Diskrit



Fungsi tangga banyak digunakan dalam matematika diskrit, teori peluang
(fungsi distribusi kumulatif), dan kalkulus dasar:


  - steps=1: Menggambar fungsi tangga dengan perubahan nilai secara  

horizontal terlebih dahulu lalu vertikal.


  - steps=2: Menggambar fungsi tangga dengan perubahan vertikal di  

tengah interval.


  - Digunakan bersama parameter n untuk menentukan jumlah pembagian  

langkah tangga secara presisi.


## Bantuan Visual dan Elemen Tambahan



Untuk memperjelas analisis kurva matematika pada grafik 2D, terdapat
fungsi bantuan visual yang penting untuk dicantumkan:


  - gridstyle(...): Mengatur gaya garis kisi, warna kisi, warna
bingkai (framecolor), dan warna teks label sumbu secara keseluruhan
sebelum memanggil plot2d.


  - mark(x, y): Menandai titik tertentu pada koordinat (x,y) dengan
simbol penanda khusus saat grafik dalam mode hold on.


  - clg (Clear Graphics): Perintah untuk menghapus layar/jendela
grafik sebelum membuat plot baru secara manual.


\> 


