# Hanifah Rahma Sari (25030630005)
# Visualisasi dan Perhitungan Geometri dengan EMT

Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan
perhitungan geometri, baik secara numerik maupun analitik (seperti
biasanya tentunya, menggunakan Maxima). Fungsi-fungsi untuk
visualisasi dan perhitungan geometeri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum
menggunakan fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:


  defaultd:=textheight()*1.5: nilai asli untuk parameter d  
  setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang koordinat  
  setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas sumbu-x dan y adalah -r sd r  
  plotPoint (P, "P"): menggambar titik P dan diberi label "P"  
  plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label "AB" sejauh d  
  plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d  
  plotCircle (c,"c",v,d): Menggambar lingkaran c dan diberi label "c"  
  plotLabel (label, P, V, d): menuliskan label pada posisi P  

Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):


  turn(v, phi): memutar vektor v sejauh phi  
  turnLeft(v):   memutar vektor v ke kiri  
  turnRight(v):  memutar vektor v ke kanan  
  normalize(v): normal vektor v  
  crossProduct(v, w): hasil kali silang vektorv dan w.  
  lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sdh. ax+by=c.  
  lineWithDirection(A,v): garis melalui A searah vektor v  
  getLineDirection(g): vektor arah (gradien) garis g  
  getNormal(g): vektor normal (tegak lurus) garis g  
  getPointOnLine(g):  titik pada garis g  
  perpendicular(A, g):  garis melalui A tegak lurus garis g  
  parallel (A, g):  garis melalui A sejajar garis g  
  lineIntersection(g, h):  titik potong garis g dan h  
  projectToLine(A, g):   proyeksi titik A pada garis g  
  distance(A, B):  jarak titik A dan B  
  distanceSquared(A, B):  kuadrat jarak A dan B  
  quadrance(A, B): kuadrat jarak A dan B  
  areaTriangle(A, B, C):  luas segitiga ABC  
  computeAngle(A, B, C):   besar sudut &lt;ABC  
  angleBisector(A, B, C): garis bagi sudut &lt;ABC  
  circleWithCenter (A, r): lingkaran dengan pusat A dan jari-jari r  
  getCircleCenter(c):  pusat lingkaran c  
  getCircleRadius(c):  jari-jari lingkaran c  
  circleThrough(A,B,C):  lingkaran melalui A, B, C  
  middlePerpendicular(A, B): titik tengah AB  
  lineCircleIntersections(g, c): titik potong garis g dan lingkran c  
  circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan c2  
  planeThrough(A, B, C):  bidang melalui titik A, B, C  

Fungsi-fungsi Khusus Untuk Geometri Simbolik:


  getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y  
  getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan y dengan titik A pada  
  sisi positif (kanan/atas) garis  
  quad(A,B): kuadrat jarak AB  
  spread(a,b,c): Spread segitiga dengan panjang sisi-sisi a,b,c, yakni sin(alpha)^2 dengan  
  alpha sudut yang menghadap sisi a.  
  crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga dengan panjang sisi a, b, c.  
  triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang memebntuk suatu segitiga  
  doublespread(sa): Spread sudut rangkap Spread 2*phi, dengan sa=sin(phi)^2 spread a.  

## Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah menentukan rentang sumbu-sumbu
koordinat. Semua objek geometri akan digambar pada satu bidang koordinat, sampai didefinisikan
bidang koordinat yang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); 


    Function setPlotRange not found.
    Try list ... to find functions!
    Error in:
    setPlotRange(-0.5,2.5,-0.5,2.5);  ...
                                   ^

Sekarang tentukan tiga titik dan gambarkan (plot) titik-titik
tersebut.


\>A=[1,0]; plotPoint(A,"A"); 


    Function plotPoint not found.
    Try list ... to find functions!
    Error in:
    A=[1,0]; plotPoint(A,"A");  ...
                             ^

\>B=[0,1]; plotPoint(B,"B");


    Function plotPoint not found.
    Try list ... to find functions!
    Error in:
    B=[0,1]; plotPoint(B,"B"); ...
                             ^

\>C=[2,2]; plotPoint(C,"C");


    Function plotPoint not found.
    Try list ... to find functions!
    Error in:
    C=[2,2]; plotPoint(C,"C"); ...
                             ^

Kemudian tiga ruas garis (segmen).


\>plotSegment(A,B,"c"); // c=AB


    Function plotSegment not found.
    Try list ... to find functions!
    Error in:
    plotSegment(A,B,"c"); // c=AB ...
                        ^

\>plotSegment(B,C,"a"); // a=BC


    Function plotSegment not found.
    Try list ... to find functions!
    Error in:
    plotSegment(B,C,"a"); // a=BC ...
                        ^

\>plotSegment(A,C,"b"); // b=AC


    Function plotSegment not found.
    Try list ... to find functions!
    Error in:
    plotSegment(A,C,"b"); // b=AC ...
                        ^

Fungsi-fungsi geometri mencakup fungsi untuk membuat garis dan
lingkaran. Format untuk garis adalah [a,b,c], yang merepresentasikan
garis dengan persamaan ax+by=c..


\>lineThrough(B,C) // garis yang melalui B dan C


    Function lineThrough not found.
    Try list ... to find functions!
    Error in:
    lineThrough(B,C) // garis yang melalui B dan C ...
                    ^

Hitung garis tegak lurus yang melalui A pada (garis) BC.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


    Function lineThrough not found.
    Try list ... to find functions!
    Error in:
    h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC ...
                                      ^

Dan titik potongnya dengan BC.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Gambarkan.


\>plotPoint(D,value=1); // koordinat D ditampilkan


    Variable or function D not found.
    Error in:
    plotPoint(D,value=1); // koordinat D ditampilkan ...
               ^

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


    Variable or function D not found.
    Error in:
    aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil p ...
                              ^

Hitung luas ABC:


\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    Variable D not found!
    Error in:
    norm(A-D)*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C) ...
            ^

Bandingkan dengan rumus determinan.


\>areaTriangle(A,B,C) // hitung luas segitiga langusng dengan fungsi


    Function areaTriangle not found.
    Try list ... to find functions!
    Error in:
    areaTriangle(A,B,C) // hitung luas segitiga langusng dengan fu ...
                       ^

Cara lain menghitung luas segitigas ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

The angle at C.


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Sekarang lingkaran luar segitiga tersebut.


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.


\>O, R


    [1.16667,  1.16667]
    1.17851130198

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat lingkaran dalam adalah
titik potong garis-garis bagi sudut.


\>l=angleBisector(A,C,B); // garis bagi <ACB

\>g=angleBisector(C,A,B); // garis bagi <CAB

