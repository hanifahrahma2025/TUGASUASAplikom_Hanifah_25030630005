# HANIFAH RAHMA SARI (25030630005)
# Menggambar Plot 3D dengan EMT

Ini adalah pengenalan plot 3D di Euler. Kita memerlukan plot 3D untuk
memvisualisasikan fungsi dengan dua variabel.


Euler menggambar fungsi-fungsi tersebut menggunakan algoritma
pengurutan (sorting algorithm) untuk menyembunyikan bagian-bagian yang
berada di latar belakang. Secara umum, Euler menggunakan proyeksi
sentral. Tampilan bawaannya (default) adalah dari kuadran positif x-y
menuju titik asal x=y=z=0, tetapi sudut (angle)=0° memperlihatkan
tampilan dari arah sumbu y. Sudut pandang dan ketinggian tampilan
dapat diubah.


Euler dapat memplot


* 
permukaan dengan pembayangan (shading) dan garis kontur (level
* lines) atau rentang kontur (level ranges),

* 
kumpulan titik (clouds of points),

* 
kurva parametrik,

* 
permukaan implisit.


Plot 3D dari suatu fungsi menggunakan plot3d. Cara termudah adalah
dengan memplot ekspresi dalam variabel x dan y. Parameter r mengatur
rentang plot di sekitar (0,0).


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):

\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


# Fungsi Dua Variabel

Untuk grafik suatu fungsi, gunakan:


- ekspresi sederhana dalam x dan y,


- nama fungsi dua variabel,


- atau matriks data.


Tampilan bawaannya (default) berupa kisi kawat (wire grid) terisi
dengan warna yang berbeda di kedua sisinya. Perlu dicatat bahwa jumlah
interval kisi bawaannya adalah 10, tetapi plot menggunakan jumlah
bawaan 40x40 persegi panjang untuk membentuk permukaan tersebut. Hal
ini dapat diubah.


* 
n=40, n=[40,40]: jumlah garis kisi di setiap arah

* 
grid=10, grid=[10,10]: jumlah garis kisi di setiap arah.


Kita menggunakan nilai bawaan n=40 dan grid=10.


\>plot3d("x^2+y^2"):


Interaksi pengguna dimungkinkan dengan parameter &gt;user. Pengguna dapat
menekan tombol-tombol berikut:


* 
kiri, kanan, atas, bawah: memutar sudut pandang

* 
+, -: memperbesar atau memperkecil (zoom in/out)

* 
a: menghasilkan anaglif (lihat di bawah)

* 
l: beralih menyalakan/mematikan sumber cahaya (lihat di bawah)

* 
spasi: mengembalikan ke setelan bawaan (default)

* 
return: mengakhiri interaksi


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Turn with the vector keys (press return to finish)"):


Rentang plot untuk fungsi dapat ditentukan dengan:


- a,b: rentang sumbu-x


- c,d: rentang sumbu-y


- r: persegi simetris di sekitar (0,0).


- n: jumlah sub-interval untuk plot.


Terdapat beberapa parameter untuk merentangkan (scale) fungsi atau
mengubah tampilan grafik:


- fscale: merentangkan nilai fungsi (bawaannya adalah &lt;fscale).


- scale: angka atau vektor 1x2 untuk merentangkan ke arah sumbu-x dan
sumbu-y.


- frame: jenis bingkai (bawaannya 1).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


Tampilan dapat diubah dengan berbagai cara:


- distance: jarak pandang ke plot.


- zoom: nilai perbesaran (zoom).


- angle: sudut terhadap sumbu-y negatif dalam radian.


- height: ketinggian tampilan dalam radian.


Nilai-nilai bawaan dapat diperiksa atau diubah menggunakan fungsi
view(). Fungsi ini mengembalikan parameter dalam urutan di atas.


\>view


    [5,  2.6,  2,  0.4]

Jarak yang lebih dekat membutuhkan nilai perbesaran (zoom) yang lebih
kecil. Efeknya lebih mirip dengan lensa sudut lebar (wide-angle lens).


Pada contoh berikut, angle=0 dan height=0 memperlihatkan pandangan
dari arah sumbu-y negatif. Label sumbu untuk y disembunyikan dalam
kasus


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


Plot selalu mengarah ke pusat kubus plot. Anda dapat memindahkan titik
pusat tersebut dengan parameter center.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...  
\>     center=[0.4,0,0],zoom=5):