\>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut


    [0.86038,  0.86038]

Tambahkan semuanya ke dalam plot.


\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"); // gambar titik potongnya

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


## Latihan

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi
segitiga ABC.


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung
tersebut. Merupakan segitiga apakah itu?


3. Hitung luas segitiga tersebut.


4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik
pusat lingkaran dalam.


5. Gambar jari-jari lingkaran dalam.


6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC.
Adakah hubungan antara luas kedua lingkaran tersebut dengan luas
segitiga ABC?


# Contoh 2: Geometri Smbolik

Kita dapat menghitung geometri secara eksak dan simbolik menggunakan
Maxima.


Berkas geometry.e menyediakan fungsi-fungsi yang sama (dan bahkan
lebih banyak lagi) di dalam Maxima. Namun, sekarang kita dapat
menggunakan komputasi simbolik.


\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi-fungsi untuk garis dan lingkaran bekerja persis seperti fungsi
pada Euler, tetapi menyediakan komputasi simbolik.


\>c &= lineThrough(B,C) // c=BC


    
                                 [- 1, 2, 2]
    

Kita dapat memperoleh persamaan garis dengan mudah.


\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c

\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)

\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)

\>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC


    
                                  [2, 1, 2]
    

\>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h


    
                                     2  6
                                    [-, -]
                                     5  5
    

\>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC

\>$distance(A,Q) // jarak AQ

\>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C

\>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari

\>$computeAngle(A,C,B) // nilai <ACB

\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB

\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut

\>P() // hasilnya sama dengan perhitungan sebelumnya


    [0.86038,  0.86038]

## Perpotongan Garis dan Lingkaran

Tentu saja, kita juga dapat memotongkan garis dengan lingkaran, serta
lingkaran dengan lingkaran.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);


Perpotongan antara sebuah garis dengan lingkaran menghasilkan dua buah
titik serta jumlah titik potongnya.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


The same in Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


Akan ditunjukkan bahwa sudut-sudut yang menghadap bsuusr yang sama adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


2. Gambar lingkaran dengan pusat B melalui A.


3. Tarik garis melallui kedua titik potong kedua lingkaran tersebut. Garis ini merupakan
garis sumbu (melalui titik tengah dan tegak lurus) AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


Berikutnya, kita melakukan hal yang sama di Maxima menggunakan
koordinat umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Persamaan untuk titik-titik potong tersebut cukup rumit. Namun, kita
dapat menyederhanakannya jika kita menyelesaikannya terhadap variabel
y.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


Ini memang sama dengan garis sumbu (garis tegak lurus tengah), yang
dihitung dengan cara yang sama sekali berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)

\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


Perhatikan hasil kali gradien garis g dan h adalah:


Artinya kedua garis tegak lurus.


# Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a,
b dan c adalah:


atau bisa ditulis dalam bentuk lain:


Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y),
b=AC, c=AB. Luas segitiga ABC adalah


Nilai y didapat dengan menyelesaikan sistem persamaan:


\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):

\>&assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                                      []
    

Extract the solution y.


\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ysol &amp;= y with sol[2][2]; $'y=sqrt(factor(ysol^2)) ...
                            ^

Kita mendapatkan rumus Heron.


\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)

\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


Of course, each rectangular triangle is a well known case.


\>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    6

Dan jelas juga bahwa ini merupakan segitiga dengan luas maksimum yang
memiliki panjang dua sisi 3 dan 4.


\>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga sengan panjang sisi 3, 4, x (1<= x <=7)


The general case works too.


\>$solve(diff(H(a,b,c)^2,c)=0,c)


Sekarang mari kita cari himpunan semua titik yang memenuhi b + c = d
untuk suatu konstanta d. Sudah umum diketahui bahwa himpunan titik ini
membentuk sebuah elips.


\>s1 &= subst(d-c,b,sol[2]); $s1


Dan membuat fungsi berikut.


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


Sekarang kita dapat menggambar himpunan titik tersebut. Sisi 


b bervariasi dari 


 hingga   

. Sudah umum diketahui bahwa kita akan memperoleh sebuah elips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


    Function fx not found.
    Try list ... to find functions!
    Error in expression: fx(3,x,5)
    adaptiveeval:
        sx=f$(t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n;args());

Kita dapat memeriksa persamaan umum untuk elips ini., i.e.


dimana (xm,ym) adalah pusatnya, dan $u$ serta $v$ adalah setengah
sumbu-sumbunya (sumbu semi-mayor dan semi-minor).


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


Kita melihat bahwa tinggi dan dengan demikian luas segitiga adalah
maksimal untuk x=0. Jadi, luas segitiga dengan a+b+c=d adalah maksimal
jika segitiga tersebut sama sisi. Kita ingin menurunkan hal ini secara
analitis.


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


Kita mendapatkan beberapa nilai minimum, yang merujuk pada segitiga
dengan salah satu sisinya bernilai 0, serta solusi 


\>$solve(eqns,[a,b])


Terdapat juga metode Lagrange, yang memaksimumkan 


 terhadap kendala a + b + c = d.  

\>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...  
\>      diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    Maxima said:
    diff: second argument must be a variable; found [1,0,4]
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... la,    diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la]) ...
                                                         ^

We can make a plot of the situation 


First set the points in Maxima.


\>A &= at([x,y],sol[2]); $A


    Maxima said:
    part: invalid index of list or matrix.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    A &amp;= at([x,y],sol[2]); $A ...
                         ^

\>B &= [0,0]; $B, C &= [a,0]; $C


Then set the plot range, and plot the points.


\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...  
\>   plotPoint(mxmeval("A"),"A"):


    Variable a1 not found!
    Use global variables or parameters for string evaluation.
    Error in Evaluate, superfluous characters found.
    Try "trace errors" to inspect local variables after errors.
    mxmeval:
        return evaluate(mxm(s));
    Error in:
    ... otPoint(mxmeval("C"),"C"); plotPoint(mxmeval("A"),"A"): ...
                                                         ^

Plot the segments.