Plot disesuaikan skalanya agar muat ke dalam kubus unit untuk
ditampilkan. Jadi, tidak perlu mengubah jarak (distance) atau
perbesaran (zoom) tergantung pada ukuran plot. Namun, label-labelnya
tetap mengacu pada ukuran yang sebenarnya.


Jika Anda mematikan fitur ini dengan scale=false, Anda perlu
memastikan agar plot tetap muat di dalam jendela plot dengan cara
mengubah jarak pandang atau perbesaran, serta memindahkan titik
pusatnya.


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...  
\>     center=[0,0,-2],frame=3):


Plot polar juga tersedia. Parameter polar=true akan menggambar plot
polar. Fungsi tersebut harus tetap berupa fungsi dari x dan y.
Parameter "fscale" merentangkan fungsi dengan skalanya sendiri. Jika
tidak, fungsi akan disesuaikan skalanya agar muat ke dalam kubus.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):

\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


Parameter rotate memutar fungsi dalam x di sekitar sumbu-x.


- rotate=1: Menggunakan sumbu-x


- rotate=2: Menggunakan sumbu-z


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):

\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):

\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


Berikut adalah plot dengan tiga fungsi.


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


# Plot Kontur

Untuk plot tersebut, Euler menambahkan garis kisi. Sebagai gantinya,
dimungkinkan untuk menggunakan garis level dan rona satu warna atau
rona warna spektral. Euler dapat menggambar ketinggian fungsi pada
plot dengan bayangan. Pada semua plot 3D, Euler dapat menghasilkan
anaglif merah/sian.


* 
&gt;hue: Mengaktifkan bayangan cahaya alih-alih garis kisi.

* 
&gt;contour: Membuat plot garis kontur otomatis pada grafik.

* 
level=... (atau level): Vektor nilai untuk garis kontur.


Nilai bawaannya adalah level="auto", yang menghitung beberapa garis
level secara otomatis. Seperti yang Anda lihat pada grafik,
level-level tersebut sebenarnya adalah rentang level.


Gaya bawaan dapat diubah. Untuk plot kontur berikut, kita menggunakan
kisi yang lebih halus dengan 100x100 titik, menskalakan fungsi dan
grafik, serta menggunakan sudut pandang yang berbeda.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):

\>plot3d("exp(x\*y)",angle=100°,\>contour,color=green):


Bayangan bawaan menggunakan warna abu-abu. Namun, rentang warna
spektral juga tersedia.


* 
&gt;spectral: Menggunakan skema spektral bawaan.

* 
color=...: Menggunakan warna khusus atau skema spektral.


Untuk plot berikut, kita menggunakan skema spektral bawaan dan
menambah jumlah titik untuk mendapatkan tampilan yang sangat halus.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


Alih-alih garis level otomatis, kita juga dapat menetapkan nilai garis
level tersebut. Hal ini akan menghasilkan garis level yang tipis
alih-alih rentang level.


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


Pada plot berikut, kita menggunakan dua pita level yang sangat lebar
dari -0,1 hingga 1, dan dari 0,9 hingga 1. Hal ini dimasukkan sebagai
matriks dengan batas-batas level sebagai kolomnya.


Selain itu, kita melapiskan kisi dengan 10 interval di setiap arah.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30°,grid=10,contourcolor=gray):


Pada contoh berikut, kita memplot himpunan di mana


Kita menggunakan satu garis tipis untuk garis level tersebut.


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


Dimungkinkan untuk menampilkan bidang kontur di bawah plot. Warna dan
jarak ke plot dapat ditentukan.


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


Berikut adalah beberapa gaya lainnya. Kita selalu menonaktifkan
bingkai, dan menggunakan berbagai skema warna untuk plot dan kisi.


\>figure(2,2); ...  
\>   expr="y^3-x^2"; ...  
\>   figure(1);  ...  
\>     plot3d(expr,<frame,\>cp,cpcolor=spectral); ...  
\>   figure(2);  ...  
\>     plot3d(expr,<frame,\>spectral,grid=10,cp=2); ...  
\>   figure(3);  ...  
\>     plot3d(expr,<frame,\>contour,color=gray,nc=5,cp=3,cpcolor=greenred); ...  
\>   figure(4);  ...  
\>     plot3d(expr,<frame,\>hue,grid=10,\>transparent,\>cp,cpcolor=gray); ...  
\>   figure(0):


Terdapat beberapa skema spektral lainnya, yang diberi nomor dari 1
hingga 9. Namun, Anda juga dapat menggunakan parameter color=value,
dengan ketentuan nilai value sebagai berikut:


* 
spectral: untuk rentang warna dari biru ke merah

* 
white: untuk rentang warna yang lebih pudar

* 
yellowblue,purplegreen,blueyellow,greenred

* 
blueyellow, greenpurple,yellowblue,redgreen


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


Sumber cahaya dapat diubah menggunakan tombol l dan tombol panah
(kursor) selama interaksi pengguna. Sumber cahaya ini juga dapat
diatur menggunakan parameter.


* 
light: arah datangnya cahaya

* 
amb: cahaya sekitar (ambient light) dengan nilai antara 0 dan 1


Perhatikan bahwa program ini tidak membedakan sisi-sisi plot. Tidak
ada bayangan jatuh (shadows). Untuk menghasilkan bayangan tersebut,
Anda memerlukan Povray.


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Press l and cursor keys (return to exit)"):


Parameter color mengubah warna permukaan. Warna garis level juga dapat
diubah.


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


Warna 0 menghasilkan efek pelangi khusus.


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


Permukaan tersebut juga dapat dibuat transparan.


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


# Plot Implisit

Terdapat juga plot implisit dalam tiga dimensi. Euler menghasilkan
irisan (cuts) melalui objek-objek tersebut. Fitur-fitur pada plot3d
mencakup plot implisit. Plot ini menampilkan himpunan nol (zero set)
dari suatu fungsi dalam tiga variabel.Solusi dari


dapat divisualisasikan dalam irisan-irisan yang sejajar dengan bidang
x-y, bidang x-z, dan bidang y-z.


* 
implicit=1: irisan yang sejajar dengan bidang y-z

* 
implicit=2: irisan yang sejajar dengan bidang x-z

* 
implicit=4: irisan yang sejajar dengan bidang x-y


Tambahkan nilai-nilai ini, jika Anda mau. Pada contoh berikut, kita
memplot


\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):

\>c=1; d=1;

\>plot3d("((x^2+y^2-c^2)^2+(z^2-1)^2)\*((y^2+z^2-c^2)^2+(x^2-1)^2)\*((z^2+x^2-c^2)^2+(y^2-1)^2)-d",r=2,<frame,\>implicit,\>user): 


\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


# Memplot Data 3D

Sama seperti plot2d, plot3d juga menerima data. Untuk objek 3D, Anda
perlu menyediakan matriks nilai x, y, dan z, atau tiga fungsi maupun
ekspresi fx(x,y), fy(x,y), fz(x,y).


Karena x, y, dan z berupa matriks, kita mengasumsikan bahwa (t,s)
berjalan melintasi suatu kisi persegi (square grid). Hasilnya, Anda
dapat memplot citra dari persegi panjang dalam ruang.


Anda dapat menggunakan bahasa matriks Euler untuk menghasilkan
koordinat-koordinat tersebut secara efektif.


Pada contoh berikut, kita menggunakan vektor baris dari nilai t dan
vektor kolom dari nilai s untuk memparameterisasi permukaan bola. Pada
gambar tersebut kita dapat menandai wilayah-wilayah tertentu, dalam
hal ini adalah wilayah kutub.


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90°-24°;90°-22°], ...  
\>   scale=1.4,height=50°):


Berikut adalah sebuah contoh, yang merupakan grafik dari suatu fungsi.


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


Namun, kita dapat membuat berbagai macam permukaan. Berikut adalah
permukaan yang sama dalam bentuk fungsi


\>plot3d(t\*s,t,s,angle=180°,grid=10):


Dengan sedikit upaya lebih, kita dapat menghasilkan berbagai macam
permukaan.


Pada contoh berikut, kita membuat tampilan berbayang (shaded view)
dari sebuah bola yang terdistorsi. Koordinat umum untuk bola tersebut
adalah


dengan


Kita mendistorsi koordinat ini dengan suatu faktor


\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


Tentu saja, awan titik (point cloud) juga dapat dibuat. Untuk memplot
data titik dalam ruang, kita memerlukan tiga vektor untuk koordinat
titik-titik tersebut.


Gaya tampilannya sama persis seperti pada plot2d dengan parameter
points=true.


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