\>plotSegment(mxmeval("A"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


    Variable a1 not found!
    Use global variables or parameters for string evaluation.
    Error in Evaluate, superfluous characters found.
    Try "trace errors" to inspect local variables after errors.
    mxmeval:
        return evaluate(mxm(s));
    Error in:
    plotSegment(mxmeval("A"),mxmeval("C")); plotSegment(mxmeval("B ...
                            ^

Compute the middle perpendicular in Maxima.


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);


And the center of the circumference.


\>U &= lineIntersection(h,g);


We get the formula for the radius of the circumcircle.


\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


Let us add this to the plot.


\>plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


    Variable a2 not found!
    Use global variables or parameters for string evaluation.
    Error in ^
    Error in expression: [a/2,(a2^2+a1^2-a*a1)/(2*a2)]
    Error in:
    plotPoint(U()); plotCircle(circleWithCenter(mxmeval("U"),mxmev ...
                 ^

Using geometry, we derive the simple formula


for the radius. We can check, if this is really true with Maxima.
Maxima will factor this only if we square it.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


# Contoh 4: Garis Euler dan Parabola

Garis Euler adalah garis yang ditentukan dari sembarang segitiga yang
tidak sama sisi. Garis ini merupakan garis pusat segitiga yang
melewati beberapa titik penting pada segitiga tersebut, termasuk titik
tinggi (orthocenter), titik pusat lingkaran luar (circumcenter), titik
berat (centroid), titik Exeter, serta titik pusat lingkaran sembilan
titik (nine-point circle) dari segitiga tersebut.


Sebagai demonstrasi, kita akan menghitung dan memplot garis Euler
dalam sebuah segitiga.


Pertama, kita mendefinisikan titik-titik sudut segitiga tersebut di
dalam Euler. Kita menggunakan definisi yang terlihat dalam ekspresi
simbolik.


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk memplot objek-objek geometris, kita menyiapkan area plot, lalu
menambahkan titik-titik ke dalamnya. Semua plot objek geometris
ditambahkan ke dalam plot yang sedang aktif saat ini.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga dapat menambahkan sisi-sisi segitiga tersebut.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


Berikut adalah luas segitiga tersebut, menggunakan rumus determinan.
Tentu saja, kita harus mengambil nilai mutlak dari hasil ini.


\>$areaTriangle(A,B,C)


We can compute the coefficients of the side c.


\>c &= lineThrough(A,B)


    
                                           [- 1, 3, - 2]
    

Dan juga mendapatkan rumus untuk garis ini.


\>$getLineEquation(c,x,y)


Untuk bentuk Hesse (Hesse form), kita perlu menentukan sebuah titik
sedemikian rupa sehingga titik tersebut berada di sisi positif dari
bentuk Hesse. Memasukkan titik tersebut akan menghasilkan jarak
positif terhadap garis.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


Now we compute the circumcircle of ABC.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)

\>O &= getCircleCenter(LL); $O


Plot lingkaran beserta titik pusatnya. Cu dan U bersifat simbolik.
Kita mengevaluasi ekspresi-ekspresi ini untuk Euler.


\>plotCircle(LL()); plotPoint(O(),"O"):


Kita dapat menghitung perpotongan garis-garis tinggi pada ABC (titik
tinggi) secara numerik dengan perintah berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


Sekarang kita dapat menghitung garis Euler dari segitiga tersebut.


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


Tambahkan pada gambar.


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


Titik berat seharusnya berada pada garis ini.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]

\>plotPoint(M(),"M"): // titik berat


Teori menyatakan kepada kita bahwa 




Kita perlu menyederhanakannya dengan menggunakan radcan untuk mencapai
hasil ini.


\>$distance(M,H)/distance(M,O)|radcan


Fungsi-fungsi tersebut juga mencakup fungsi untuk sudut.


\>$computeAngle(A,C,B), degprint(%())


    60°15'18.43''

Persamaan untuk titik pusat lingkaran dalam (incircle) tidak terlalu
sederhana.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


Mari kita hitung juga ekspresi untuk jari-jari lingkaran dalam.


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r

\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Mari kita tambahkan ini ke dalam plot.


\>color(5); plotCircle(LD()):


## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang berjarak sama ke titik C
dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


Persamaan tersebut dapat digambar menjadi satu dengan gambar sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


Ini seharusnya merupakan suatu fungsi, tetapi penyelesai (solver)
bawaan Maxima hanya dapat menemukan solusinya jika kita mengkuadratkan
persamaan tersebut. Akibatnya, kita mendapatkan sebuah solusi palsu.


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, 
                                  y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

Solusi pertama adalah 


maxima: akar[1]


Menambahkan solusi pertama ke dalam plot menunjukkan bahwa itulah
lintasan yang memang sedang kita cari. Teori menyatakan kepada kita
bahwa bentuk tersebut adalah sebuah parabola yang dirotasi.


\>plot2d(&rhs(akar[1]),add=1):

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas

\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C

\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 

\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jatak T ke AB


Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik T yang lain dan
ulangi perhitungan-perhitungan di atas untuk menunjukkan bahwa hasilnya juga sama.


# Contoh 5: Trigonometri Rasional

Ini terinspirasi oleh ceramah N.J. Wildberger. Dalam bukunya "Divine
Proportions", Wildberger mengusulkan untuk menggantikan konsep klasik
mengenai jarak dan sudut dengan kuadrans (quadrance) dan sebaran
(spread). Dengan menggunakan kedua konsep ini, kita memang dapat
menghindari fungsi trigonometri dalam banyak contoh, serta tetap
berada dalam ranah "rasional".


Berikut ini, saya akan memperkenalkan konsep-konsep tersebut dan
menyelesaikan beberapa soal. Saya menggunakan komputasi simbolik
Maxima di sini, yang menyembunyikan keunggulan utama dari trigonometri
rasional, yaitu bahwa perhitungannya dapat dilakukan hanya dengan
kertas dan pensil. Anda dipersilakan untuk memeriksa hasilnya tanpa
menggunakan komputer.


Intinya adalah komputasi rasional simbolik sering kali menghasilkan
hasil yang sederhana. Sebaliknya, trigonometri klasik menghasilkan
bentuk trigonometri yang rumit, yang hanya dapat dievaluasi menjadi
hampiran numerik.


\>load geometry;


Sebagai pengantar awal, kita menggunakan segitiga siku-siku dengan
perbandingan Mesir yang terkenal, yaitu 3, 4, dan 5. Perintah-perintah
berikut adalah perintah Euler untuk memplot geometri bidang yang
terdapat dalam berkas Euler "geometry.e".


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


Tentu saja,


di mana wa adalah sudut di A. Cara biasa untuk menghitung sudut ini
adalah dengan mengambil invers dari fungsi sinus. Hasilnya adalah
nilai sudut yang sulit dicerna (undigestible), yang hanya dapat
dicetak secara hampiran.


\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Trigonometri rasional mencoba menghindari hal ini.


Konsep pertama dalam trigonometri rasional adalah kuadrans
(quadrance), yang menggantikan konsep jarak. Sebenarnya, kuadrans
hanyalah jarak yang dikuadratkan. Berikut ini, a, b, dan c menyatakan
kuadrans dari sisi-sisinya.


Dengan demikian, teorema Pythagoras cukup menjadi a + b = c.


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                   25 = 25
    

Konsep kedua dalam trigonometri rasional adalah sebaran (spread).
Sebaran mengukur bukaan di antara garis-garis. Nilainya adalah 0 jika
garis-garis tersebut sejajar, dan 1 jika garis-garis tersebut saling
tegak lurus. Sebaran merupakan kuadrat dari sinus sudut di antara
kedua garis tersebut.


Sebaran dari garis AB dan AC pada gambar di atas didefinisikan sebagai


di mana a dan c adalah kuadrans dari sebarang segitiga siku-siku
dengan salah satu titik sudutnya berada di A.


\>sa &= a/c; $sa


Tentu saja, nilai ini lebih mudah dihitung dibandingkan dengan sudut.
Namun, Anda kehilangan sifat di mana sudut-sudut dapat dijumlahkan
dengan mudah.


Tentu saja, kita dapat mengonversi nilai hampiran untuk sudut wa
menjadi sebuah sebaran (spread), dan mencetaknya sebagai pecahan.


\>fracprint(sin(wa)^2)


    9/25

Hukum kosinus pada trigonometri klasik diterjemahkan menjadi "hukum
silang" (cross law) berikut ini.


Di sini a, b, dan c adalah kuadrans dari sisi-sisi sebuah segitiga,
dan sa adalah sebaran (spread) di titik sudut A. Seperti biasa, sisi a
berhadapan dengan titik sudut A.


Hukum-hukum ini diimplementasikan di dalam berkas geometry.e yang
telah kita muat ke dalam Euler.


\>$crosslaw(aa,bb,cc,saa)


Pada kasus ini didapat


\>$crosslaw(a,b,c,sa)


Mari kita gunakan hukum silang (cross law) ini untuk mencari sebaran
(spread) di A. Untuk melakukannya, kita menyusun hukum silang bagi
kuadrans a, b, dan c, lalu menyelesaikannya untuk variabel sebaran sa
yang tidak diketahui.


Anda dapat mengerjakannya secara manual dengan mudah, tetapi saya
menggunakan Maxima. Tentu saja, kita mendapatkan hasil yang sama
seperti yang telah kita peroleh sebelumnya.


\>$crosslaw(a,b,c,x), $solve(%,x)


Kita sudah mengetahui hal ini sebelumnya. Definisi dari sebaran
(spread) merupakan kasus khusus dari hukum silang (cross law).


Kita juga dapat menyelesaikannya untuk nilai a, b, dan c secara umum.
Hasilnya adalah sebuah rumus yang menghitung sebaran dari suatu sudut
segitiga apabila diketahui kuadrans dari ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


Kita dapat membuat sebuah fungsi dari hasil tersebut. Fungsi semacam
itu sudah didefinisikan di dalam berkas geometry.e milik Euler.


\>$spread(a,b,c)


Sebagai contoh, kita dapat menggunakannya untuk menghitung sudut dari
sebuah segitiga dengan sisi-sisi


Hasilnya bersifat rasional, yang tidak begitu mudah didapatkan jika
kita menggunakan trigonometri klasik.


\>$spread(a,a,4\*a/7)


This is the angle in degrees.


\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lainnya

Sekarang, mari kita coba contoh yang lebih lanjut.


Kita tentukan tiga titik sudut dari sebuah segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


Dengan menggunakan teorema Pythagoras, sangat mudah untuk menghitung
jarak di antara dua titik. Pertama-tama, saya menggunakan fungsi
distance dari berkas geometri Euler. Fungsi distance tersebut
menggunakan geometri klasik.


\>$distance(A,B)


Euler juga memiliki fungsi-fungsi untuk menghitung kuadrans
(quadrance) di antara dua titik.


Pada contoh berikut, karena c + b tidak sama dengan a, maka segitiga
tersebut bukanlah segitiga siku-siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


Pertama-tama, mari kita hitung sudut tradisionalnya. Fungsi
computeAngle menggunakan metode biasa yang didasarkan pada hasil kali
titik (dot product) dari dua vektor. Hasilnya berupa hampiran bilangan
titik mengambang (floating-point).


\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


    32.4711922908

Dengan menggunakan pensil dan kertas, kita dapat melakukan hal yang
sama dengan hukum silang (cross law). Kita masukkan kuadrans a, b, dan
c ke dalam hukum silang tersebut, lalu menyelesaikannya untuk x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)


Itulah yang dilakukan oleh fungsi spread yang didefinisikan di dalam
geometry.e.


\>sb &= spread(b,a,c); $sb


Maxima mendapatkan hasil yang sama menggunakan trigonometri biasa,
jika kita memaksanya. Sistem ini memang dapat menyederhanakan suku
sin(arccos(...)) menjadi hasil pecahan. Sebagian besar siswa tidak
akan mampu melakukan hal ini.


\>$sin(computeAngle(A,B,C))^2


Setelah kita mendapatkan nilai sebaran (spread) di titik B, kita dapat
menghitung tinggi 




pada sisi a. Ingatlah bahwa


dengan definisi.


\>ha &= c\*sb; $ha


Gambar berikut dihasilkan menggunakan program geometri C.a.R., yang
dapat menggambar kuadrans (quadrance) dan sebaran (spread).


image: (20) Rational_Geometry_CaR.png


Secara definisi, panjang $h_a$ adalah akar kuadrat dari kuadransnya
(quadrance).


\>$sqrt(ha)


Sekarang kita dapat menghitung luas segitiga tersebut. Jangan lupa
bahwa kita sedang berurusan dengan kuadrans (quadrance)!


\>$sqrt(ha)\*sqrt(a)/2


Rumus determinan yang biasa memberikan hasil yang sama.


\>$areaTriangle(B,A,C)


## Rumus Heron

Sekarang, mari kita selesaikan masalah ini secara umum!


\>&remvalue(a,b,c,sb,ha);


Pertama-tama, kita hitung sebaran (spread) di titik B untuk segitiga
dengan sisi-sisi a, b, dan c. Kemudian kita hitung kuadrat dari
luasnya (yang disebut "quadrea"), memfaktorkannya menggunakan Maxima,
dan kita akan mendapatkan rumus Heron yang terkenal.


Memang harus diakui, hal ini cukup sulit untuk dilakukan hanya dengan
menggunakan pensil dan kertas.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


## Aturan Tiga Sebaran (Triple Spread Rule)

Kelemahan dari sebaran (spread) adalah nilainya tidak lagi dapat
dijumlahkan secara sederhana seperti halnya sudut.


Namun demikian, ketiga sebaran pada sebuah segitiga memenuhi "aturan
tiga sebaran" (triple spread rule) berikut ini.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


Aturan ini berlaku untuk sembarang tiga sudut yang jumlahnya 180°.


Karena spread (rentang/sebaran sudut) dari..


adalah sama, maka aturan triple spread juga berlaku, jika


Karena spread (sebaran/rentang) dari sudut negatif adalah sama, aturan
triple spread juga berlaku, jika...


Sebagai contoh, kita dapat menghitung spread (sebaran) dari sudut 60°.
Nilainya adalah 3/4. Namun, persamaan-persamaan tersebut memiliki
solusi kedua, di mana semua spread bernilai 0.


\>$solve(triplespread(x,x,x),x)


Spread (sebaran) dari sudut 90° jelas bernilai 1. Jika dua sudut
berjumlah 90°, spread keduanya memenuhi persamaan triple spread dengan
a, b, 1. Melalui perhitungan berikut, kita memperoleh a + b = 1.


\>$triplespread(x,y,1), $solve(%,x)


Karena spread (sebaran) dari 




sama dengan spread dari t, rumus triple spread juga berlaku jika salah
satu sudut merupakan jumlah atau selisih dari dua sudut lainnya.


Dengan demikian, kita dapat mencari spread dari sudut ganda (dua kali
lipatnya). Perhatikan bahwa terdapat dua solusi lagi. Kita jadikan ini
sebagai sebuah fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


    
                                      0
    

## Garis Bagi Sudut

Ini adalah situasi (kondisi) yang sudah kita ketahui.


\>load geometry;

\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


Mari kita hitung panjang garis bagi sudut di A. Namun, kita ingin
menyelesaikannya untuk a, b, c secara umum.


\>&remvalue(a,b,c);


Jadi, pertama-tama kita hitung spread (sebaran) dari sudut yang dibagi
dua di A, menggunakan rumus triple spread.


Masalah pada rumus ini muncul kembali. Rumus ini memiliki dua solusi.
Kita harus memilih solusi yang tepat. Solusi lainnya merujuk pada
sudut yang dibagi dua dari 


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


Mari kita periksa untuk segitiga siku-siku Mesir.


\>$sa2 with [a=3^2,b=4^2]


Kita dapat mencetak (menampilkan) besar sudutnya di Euler, setelah
mengubah spread tersebut ke dalam radian.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

Titik P adalah titik potong antara garis bagi sudut dengan sumbu-y.


\>P := [0, tan(wa2)\*4];

\>plotPoint(P,"P"); plotSegment(A,P):


Mari kita periksa besar sudut-sudutnya pada contoh spesifik kita ini.


\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

Sekarang kita hitung panjang garis bagi AP.


Kita menggunakan aturan sinus (teorema sinus) pada segitiga APC.
Teorema ini menyatakan bahwa...


...berlaku pada segitiga mana pun. Jika dikuadratkan, aturan ini
diterjemahkan menjadi apa yang disebut sebagai 'hukum spread' (spread
law).


...di mana a, b, c menyatakan quadrance (kuadrat panjang sisi).Karena
spread sudut CPA adalah 




dari persamaan tersebut kita memperoleh 




dan dapat menghitung bisa (quadrance dari garis bagi sudut).


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


Mari kita periksa rumus ini untuk nilai-nilai segitiga Mesir kita.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

Kita juga dapat menghitung (koordinat) P menggunakan rumus spread.


\>py&=factor(ratsimp(sa2\*bisa)); $py


Nilainya sama dengan yang kita peroleh menggunakan rumus-rumus
trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

## Sudut Tali Busur

Perhatikan situasi berikut ini.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


Kita dapat menggunakan Maxima untuk menyelesaikan rumus triple spread
bagi sudut-sudut di titik pusat O terhadap r. Dengan demikian, kita
memperoleh rumus untuk kuadrat jari-jari lingkaran luar (pericircle /
circumcircle) dalam bentuk quadrance dari sisi-sisi segitiga.


Kali ini, Maxima menghasilkan beberapa akar (pembuat nol) kompleks,
yang kita abaikan.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


Kita dapat menjadikannya sebuah fungsi Euler.


\>function periradius(a,b,c) &= rabc;


Mari kita periksa hasilnya untuk titik-titik A, B, C kita.


\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


Jari-jarinya memang bernilai 1.


\>periradius(a,b,c)


    1

Faktanya adalah, spread sudut CBA hanya bergantung pada b dan c.
Inilah yang disebut teorema sudut tali busur (chord angle theorem).


\>$spread(b,a,c)\*rabc | ratsimp


Faktanya, nilai spread-nya adalah 




dan kita dapat melihat bahwa sudut tali busur (sudut keliling) dari
tali busur b besarnya adalah setengah dari sudut pusatnya.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


# Contoh 6: Jarak Minimal pada Bidang

## Catatan Pendahuluan

Fungsi yang memasangkan sebuah titik M pada bidang dengan jarak AM
antara suatu titik tetap A dan M, memiliki garis-garis ketinggian
(level lines / kurva ketinggian) yang cukup sederhana: yaitu
lingkaran-lingkaran yang berpusat di A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="If you see ellipses, please set your window square"):


...dan grafiknya pun cukup sederhana: yaitu bagian atas dari sebuah
kerucut:


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


Tentu saja nilai minimum 0 dicapai di titik A.


## Dua Titik

Sekarang kita perhatikan fungsi MA + MB dengan A dan B adalah dua
titik (tetap). Sudah menjadi 'fakta yang umum diketahui' bahwa kurva
ketinggiannya (level curves) berupa elips, dengan titik-titik fokusnya
adalah A dan B; kecuali untuk nilai minimum AB yang bernilai konstan
pada ruas garis [AB]:


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


Grafiknya lebih menarik:


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


Pembatasannya pada garis $(AB)$ lebih terkenal:


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


## Tiga Titik

Sekarang situasinya menjadi tidak sesederhana sebelumnya: 


Agak kurang umum diketahui bahwa MA + MB + MC mencapai nilai
minimumnya pada satu titik di bidang, namun untuk menentukannya
tidaklah terlalu mudah:


1) Jika salah satu sudut segitiga ABC besarnya lebih dari 