Memplot kurva dalam 3D juga dapat dilakukan. Dalam hal ini, lebih
mudah untuk menghitung terlebih dahulu (precompute) titik-titik pada
kurva tersebut. Untuk kurva pada bidang, kita menggunakan urutan
koordinat dan parameter wire=true.


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):

\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):

\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


EMT juga dapat memplot dalam mode anaglif (anaglyph mode). Untuk
melihat plot semacam ini, Anda memerlukan kacamata merah/sian
(red/cyan).


\> plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30°):


Sering kali, skema warna spektral digunakan untuk plot. Hal ini
mempertegas ketinggian dari fungsi tersebut.


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


Euler juga dapat memplot permukaan terparameterisasi (parameterized
surfaces), ketika parameternya berupa nilai x, y, dan z dari suatu
citra kisi persegi panjang dalam ruang.


Untuk demo berikut, kita menyiapkan parameter u dan v, lalu
menghasilkan koordinat ruang dari kedua parameter tersebut.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


Berikut adalah contoh yang lebih rumit, yang tampak mengesankan jika
dilihat menggunakan kacamata merah/sian (red/cyan).


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>    z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


# Plot Statistik

Plot batang (bar plots) juga dapat dibuat. Untuk itu, kita harus
menyediakan


x: vektor baris dengan n+1 elemen


y: vektor kolom dengan n+1 elemen


z: matriks nilai berukuran n x n


z dapat berukuran lebih besar, tetapi hanya nilai berukuran n x n yang
akan digunakan.


Pada contoh tersebut, pertama-tama kita menghitung nilai-nilainya.
Kemudian kita menyesuaikan x dan y, sehingga vektor-vektor tersebut
berpusat pada nilai yang digunakan.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


Memisahkan plot suatu permukaan menjadi dua bagian atau lebih juga
dapat dilakukan.


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


Jika Anda memuat atau menghasilkan matriks data M dari sebuah berkas
(file) dan perlu memplotnya dalam 3D, Anda dapat menskalakan matriks
tersebut ke rentang [-1,1] menggunakan scale(M), atau menskalakannya
dengan parameter &gt;zscale. Cara ini dapat digabungkan dengan faktor
penskalaan individual yang diterapkan sebagai tambahan.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):

\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


# Permukaan Benda Putar

\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):

\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


Kita ingin memutar kurva hati mengelilingi sumbu y. Berikut adalah
ekspresi yang mendefinisikan kurva hati tersebut:


Selanjutnya kita menetapkan


\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


Hal ini memungkinkan kita untuk mendefinisikan fungsi numerik yang
mencari penyelesaian untuk r, jika nilai a diberikan. Dengan fungsi
tersebut, kita dapat memplot kurva hati yang diputar sebagai suatu
permukaan parametrik.


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):


Berikut adalah plot 3D dari gambar di atas yang diputar mengelilingi
sumbu z. Kita mendefinisikan fungsi yang mendeskripsikan objek
tersebut.


\>function f(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
     endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,100,60],\>anaglyph):


# Plot 3D Spesial

Fungsi plot3d sangat berguna, tetapi belum memenuhi semua kebutuhan.
Selain rutin-rutin yang lebih mendasar, Anda juga dapat membuat plot
berbingkai (framed plot) dari objek apa pun yang Anda inginkan.


Meskipun Euler bukan program pemodelan 3D khusus, Euler dapat
menggabungkan beberapa objek dasar. Kita akan mencoba
memvisualisasikan sebuah paraboloid beserta bidang singgungnya.


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
Sekarang fungsi framedplot() menyediakan bingkai-bingkai tersebut dan
mengatur sudut pandangnya.


\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


Dengan cara yang sama, Anda dapat memplot bidang kontur secara manual.
Perhatikan bahwa plot3d() mengatur jendela tampilan ke fullwindow()
secara bawaan (default), sedangkan plotcontourplane() mengasumsikan
pengaturan tersebut sudah aktif.


\>x=-1:0.02:1.1; y=x'; z=x^2-y^4;

\>function myplot (x,y,z) ...  
\>  
<pre class="udf">      zoom(2);
      wi=fullwindow();
      plotcontourplane(x,y,z,level="auto",<scale);
      plot3d(x,y,z,>hue,<scale,>add,color=white,level="thin");
      window(wi);
      reset();
    endfunction
</pre>
\>myplot(x,y,z):