(katakanlah di titik A), maka nilai minimumnya dicapai tepat di titik
tersebut (yaitu bernilai AB + AC).


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="The minimum is on A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


2) Namun jika semua sudut segitiga ABC besarnya kurang dari 




nilai minimumnya berada pada suatu titik F di bagian dalam segitiga,
yang merupakan satu-satunya titik yang melihat ketiga sisi segitiga
ABC dengan sudut pandang yang sama (yakni masing-masing sebesar 


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="The Fermat point");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


Merupakan aktivitas yang menarik untuk membuat gambar di atas
menggunakan perangkat lunak geometri; misalnya, saya mengenal sebuah
perangkat lunak yang ditulis dalam bahasa Java yang memiliki perintah
'contour lines' (garis kontur)...


Semua hal di atas ditemukan oleh seorang hakim asal Prancis bernama
Pierre de Fermat; ia menulis surat-surat kepada para 'amatir'
(dilettants / peminat ilmu pengetahuan non-profesional) lainnya
seperti pendeta Marin Mersenne dan Blaise Pascal yang bekerja di
bidang pajak penghasilan. Oleh karena itu, titik tunggal F sedemikian
sehingga FA + FB + FC bernilai minimum disebut sebagai titik Fermat
dari segitiga tersebut. Namun tampaknya beberapa tahun sebelumnya,
ilmuwan Italia Torricelli telah menemukan titik ini lebih dulu sebelum
Fermat! Bagaimanapun juga, menurut tradisi titik ini tetap dinotasikan
dengan huruf F...


## Empat Titik

Langkah selanjutnya adalah menambahkan titik ke-4, yaitu D, dan
mencoba meminimalkan MA + MB + MC + MD; katakanlah Anda adalah seorang
operator TV kabel dan ingin mencari di lahan mana Anda harus memasang
antena agar dapat menyalurkan siaran ke empat desa dengan menggunakan
panjang kabel sesedikit mungkin!


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


Masih tetap ada nilai minimum dan nilai tersebut tidak dicapai pada
satu pun titik sudut A, B, C, maupun D:


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

Tampaknya pada kasus ini, koordinat titik optimalnya berupa bilangan
rasional atau mendekati rasional...


Sekarang jika ABCD adalah sebuah persegi, kita menduga bahwa titik
optimalnya adalah pusat dari persegi ABCD:


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


# Contoh 7: Bola Dandelin dengan Povray

Anda dapat menjalankan demonstrasi ini, jika Anda sudah menginstal
POV-Ray, dan pvengine.exe berada di dalam program path (jalur
program).


Pertama-tama, kita menghitung jari-jari dari bola-bola tersebut.


Jika Anda melihat gambar di bawah ini, Anda dapat melihat bahwa kita
membutuhkan dua lingkaran yang menyinggung kedua garis pembentuk
kerucut, dan satu garis yang membentuk bidang pemotong kerucut
tersebut.