# Animasi

Euler dapat menggunakan frame untuk melakukan prakomputasi animasi.


Salah satu fungsi yang memanfaatkan teknik ini adalah rotate. Fungsi
ini dapat mengubah sudut pandang dan menggambar ulang suatu plot 3D.
Fungsi ini memanggil addpage() untuk setiap plot baru, lalu pada
akhirnya menganimasikan plot-plot tersebut.


Silakan pelajari kode sumber dari rotate untuk melihat rincian lebih
lanjut.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


# Menggambar Povray

Dengan bantuan berkas Euler povray.e, Euler dapat menghasilkan berkas
POV-Ray. Hasilnya sangat indah untuk dilihat.


Anda perlu memasang POV-Ray (32-bit atau 64-bit) dari
  <a href="http://www.povray.org/, lalu menambahkan subdirektori bin milik POV-Ray ke dalam variabel lingkungan (environment path), atau menetapkan variabel defaultpovray dengan jalur (path) lengkap yang mengarah ke pvengine.exe.">http://www.povray.org/, lalu menambahkan subdirektori bin milik POV-Ray ke dalam variabel lingkungan (environment path), atau menetapkan variabel defaultpovray dengan jalur (path) lengkap yang mengarah ke pvengine.exe.</a>


Antarmuka POV-Ray pada Euler menghasilkan berkas POV-Ray di direktori
beranda (home directory) pengguna, lalu memanggil POV-Ray untuk
mengurai (parse) berkas-berkas tersebut. Nama berkas bawaannya
(default) adalah current.pov, dan direktori bawaannya adalah
eulerhome(), biasanya di c:\Users\Username\Euler. POV-Ray menghasilkan
berkas PNG yang dapat dimuat oleh Euler ke dalam buku catatan
(notebook). Untuk membersihkan berkas-berkas ini, gunakan povclear().


Fungsi pov3d memiliki konsep yang serupa dengan plot3d. Fungsi ini
dapat menghasilkan grafik dari fungsi f(x,y), atau suatu permukaan
dengan koordinat X,Y,Z dalam bentuk matriks, termasuk garis ketinggian
(level lines) opsional. Fungsi ini menjalankan raytracer secara
otomatis dan memuat adegan (scene) tersebut ke dalam buku catatan
Euler.


Selain pov3d(), terdapat banyak fungsi yang menghasilkan objek-objek
POV-Ray. Fungsi-fungsi ini mengembalikan string yang berisi kode
POV-Ray untuk objek tersebut. Untuk menggunakan fungsi-fungsi ini,
mulai berkas POV-Ray dengan povstart(). Kemudian gunakan writeln(...)
untuk menuliskan objek-objek ke dalam berkas adegan. Terakhir, akhiri
berkas dengan povend(). Secara bawaan, raytracer akan berjalan, dan
gambar PNG akan disisipkan ke dalam buku catatan Euler.


Fungsi-fungsi objek memiliki parameter bernama look, yang memerlukan
string berisi kode POV-Ray untuk tekstur dan penyelesaian akhir
(finish) objek. Fungsi povlook() dapat digunakan untuk menghasilkan
string ini. Fungsi tersebut memiliki parameter untuk warna,
transparansi, bayangan Phong (Phong Shading), dan sebagainya.


Perhatikan bahwa ruang POV-Ray memiliki sistem koordinat yang berbeda.
Antarmuka ini menerjemahkan semua koordinat ke dalam sistem POV-Ray.
Jadi, Anda dapat tetap berpikir dalam sistem koordinat Euler dengan
sumbu z mengarah vertikal ke atas, serta sumbu x,y,z mengikuti kaidah
tangan kanan.


Anda perlu memuat berkas povray.e terlebih dahulu.


\>load povray;


Pastikan direktori bin milik POV-Ray sudah terdaftar di dalam path.
Jika belum, ubah variabel berikut agar berisi jalur (path) menuju
berkas eksekusi POV-Ray.


\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Sebagai gambaran awal, kita akan memplot sebuah fungsi sederhana.
Perintah berikut akan menghasilkan berkas POV-Ray di direktori
pengguna Anda, lalu menjalankan POV-Ray untuk melakukan ray tracing
pada berkas tersebut.