Kita menggunakan file geometry.e milik Euler untuk keperluan ini.


\>load geometry;


Pertama-tama, dua garis yang membentuk kerucut tersebut.


\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

Kemudian sebuah garis ketiga.


\>g &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

Kita memplot (menggambar) semuanya sejauh ini.


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


Sekarang kita mengambil sebuah titik sembarang pada sumbu-y.


\>P &= [0,u]


    
                                    [0, u]
    

Hitung jaraknya ke 


\>d1 &= distance(P,projectToLine(P,g1)); $d1


Hitung jaraknya ke g.


\>d &= distance(P,projectToLine(P,g)); $d


Dan temukan titik pusat dari kedua lingkaran tersebut, di mana kedua
jaraknya sama.


\>sol &= solve(d1^2=d^2,u); $sol


Ada dua solusi.


Kita mengevaluasi solusi-solusi simbolik tersebut, lalu menemukan
kedua titik pusat dan kedua jaraknya.


\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

Plot (gambarkan) lingkaran-lingkaran tersebut ke dalam gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


## Plot (gambarkan) dengan POV-Ray

Selanjutnya kita memplot semuanya dengan POV-Ray. Perhatikan bahwa
Anda dapat mengubah perintah mana pun dalam rangkaian perintah POV-Ray
berikut ini, lalu menjalankan ulang semua perintah tersebut dengan
menekan tombol Shift-Return (Shift-Enter).


Pertama-tama, kita memuat fungsi-fungsi POV-Ray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Kita mengatur adegan (scene) dengan tepat.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);


Selanjutnya kita menuliskan kedua bola tersebut ke dalam file POV-Ray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Dan kerucutnya, dibuat transparan.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Kita membuat sebuah bidang yang dibatasi pada bagian dalam kerucut
tersebut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang kita membuat dua titik pada lingkaran-lingkaran tersebut, di
mana bola-bola itu menyentuh kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Kemudian kita membuat dua titik di mana bola-bola tersebut menyentuh
bidang. Kedua titik ini adalah titik-titik fokus dari elips tersebut.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Selanjutnya kita menghitung titik potong antara 




dengan bidang tersebut.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Kita menghubungkan titik-titik tersebut dengan ruas-ruas garis (line
segments).


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Sekarang kita membuat pita berwarna abu-abu, di tempat bola-bola
tersebut menyentuh kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Jalankan program POV-Ray.


\>povend();


Untuk mendapatkan gambar Anaglif (Anaglyph) dari adegan ini, kita
perlu memasukkan semuanya ke dalam sebuah fungsi adegan (scene
function). Fungsi ini nantinya akan digunakan dua kali.


\>function scene () ...


    global a,u,dd,g,g1,defaultpointsize;
    writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
    writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
    writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
    gp=g();
    pc=povcone([0,0,0],0,[0,0,a],1,"");
    vp=[gp[1],0,gp[2]]; dp=gp[3];
    writeln(povplane(vp,dp,povlook(blue,0.5),pc));
    P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
    writeln(povpoint(P1,povlook(yellow)));
    P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
    writeln(povpoint(P2,povlook(yellow)));
    P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
    writeln(povpoint(P3,povlook(yellow)));
    P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
    writeln(povpoint(P4,povlook(yellow)));
    t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
    writeln(povpoint(P5,povlook(yellow)));
    writeln(povsegment(P1,P2,povlook(yellow)));
    writeln(povsegment(P5,P3,povlook(yellow)));
    writeln(povsegment(P5,P4,povlook(yellow)));
    pcw=povcone([0,0,0],0,[0,0,a],1.01);
    pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc1],povlook(gray)));
    pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc2],povlook(gray)));
    endfunction
</pre>
Anda memerlukan kacamata merah/sian (red/cyan) untuk menikmati efek
berikut ini.


\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


# Contoh 8: Geometri Bumi

Di dalam buku catatan (notebook) ini, kita ingin melakukan beberapa
perhitungan bola (spherical computations). Fungsi-fungsi tersebut
terdapat di dalam file "spherical.e" pada folder contoh (examples).
Kita perlu memuat file tersebut terlebih dahulu.