Jika Anda menjalankan perintah berikut, antarmuka grafis (GUI) POV-Ray
akan terbuka, menjalankan berkas tersebut, dan menutup secara
otomatis. Demi alasan keamanan, Anda akan ditanya apakah Anda
mengizinkan berkas eksekusi (.exe) tersebut untuk berjalan. Anda dapat
menekan Cancel (Batal) untuk menghentikan pertanyaan serupa di
kemudian hari. Anda mungkin juga perlu menekan OK pada jendela POV-Ray
untuk menutup dialog awal (start-up dialog) POV-Ray.


\>plot3d("x^2+y^2",zoom=2):

\>pov3d("x^2+y^2",zoom=3);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

Kita dapat membuat fungsi tersebut menjadi transparan dan menambahkan
penyelesaian akhir (finish) yang lain. Kita juga dapat menambahkan
garis ketinggian (level lines) pada plot fungsi tersebut.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45°,\>anaglyph, ...  
\>     look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


Terkadang kita perlu mencegah penskalaan otomatis pada fungsi
tersebut, dan menskalakannya secara manual.


Kita memplot himpunan titik pada bidang kompleks, yang hasil kali
jaraknya ke 1 dan -1 sama dengan 1.


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...  
\>     <fscale,zoom=3.8);


    Command was not allowed!
    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    pov3d:
        if povray then povray(currentfile,w,h,w/h); endif;

# Memplot dengan Koordinat

Alih-alih menggunakan fungsi, kita dapat memplot menggunakan
koordinat. Seperti pada plot3d, kita memerlukan tiga matriks untuk
mendefinisikan objek tersebut.


Dalam contoh berikut, kita memutar sebuah fungsi mengelilingi sumbu z.


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);


    

In the following example, we plot a damped wave. We generate the wave with the matrix language of Euler.


We also show, how an additional object can be added to a pov3d scene. For the generation of objects, see the following
examples. Note that plot3d scales the plot, so that it fits into the unit cube.


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


With the advanced shading method of Povray, very few points can
produce very smooth surfaces. Only at the boundaries and in shadows
the trick might become obvious.


For this, we need to add normal vectors in each matrix point.


\>Z &= x^2\*y^3


    
                                                               2  3
                                                              x  y
    

The equation of the surface is [x,y,Z]. We compute the two derivatives
to x and y of this and take the cross product as the normal.


\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);


We define the normal as the cross product of these derivatives, and
define coordinate functions.


\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                                            3       2  2
                                                    [- 2 x y , - 3 x  y , 1]
    

We use only 25 points.


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10°, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


The following is the Trefoil knot done by A. Busser in Povray. There
is an improved version of this in the examples.


  <a href="Examples\Trefoil Knot.html">Trefoil Knot</a>  

For a good look with not too many points, we add normal vectors here.
We use Maxima to compute the normals for us. First, the three
functions for the coordinates as symbolic expressions.


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Then the two derivative vectors to x and y.


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);


Now the normal, which is the cross product of the two derivatives.


\>dn &= crossproduct(dx,dy);


We now evaluate all this numerically.


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';


The normal vectors are evaluations of the symbolic expressions dn[i]
for i=1,2,3. The syntax for this is &amp;"expression"(parameters). This is
an alternative to the method in the previous example, where we defined
symbolic expressions NX, NY, NZ first.


\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


We can also generate a grid in 3D.


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0°:30°:360°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


With povgrid(), curves are possible.


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


# Povray Objects

Above, we used pov3d to plot surfaces. The povray interface in Euler can also generate Povray objects. These objects are
stored as strings in Euler, and need to be written to a Povray file.


We start the output with povstart().


\>povstart(zoom=4);


First we define the three cylinders, and store them in strings in Euler.


The functions povx() etc. simply returns the vector [1,0,0], which could be used instead.


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
The strings contain Povray code, which we need not understand at that
point.


\>c2


    cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1
     texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; }  } 
     finish { ambient 0.2 } 
     }

As you see, we added texture to the objects in three different colors.


That is done by povlook(), which returns a string with the relevant
Povray code. We can use the default Euler colors, or define our own
color. We can also add transparency, or change the ambient light.


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

Now we define an intersection object, and write the result to the
file.


\>writeln(povintersection([c1,c2,c3]));


The intersection of three cylinders is hard to visualize, if you never
saw it before.


\>povend;


The following functions generate a fractal recursively.


The first function shows, how Euler handles simple Povray objects. The
function povbox() returns a string, containing the box coordinates,
the texture and the finish.


\>function onebox(x,y,z,d) := povbox([x,y,z],[x+d,y+d,z+d],povlook());

\>function fractal (x,y,z,h,n) ...  
\>  
<pre class="udf">     if n==1 then writeln(onebox(x,y,z,h));
     else
       h=h/3;
       fractal(x,y,z,h,n-1);
       fractal(x+2*h,y,z,h,n-1);
       fractal(x,y+2*h,z,h,n-1);
       fractal(x,y,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z,h,n-1);
       fractal(x+2*h,y,z+2*h,h,n-1);
       fractal(x,y+2*h,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z+2*h,h,n-1);
       fractal(x+h,y+h,z+h,h,n-1);
     endif;
    endfunction
</pre>
\>povstart(fade=10,<shadow);

\>fractal(-1,-1,-1,2,4);

\>povend();


Differences allow cutting off one object from another. Like
intersections, there are part of the CSG objects of Povray.


\>povstart(light=[5,-5,5],fade=10);


For this demonstration, we define an object in Povray, instead of
using a string in Euler. Definitions are written to the file
immediately.


A box coordinate of -1 just means [-1,-1,-1].


\>povdefine("mycube",povbox(-1,1));


We can use this object in povobject(), which returns a string as
usual.


\>c1=povobject("mycube",povlook(red));


We generate a second cube, and rotate and scale it a bit.


\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10°)+yrotate(10°), scale=1.2);


Then we take the difference of the two objects.


\>writeln(povdifference(c1,c2));


Now add three axes.


\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


# Implicit Functions

Povray can plot the set where f(x,y,z)=0, just like the implicit parameter in plot3d. The results looks much better,
however.


The syntax for the functions is a bit different. You cannot use the output of Maxima or Euler expressions.


\>povstart(angle=70°,height=50°,zoom=4);

\>c=0.1; d=0.1; ...  
\>   writeln(povsurface("(pow(pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d",povlook(red))); ...  
\>   povend();


    Error : Povray error!
    
    Error generated by error() command
    
    povray:
        error("Povray error!");
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>povstart(angle=25°,height=10°); 

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));

\>povend();


\>povstart(angle=70°,height=50°,zoom=4);


Create the implicit surface. Note the different syntax in the
expression.


\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


# Mesh Object

In this example, we show how to create a mesh object, and draw it with additional information.


We like to maximize xy under the condition x+y=1 and demonstrate the tangential touching of the level lines.


\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);


We cannot store the object in a string as before, since is too large. So we define the object in a Povray file using
#declare. The function povtriangle() does this automatically. It can accept normal vectors just like pov3d().


The following defines the mesh object, and writes it immediately into the file.


\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


Now we define two discs, which will be intersected with the surface.


\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);


Write the surface minus the two discs.


\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));


Write the two intersections.


\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));


Write a point at the maximum.


\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));


Add axes and finish.


\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


# Anaglyphs in Povray

To generate an anaglyph for a red/cyan glasses, Povray must run twice
from different camera positions. It generates two Povray files and two
PNG files, which are loaded with the function loadanaglyph().


Of course, you need red/cyan glasses to view the following examples
properly.


The function pov3d() has a simple switch to generate anaglyphs.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


If you create a scene with objects, you need to put the generation of
the scene into a function, and run it twice with different values for
the anaglyph parameter.


\>function myscene ...


      s=povsphere(povc,1);
      cl=povcylinder(-povz,povz,0.5);
      clx=povobject(cl,rotate=xrotate(90°));
      cly=povobject(cl,rotate=yrotate(90°));
      c=povbox([-1,-1,0],1);
      un=povunion([cl,clx,cly,c]);
      obj=povdifference(s,un,povlook(red));
      writeln(obj);
      writeAxes();
    endfunction
</pre>
The function povanaglyph() does all this. The parameters are like in
povstart() and povend() combined.


\>povanaglyph("myscene",zoom=4.5);


# Defining own Objects

The povray interface of Euler contains a lot of objects. But you are
not restricted to these. You can create own objects, which combine
other objects, or are completely new objects.


We demonstrate a torus. The Povray command for this is "torus". So we
return a string with this command and its parameters. Note that the
torus is always centered at the origin.


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
Here is our first torus.


\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

Let us use this object to create a second torus, translated and
rotated.


\>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

Now we place these objects into a scene. For the look, we use Phong
Shading.