\>load "spherical.e";


Untuk memasukkan posisi geografis, kita menggunakan sebuah vektor
dengan dua koordinat dalam satuan radian (utara dan timur, nilai
negatif untuk selatan dan barat). Berikut ini adalah koordinat untuk
Kampus FMIPA UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

Anda dapat mencetak posisi ini dengan sposprint (spherical position
print).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

Mari kita tambahkan dua kota lagi, yaitu Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

Pertama-tama, kita menghitung vektor dari satu titik ke titik lainnya
pada sebuah bola ideal. Vektor ini berbentuk [heading, distance]
([arah_tujuan, jarak]) dalam satuan radian. Untuk menghitung jarak
sebenarnya di permukaan Bumi, kita mengalikannya dengan jari-jari Bumi
pada lintang 


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

Ini merupakan pendekatan (aproksimasi) yang baik. Rutin-rutin
(fungsi-fungsi) berikut menggunakan pendekatan yang bahkan lebih baik
lagi. Pada jarak yang sependek itu, hasilnya hampir sama.


\>esdist(FMIPA,Semarang)-\>" km", // perkiraan jarak FMIPA-Semarang


    88.0114026318 km

Terdapat sebuah fungsi untuk arah tujuan (heading), yang
memperhitungkan bentuk elips dari Bumi. Sekali lagi, kita mencetaknya
dengan cara yang lebih canggih (format lanjutan).


\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Jumlah sudut sebuah segitiga pada permukaan bola melebihi 180°


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

Hal ini dapat digunakan untuk menghitung luas segitiga tersebut.
Catatan: Untuk segitiga yang kecil, cara ini tidak akurat karena
adanya galat pengurangan (subtraction error) pada perhitungan asum-pi.


\>(asum-pi)\*rearth(48°)^2-\>" km^2", // perkiraan luas segitiga FMIPA-Solo-Semarang


    2116.02948749 km^2

Terdapat sebuah fungsi untuk keperluan ini, yang menggunakan rata-rata
lintang dari segitiga tersebut untuk menghitung jari-jari Bumi, serta
menangani galat pembulatan (rounding errors) untuk segitiga yang
sangat kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", //perkiraan yang sama dengan fungsi esarea()


    2123.64310526 km^2

Kita juga dapat menambahkan vektor ke suatu posisi. Sebuah vektor
berisi arah tujuan (heading) dan jarak (distance), keduanya dalam
satuan radian. Untuk mendapatkan sebuah vektor, kita menggunakan
svector. Untuk menambahkan vektor ke suatu posisi, kita menggunakan
saddvector.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Fungsi-fungsi ini mengasumsikan bentuk bola ideal. Hal yang sama pada
Bumi.


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Mari kita beralih ke contoh yang lebih besar, Tugu Jogja dan Monas
Jakarta (menggunakan Google Earth untuk mencari koordinatnya).


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

Menurut Google Earth, jaraknya adalah 429,66 km. Kita mendapatkan
pendekatan (aproksimasi) yang baik.


\>esdist(Tugu,Monas)-\>" km", // perkiraan jarak Tugu Jogja - Monas Jakarta


    431.565659488 km

Arah tujuannya (heading) sama dengan yang dihitung di Google Earth.


\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Namun, kita tidak lagi mendapatkan posisi tujuan yang tepat (eksak)
jika kita menambahkan arah tujuan (heading) dan jarak (distance) ke
posisi awal. Hal ini terjadi karena kita tidak menghitung fungsi
inversnya secara eksak, melainkan menggunakan pendekatan (aproksimasi)
jari-jari Bumi di sepanjang lintasan tersebut.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

Namun, galatnya (kesalahannya) tidak besar.


\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

Tentu saja, kita tidak dapat berlayar dengan arah tujuan (heading)
yang selalu sama dari satu tempat ke tempat tujuan lainnya jika kita
ingin menempuh lintasan terpendek. Bayangkan Anda terbang ke arah
Timur Laut (NE) mulai dari titik mana pun di Bumi. Maka Anda akan
bergerak membentuk spiral menuju Kutub Utara. Lingkaran besar (great
circles) tidak mengikuti arah tujuan yang konstan!


Perhitungan berikut menunjukkan bahwa kita akan melenceng jauh dari
tujuan yang sebenarnya jika kita menggunakan arah tujuan yang sama
selama perjalanan.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang kita menambahkan 10 kali sepersepuluh dari jarak tersebut,
dengan menggunakan arah tujuan (heading) menuju Monas yang kita
peroleh saat berada di Tugu.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya melenceng jauh.


\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

Sebagai contoh lain, mari kita ambil dua titik di Bumi yang berada
pada garis lintang yang sama.


\>P1=[30°,10°]; P2=[30°,50°];


Lintasan terpendek dari P1 ke P2 bukanlah lingkaran garis lintang 30°,
melainkan lintasan yang lebih pendek yang dimulai 10° lebih jauh ke
arah utara di P1.


\>sdegprint(esdir(P1,P2))


         79.69°

Namun, jika kita terus mengikuti pembacaan kompas ini, kita akan
berputar membentuk spiral menuju Kutub Utara! Jadi, kita harus
menyesuaikan arah tujuan (heading) kita di sepanjang perjalanan. Untuk
keperluan kasar (perkiraan sederhana), kita menyesuaikannya setiap
1/10 dari total jarak.


\>p=P1;  dist=esdist(P1,P2); ...  
\>     loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;


         79.69°
         81.67°
         83.71°
         85.78°
         87.89°
         90.00°
         92.12°
         94.22°
         96.29°
         98.33°

Jarak-jaraknya tidak tepat, karena kita akan menambahkan sedikit galat
(kesalahan) jika kita mengikuti arah tujuan (heading) yang sama
terlalu lama.


\>skmprint(esdist(p,P2))


         0.203km

Kita mendapatkan pendekatan (aproksimasi) yang baik jika kita
menyesuaikan arah tujuan (heading) kita setiap 1/100 dari total jarak
dari Tugu ke Monas.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

Untuk keperluan navigasi, kita dapat memperoleh urutan posisi GPS di
sepanjang lingkaran besar (great circle) menuju Monas dengan fungsi
navigate.


\>load spherical; v=navigate(Tugu,Monas,10); ...  
\>     loop 1 to rows(v); sposprint(v[#]), end;


    S 7°46.998' E 110°21.966'
    S 7°37.422' E 110°0.573'
    S 7°27.829' E 109°39.196'
    S 7°18.219' E 109°17.834'
    S 7°8.592' E 108°56.488'
    S 6°58.948' E 108°35.157'
    S 6°49.289' E 108°13.841'
    S 6°39.614' E 107°52.539'
    S 6°29.924' E 107°31.251'
    S 6°20.219' E 107°9.977'
    S 6°10.500' E 106°48.717'

Kita menulis sebuah fungsi yang memplot (menggambar) Bumi, kedua
posisi tersebut, dan posisi-posisi di antaranya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
Sekarang plot (gambar) semuanya.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


Atau gunakan plot3d untuk mendapatkan tampilan anaglifnya (anaglyph
view). Ini terlihat sangat bagus jika dilihat menggunakan kacamata
merah/sian (red/cyan).


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


# Latihan

1. Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan
jarak titik pusat ke titik-titik sudut segi-n tersebut (jari-jari
lingkaran luar segi-n), r.


Petunjuk:


* 
Besar sudut pusat yang menghadap masing-masing sisi segi-n adalah
* (360/n).

* 
Titik-titik sudut segi-n merupakan perpotongan lingkaran luar segi-n
* dan garis-garis yang melalui pusat dan saling membentuk sudut sebesar
* kelipatan (360/n).

* 
Untuk n ganjil, pilih salah satu titik sudut adalah di atas.

* 
Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik
* pusat.

* 
Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.


\>O = [0, 0]; n = 5; r = 4;

\>alpha = 360° / n;

\>if mod(n, 2) == 1 then awal = 90°; else awal = 0°; endif;

\>tlingk = linspace(0, 360°, 200);

\>plot2d(O[1] + r\*cos(tlingk), O[2] + r\*sin(tlingk), a=O[1]-r-1, b=O[1]+r+1, c=O[2]-r-1, d=O[2]+r+1, color=gray, style="--", grid=1);

\>tsudut = awal + (0:n)\*alpha;

\>x = O[1] + r\*cos(tsudut); y = O[2] + r\*sin(tsudut);

\>for k=1 to n; plot2d([O[1], x[k]], [O[2], y[k]], color=lightgray, style=":", \>add); end;

\>plot2d(x, y, color=blue, thickness=2, \>add);

\>plot2d(x[1:n], y[1:n], \>points, color=black, style="o#", \>add);

\>plot2d(O[1], O[2], \>points, color=red, style="o#", \>add);

\>insimg;


2. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.


Petunjuk:


- Misalkan persamaan parabolanya y= ax^2+bx+c.


- Substitusikan koordinat titik-titik yang diketahui ke persamaan
tersebut.


- Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.


\>P1 = [-2, 5]; P2 = [1, -1]; P3 = [3, 5];

\>A = [P1[1]^2, P1[1], 1; P2[1]^2, P2[1], 1; P3[1]^2, P3[1], 1];

\>Y = [P1[2]; P2[2]; P3[2]];

\>koef = A \\ Y;

\>plot2d("koef[1]\*x^2 + koef[2]\*x + koef[3]", a=-4, b=5, color=blue, thickness=2, grid=1);

\>plot2d([P1[1], P2[1], P3[1]], [P1[2], P2[2], P3[2]], \>points, color=red, style="o#", \>add); insimg;


3. Gambarlah suatu segi-4 yang diketahui keempat titik sudutnya,
misalnya A, B, C, D.


   - Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung
(sisinya-sisintya merupakan garis singgung lingkaran yang sama yakni
lingkaran dalam segi-4 tersebut).


   - Suatu segi-4 merupakan segi-4 garis singgung apabila keempat
garis bagi sudutnya bertemu di satu titik.


   - Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar
lingkaran dalamnya.


   - Tunjukkan bahwa syarat suatu segi-4 merupakan segi-4 garis
singgung apabila hasil kali panjang sisi-sisi yang berhadapan sama.


\>A = [0, 0]; B = [6, 0]; C = [7, 4]; D = [0, 3];

\>setPlotRange(-1, 8, -1, 5); clg;

\>color(blue); style("-");

\>plotSegment(A, B); plotSegment(B, C); plotSegment(C, D); plotSegment(D, A);

\>color(black); plotPoint(A, "A"); plotPoint(B, "B"); plotPoint(C, "C"); plotPoint(D, "D");

\>bA = angleBisector(D, A, B); bB = angleBisector(A, B, C);

\>bC = angleBisector(B, C, D); bD = angleBisector(C, D, A);

\>color(gray); style(":"); plotLine(bA); plotLine(bB); plotLine(bC); plotLine(bD);

\>P1 = lineIntersection(bA, bB); P2 = lineIntersection(bC, bD);

\>jarakpusat = norm(P1 - P2)


    2.9964316877

\>insimg;


4. Gambarlah suatu ellips jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang jumlah jarak ke P dan ke Q selalu sama
(konstan).


\>P = [-3, -1]; Q = [3, 2]; k = 10;

\>O = (P + Q)/2; d = norm(Q - P)/2; s1 = k/2; s2 = sqrt(s1^2 - d^2);

\>u = (Q - P)/norm(Q - P); v = [-u[2], u[1]];

\>t = linspace(0, 2\*pi, 300);

\>x = O[1] + s1\*cos(t)\*u[1] + s2\*sin(t)\*v[1];

\>y = O[2] + s1\*cos(t)\*u[2] + s2\*sin(t)\*v[2];

\>plot2d(x, y, a=-6, b=6, c=-6, d=6, color=blue, thickness=2, grid=1);

\>plot2d([P[1], Q[1]], [P[2], Q[2]], \>points, color=red, style="o#", \>add);

\>insimg;


5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang selisih jarak ke P dan ke Q selalu sama
(konstan).


\>P = [-5, 0]; Q = [5, 0]; k = 6;

\>O = (P + Q)/2; d = norm(Q - P)/2; s1 = k/2; s2 = sqrt(d^2 - s1^2);

\>u = (Q - P)/norm(Q - P); v = [-u[2], u[1]];

\>t = linspace(-1.4, 1.4, 200);

\>x1 = O[1] + s1\*cosh(t)\*u[1] + s2\*sinh(t)\*v[1];

\>y1 = O[2] + s1\*cosh(t)\*u[2] + s2\*sinh(t)\*v[2];

\>x2 = O[1] - s1\*cosh(t)\*u[1] + s2\*sinh(t)\*v[1];

\>y2 = O[2] - s1\*cosh(t)\*u[2] + s2\*sinh(t)\*v[2];

\>plot2d(x1, y1, a=-8, b=8, c=-8, d=8, color=blue, thickness=2, grid=1);

\>plot2d(x2, y2, color=blue, thickness=2, \>add);

\>plot2d([P[1], Q[1]], [P[2], Q[2]], \>points, color=red, style="o#", \>add);

\>insimg;