\>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>  
 &gt;povend();  

calls the Povray program. However, in case of errors, it does not
display the error. You should therefore use


 &gt;povend(&lt;exit);  

if anything did not work. This will leave the Povray window open.


\>povend(h=320,w=480);


    Function povstart not found.
    Try list ... to find functions!
    Error in:
    povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); writeln(povobject(t1,povlook(green,phong=1))); writeln(povobj ...
                                                           ^

Here is a more elaborate example. We solve


and show the feasible points and the optimum in a 3D plot.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];


First, let us check, if this example has a solution at all.


\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Yes, it has.


Next we define two objects. The first is the plane


\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
Then we define the intersection of all half spaces and a cube.


\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
We can now plot the scene.


\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>  
The following is a circle around the optimum.


\>writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>     povlook(red,0.9)));


And an error in the direction of the optimum.


\>writeln(povarrow(x,c\*0.5,povlook(red)));


We add text to the screen. Text is just a 3D object. We need to place
and turn it according to our view.


\>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5°)); ...  
\>   povend();


# More Examples

You can find some more examples for Povray in Euler in the following
files.


  <a href="Examples/Dandelin Spheres.html">Examples/Dandelin Spheres</a>  

  <a href="Examples/Donat Math.html">Examples/Donat Math</a>  

  <a href="Examples/Trefoil Knot.html">Examples/Trefoil Knot</a>  

  <a href="Examples/Optimization by Affine Scaling.html">Examples/Optimization by Affine Scaling</a>  

*LATIHAN SOAL PLOT 3D


1. Buatlah plot 3D untuk fungsi gelombang teredam berikut pada domain




Tampilkan garis ketinggian (level lines) pada permukaan plot tersebut,
atur tingkat kehalusan kisi (grid) sebesar 40, dan berikan pewarnaan
berdasarkan ketinggian (&gt;hue).


\>plot3d("cos(x^2+y^2)\*exp(-0.2\*(x^2+y^2))", ...  
\>   -4, 4, -4, 4, grid=40, hue=1, level=1):


2. Suatu permukaan torus memiliki jari-jari utama R = 3 dan jari-jari
penampang lingkaran r=1 yang didefinisikan oleh persamaan parametrik:




dengan




dan 




Buatlah plot 3D dari torus tersebut menggunakan matriks koordinat X,
Y, dan Z.


\>u = linspace(0, 2\*pi, 60); ...  
\>   v = linspace(0, 2\*pi, 40)'; ...  
\>   X = (3 + cos(v)) \* cos(u); ...  
\>   Y = (3 + cos(v)) \* sin(u); ...  
\>   Z = sin(v) \* ones(size(u)); ...  
\>   plot3d(X, Y, Z, \>hue, scale=1, zoom=3):


3. Kurva parabola




diputar penuh 




mengelilingi sumbu z sehingga membentuk mangkuk paraboloid.
Visualisasikan permukaan benda putar tersebut menggunakan koordinat
silinder di EMT.


\>r = linspace(0, 2, 40); ...  
\>   theta = linspace(0, 2\*pi, 60)'; ...  
\>   X = r \* cos(theta); ...  
\>   Y = r \* sin(theta); ...  
\>   Z = (r^2) \* ones(size(theta)); ...  
\>   plot3d(X, Y, Z, \>hue, color=blue, zoom=3):


4. Visualisasikan permukaan paraboloid 




bersama bidang singgungnya di titik (1, 1, 2), yaitu z = 2x + 2y - 2,
dalam satu jendela tampilan berbingkai (framed plot) pada domain 


\>plot3d("x^2+y^2", -2, 2, -2, 2, zmin=-2, zmax=8, ...  
\>   color=cyan, angle=40°, height=25°); ...  
\>  
    pplot3d("2*x+2*y-2", -2, 2, -2, 2, color=red, add=1, frame=0):

5. Buatlah plot 3D untuk fungsi gelombang sinus melingkar:




pada domain




Gunakan tingkat kehalusan kisi grid=50, aktifkan pewarnaan ketinggian
(hue=1), dan tampilkan proyeksi bidang kontur di bagian dasar plot
(contour=1).


\>plot3d("sin(sqrt(x^2+y^2))/(sqrt(x^2+y^2)+0.1)", ...  
\>   -10, 10, -10, 10, grid=50, hue=1, contour=1, zoom=3):


