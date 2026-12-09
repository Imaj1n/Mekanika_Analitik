
Materi di ketiga papan tulis tersebut membahas **Osilasi Kecil (_Small Oscillations_)** menggunakan formalisme **Mekanika Lagrangian**, dimulai dari kasus 1 dimensi hingga generalisasi ke sistem $n$ derajat kebebasan (multi-dimensi) yang menghasilkan persamaan gerak terkopel dan frekuensi normal.

  

### Papan 1: Kasus 1 Dimensi (Osilator Harmonik Sederhana)

Papan pertama membangun intuisi dasar mengapa hampir semua sistem di sekitar titik kesetimbangan stabil berperilaku seperti osilator harmonik sederhana (_Simple Harmonic Oscillator_ / SHO).

  

1.  **Sistem dan Syarat Kesetimbangan Stabil** Untuk partikel bermassa $m$ dalam 1 dimensi dengan koordinat $x$, energi kinetik dan Lagrangiannya adalah:
    
    $$T = \frac{1}{2}m\dot{x}^2, \qquad L = T - V = \frac{1}{2}m\dot{x}^2 - V(x)$$
    
    Kesetimbangan stabil terjadi di titik minimum lokal potensial $x = x_0$, yang memenuhi syarat:
    
    $$\left.\frac{dV}{dx}\right\vert{}_{x_0} = 0 \quad \text{dan} \quad \left.\frac{d^2V}{dx^2}\right\vert{}_{x_0} > 0$$
    
2.  **Koordinat Simpangan Kecil ($\eta$) dan Ekspansi Taylor** Karena gerakannya hanya berupa getaran kecil di sekitar $x_0$, kita definisikan koordinat simpangan $\eta$:
    
    $$x = x_0 + \eta \implies \dot{x} = \dot{\eta}, \qquad (\eta \ll 1)$$
    
    Energi kinetik menjadi $T = \frac{1}{2}m\dot{\eta}^2$, sedangkan potensial $V(x)$ diekspansi dengan deret Taylor di sekitar $x_0$:
    
    $$V(x_0 + \eta) = V(x_0) + \underbrace{\left.\frac{dV}{dx}\right\vert{}_{x_0}}_{=\,0}\eta + \frac{1}{2}\underbrace{\left.\frac{d^2V}{dx^2}\right\vert{}_{x_0}}_{V_{xx}}\eta^2 + \dots$$
    
    -   Suku konstan $V(x_0)$ boleh diset $= 0$ (menggeser titik nol energi potensial tidak mengubah gaya maupun persamaan gerak).
        
    -   Suku orde pertama nol karena $\left.\frac{dV}{dx}\right\vert{}_{x_0} = 0$.
        
    -   Suku orde ketiga ke atas ($\eta^3, \eta^4, \dots$) diabaikan karena $\eta \ll 1$.
        

SVG

3.  **Persamaan Gerak & Solusi SHO** Dengan $L = \frac{1}{2}m\dot{\eta}^2 - \frac{1}{2}V_{xx}\eta^2$, memasukkan ke persamaan Euler-Lagrange $\frac{d}{dt}\left(\frac{\partial L}{\partial \dot{\eta}}\right) - \frac{\partial L}{\partial \eta} = 0$ menghasilkan:
    
    $$m\ddot{\eta} + V_{xx}\eta = 0 \implies \eta(t) = A\cos(\omega t + \varphi), \quad \omega = \sqrt{\frac{V_{xx}}{m}}$$
    
    Di pojok kanan bawah papan 1, gagasan ini mulai diperluas untuk **dimensi $\gt 1$** ($n$ derajat kebebasan), dengan titik kesetimbangan $q^0 = \{q_1^0, q_2^0, \dots, q_n^0\}$ dan simpangan kecil $\eta_i$.
    

### Papan 2: Generalisasi ke $n$ Derajat Kebebasan (Bentuk Matriks)

Papan kedua merumuskan $V$ dan $T$ untuk sistem dengan $n$ koordinat umum $q_i = q_i^0 + \eta_i$ ($\dot{q}_i = \dot{\eta}_i$, $\eta_i \ll 1$).

  

1.  **Ekspansi Energi Potensial $V(\{q_i\})$** Dengan deret Taylor multivariabel di sekitar $q^0$ dan menyetel $V_0 = V(\{q_i^0\}) = 0$:
    
    $$V(\{q_i\}) = \underbrace{V(\{q_i^0\})}_{=\,0} + \sum_i \underbrace{\left.\frac{\partial V}{\partial q_i}\right\vert{}_{q^0}}_{=\,0}\eta_i + \frac{1}{2}\sum_{i,j} \underbrace{\left.\frac{\partial^2 V}{\partial q_i \partial q_j}\right\vert{}_{q^0}}_{V_{ij}}\eta_i\eta_j + \dots$$
    
    Menggunakan konvensi penjumlahan Einstein dan mendefinisikan matriks $[V]$ berukuran $n \times n$ serta vektor kolom $\bar{\eta}$:
    
    $$V(\{\eta_i\}) = \frac{1}{2} V_{ij}\eta_i\eta_j = \frac{1}{2}\bar{\eta}^t [V] \bar{\eta}$$
    
2.  **Ekspansi Energi Kinetik $T$ (Sistem Skleronomik)** Untuk sistem _scleronomic_ (kendala tidak bergantung waktu secara eksplisit), $T = \frac{1}{2}\sum_{i,j} f_{ij}(\{q\})\dot{q}_i\dot{q}_j$. Jika $f_{ij}(\{q\})$ diekspansi di sekitar $q^0$:
    
    $$T = \frac{1}{2}\sum_{i,j} \underbrace{f_{ij}(\{q^0\})}_{T_{ij}}\dot{\eta}_i\dot{\eta}_j + \underbrace{\frac{1}{2}\sum_{i,j,k} \left.\frac{\partial f_{ij}}{\partial q_k}\right\vert{}_{q^0}\eta_k\dot{\eta}_i\dot{\eta}_j + \dots}_{\text{diabaikan (orde ke-3 dalam }\eta, \dot{\eta}\text{)}}$$
    
    Suku yang memuat $\eta_k\dot{\eta}_i\dot{\eta}_j$ diabaikan agar konsisten dengan aproksimasi orde kedua. Dalam bentuk matriks ($[T]$ berukuran $n \times n$):
    
    $$T = \frac{1}{2} T_{ij}\dot{\eta}_i\dot{\eta}_j = \frac{1}{2}\dot{\bar{\eta}}^t [T] \dot{\bar{\eta}}$$
    
3.  **Lagrangian Sistem**
    
    $$L = T - V = \frac{1}{2}\left(\dot{\bar{\eta}}^t [T]\dot{\bar{\eta}} - \bar{\eta}^t [V]\bar{\eta}\right)$$
    

### Papan 3: Persamaan Terkopel & Persamaan Sekuler

Papan ketiga menurunkan persamaan gerak dari Lagrangian matriks tersebut dan menyelesaikannya untuk mencari frekuensi osilasi.

1.  **Persamaan Euler-Lagrange Terkopel** Karena matriks $[T]$ dan $[V]$ bersifat simetris ($T_{ik} = T_{ki}$ dan $V_{ik} = V_{ki}$), turunan parsial Lagrangian terhadap $\dot{\eta}_k$ dan $\eta_k$ menjadi:
    
    $$\frac{\partial L}{\partial \dot{\eta}_k} = \frac{1}{2}(T_{kj}\dot{\eta}_j + T_{ik}\dot{\eta}_i) = T_{ki}\dot{\eta}_i, \qquad \frac{\partial L}{\partial \eta_k} = -\frac{1}{2}(V_{kj}\eta_j + V_{ik}\eta_i) = -V_{ki}\eta_i$$
    
    Substitusi ke persamaan Euler-Lagrange menghasilkan **$n$ buah persamaan diferensial terkopel**:
    
    $$T_{ki}\ddot{\eta}_i + V_{ki}\eta_i = 0 \quad (k = 1, \dots, n) \qquad \Longleftrightarrow \qquad [T]\ddot{\bar{\eta}} + [V]\bar{\eta} = 0$$
    
    _(Contoh fisiknya digambar di pojok kanan bawah: dua bandul yang dihubungkan pegas, di mana simpangan bandul 1 langsung memengaruhi bandul 2)._
    
2.  **Ansatz Solusi Harmonik & Masalah Nilai Eigen** Kita coba solusi osilasi harmonik dengan frekuensi tunggal $\omega$:
    
    $$\eta_k(t) = C a_k e^{-i\omega t} \implies \text{solusi fisis} = \operatorname{Re}\left[C a_k e^{-i\omega t}\right]$$
    
    Di sini $C$ adalah konstanta kompleks (memuat skala amplitudo dan fase) dan $a_k$ adalah amplitudo relatif tiap koordinat. Karena $\ddot{\eta}_j = -\omega^2\eta_j$, substitusi ke persamaan gerak memberikan:
    
    $$-\omega^2 T_{kj}a_j + V_{kj}a_j = 0 \qquad \Longleftrightarrow \qquad \left([V] - \omega^2[T]\right)[a] = 0$$
    
3.  **Syarat Solusi Non-Trivial (Persamaan Sekuler)** Agar vektor amplitudo $[a] \neq 0$ (ada gerak osilasi, bukan diam), determinan matriks koefisiennya harus nol:
    
    $$\det\left([V] - \omega^2[T]\right) = 0$$
    
    Persamaan ini berupa polinomial berderajat $n$ terhadap $\omega^2$. Akar-akarnya memberikan $n$ **frekuensi normal** ($\omega_1, \omega_2, \dots, \omega_n$) dari sistem tersebut.

Keempat foto ini adalah kelanjutan langsung dari materi sebelumnya—membahas **sifat solusi mode normal, pembuktian ortogonalitas**, lalu ditutup dengan **contoh soal lengkap dua bandul tergandeng pegas**.

  

Agar alurnya runtut, berikut penjelasan sesuai urutan penurunannya:

  

### 1. Sifat Nilai Eigen & Solusi Umum (`image_686531` / Papan ke-4)

Berangkat dari persamaan nilai eigen $\left([V] - \omega^2[T]\right)[a] = 0$ dan syarat determinan $\left\vert{}[V] - \omega^2[T]\right\vert{} = 0$:

  

-   **Mengapa $\omega_l^2$ dan $[a_l]$ pasti riil?** Karena $[V]$ dan $[T]$ adalah matriks $n \times n$ yang **simetris dan riil** (dan energi kinetik bersifat definit positif), maka akar-akar $\omega_1^2, \omega_2^2, \dots, \omega_n^2$ dijamin **riil**. Karena $\omega_l^2$ riil, seluruh koefisien pada persamaan homogen $([V] - \omega_l^2[T])[a_l] = 0$ juga riil, sehingga vektor amplitudo relatif $[a_l]$ bisa dipilih **riil**.
    
-   **Syarat Osilasi Stabil ($\omega_l^2 \gt 0$):** Agar sistem benar-benar berosilasi (bukan meluruh atau meledak secara eksponensial), harus berlaku $\omega_l^2 \gt 0$.
    
-   **Solusi Tiap Mode dan Superposisi Umum:** Untuk satu mode normal ke-$l$, gerak koordinat ke-$i$ adalah:
    
    $$\eta_{il}(t) = \operatorname{Re}\left(C_l a_{il} e^{-i\omega_l t}\right) = \vert{}C_l\vert{} a_{il} \cos(\omega_l t + \delta_l)$$
    
    Dengan $C_l = \vert{}C_l\vert{}e^{-i\delta_l}$ adalah konstanta kompleks yang ditentukan oleh **kondisi awal** ($\eta_i(0)$ dan $\dot{\eta}_i(0)$). Gerak osilasi sembarang adalah superposisi (penjumlahan) dari seluruh $n$ mode normal:
    
    $$\eta_i(t) = \operatorname{Re}\left(\sum_l C_l a_{il} e^{-i\omega_l t}\right)$$
    

### 2. Pembuktian Ortogonalitas & Normalisasi (`image_686268` / Papan ke-5)

Di pojok kanan bawah papan sebelumnya, dituliskan dua persamaan nilai eigen untuk dua mode berbeda ($l$ dan $l'$):

  

$$\text{(i)}\quad [V][a_l] = \omega_l^2[T][a_l], \qquad \text{(ii)}\quad [V][a_{l'}] = \omega_{l'}^2[T][a_{l'}]$$

1.  **Trik Perkalian Transpose:** Kalikan (i) dari kiri dengan $[a_{l'}]^t$ dan kalikan (ii) dari kiri dengan $[a_l]^t$. Karena $[V]$ dan $[T]$ simetris ($V_{ij} = V_{ji}$ dan $T_{ij} = T_{ji}$), maka:
    
    $$[a_{l'}]^t [V] [a_l] = [a_l]^t [V] [a_{l'}] \quad \text{dan} \quad [a_{l'}]^t [T] [a_l] = [a_l]^t [T] [a_{l'}]$$
    
2.  **Syarat Ortogonalitas:** Mengurangkan kedua persamaan tersebut melenyapkan suku $[V]$ dan menyisakan:
    
    $$(\omega_l^2 - \omega_{l'}^2) [a_{l'}]^t [T] [a_l] = 0$$
    
    Jika $l \neq l'$ dan frekuensinya berbeda ($\omega_l \neq \omega_{l'}$), maka wajib berlaku $[a_l]^t [T] [a_{l'}] = 0$. Artinya, antar-mode normal saling **ortogonal dengan bobot matriks $[T]$**.
    
3.  **Normalisasi:** Karena $[a_l]$ dari persamaan homogen hanya menentukan _perbandingan_ (arah), panjangnya bisa kita skalakan bebas agar saat $l = l'$ nilainya $1$. Gabungan keduanya diringkas dengan delta Kronecker:
    
    $$[a_l]^t [T] [a_{l'}] = \delta_{ll'}$$
    

_(Sisi kanan `image_686268` adalah rangkuman seluruh algoritma langkah-langkah penyelesaian soal osilasi kecil dari awal hingga akhir)._

  

### 3. Contoh Soal: Dua Bandul Tergandeng Pegas (`image_68650f` / Papan ke-6)

Dua bandul identik (massa $m$, panjang $l$) dihubungkan pegas berkonstanta $k$ pada posisi setimbangnya ($\theta_1 = \theta_2 = 0$).

  

1.  **Menyusun Matriks $[T]$:**
    
    $$T = \frac{1}{2}ml^2\dot{\theta}_1^2 + \frac{1}{2}ml^2\dot{\theta}_2^2 + 0\cdot\dot{\theta}_1\dot{\theta}_2 \implies [T] = \begin{pmatrix} ml^2 & 0 \\ 0 & ml^2 \end{pmatrix}$$
    
2.  **Menyusun Matriks $[V]$ dengan Aproksimasi Sudut Kecil ($\theta_1, \theta_2 \ll 1$):** Potensial totalnya adalah gravitasi kedua bandul ditambah energi pegas:
    
    $$V = mgl(1 - \cos\theta_1) + mgl(1 - \cos\theta_2) + \frac{1}{2}kl^2(\sin\theta_1 - \sin\theta_2)^2$$
    
    Gunakan ekspansi $1 - \cos\theta \approx \frac{1}{2}\theta^2$ dan $\sin\theta \approx \theta$:
    
    $$V \approx \frac{mgl}{2}(\theta_1^2 + \theta_2^2) + \frac{1}{2}kl^2(\theta_1^2 + \theta_2^2 - 2\theta_1\theta_2)$$
    
    _Catatan penting di kotak biru:_ suku silang $-2\theta_1\theta_2$ dipecah menjadi $-\theta_1\theta_2 - \theta_2\theta_1$ agar terbagi rata ke elemen $(1,2)$ dan $(2,1)$ sehingga matriks $[V]$ tetap **simetris**:
    
    $$[V] = \begin{pmatrix} mgl + kl^2 & -kl^2 \\ -kl^2 & mgl + kl^2 \end{pmatrix}$$
    
3.  **Determinan Sekuler:**
    
    $$\begin{vmatrix} mgl + kl^2 - ml^2\omega^2 & -kl^2 \\ -kl^2 & mgl + kl^2 - ml^2\omega^2 \end{vmatrix} = 0$$
    

### 4. Frekuensi Normal & Mode Normalnya (`image_68652a` / Papan ke-7)

Dari determinan di atas diperoleh $(mgl + kl^2 - ml^2\omega^2)^2 - k^2 l^4 = 0$, yang menghasilkan dua frekuensi normal:

$$\omega_1 = \sqrt{\frac{g}{l}}, \qquad \omega_2 = \sqrt{\frac{g}{l} + \frac{2k}{m}}$$

-   **Mencari Vektor Eigen & Normalisasi:** Untuk $\omega_1 = \sqrt{g/l}$, substitusi ke $([V] - \omega_1^2[T])[a] = 0$ memberi $a_{11} - a_{21} = 0 \implies a_{11} = a_{21} = a_1$. Dengan syarat normalisasi $[a_1]^t [T] [a_1] = 1$:
    
    $$2ml^2 a_1^2 = 1 \implies a_1 = \frac{1}{\sqrt{2ml^2}}$$
    
    Dengan cara yang sama untuk $\omega_2$, diperoleh kedua vektor eigen ternormalisasi dan matriks modal $[A]$:
    
    $$[a_1] = \frac{1}{\sqrt{2ml^2}}\begin{pmatrix} 1 \\ 1 \end{pmatrix}, \qquad [a_2] = \frac{1}{\sqrt{2ml^2}}\begin{pmatrix} 1 \\ -1 \end{pmatrix}, \qquad [A] = \frac{1}{\sqrt{2ml^2}}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$$
    

SVG

-   **Koordinat Normal ($\xi_1$):** Di pojok kanan bawah, jika didefinisikan koordinat normal $\xi_1(t) = \vert{}C_1\vert{}\cos(\omega_1 t + \delta_1)$, maka gerak kedua bandul pada mode 1 adalah:
    
    $$\theta_{11} = \frac{1}{\sqrt{2ml^2}}\xi_1, \qquad \theta_{21} = \frac{1}{\sqrt{2ml^2}}\xi_1$$
    
    _(Catatan kecil pada tulisan papan: di matriks tengah bawah `image_68652a` tertulis $-kl$ karena tanda kuadrat $l^2$ sempat terlewat saat menyalin, namun hasil akhirnya $a_{11} = a_{21}$ tetap tepat).

Untuk mengubah fungsi skalar Lagrangian $L$ menjadi persamaan karakteristik eigen $\det([V] - \omega^2[T]) = 0$, ada **4 jembatan transformasi** yang dilalui secara berurutan:

  

SVG

Berikut detail matematis dan alasan di balik setiap langkahnya:

  

### Langkah 1: Menyusun Matriks $[T]$ dan $[V]$ dari Lagrangian $L$

Setelah melakukan aproksimasi osilasi kecil di sekitar titik kesetimbangan, energi kinetik $T$ dan potensial $V$ selalu berbentuk **polinomial kuadratik murni** (hanya berisi suku $\dot{\eta}_i\dot{\eta}_j$ dan $\eta_i\eta_j$):

  

$$L = T - V = \frac{1}{2}\sum_{i,j} T_{ij}\dot{\eta}_i\dot{\eta}_j - \frac{1}{2}\sum_{i,j} V_{ij}\eta_i\eta_j$$

Secara praktis, cara membaca elemen matriks $[T]$ dan $[V]$ langsung dari ekspresi $L$ adalah:

  

-   **Elemen diagonal ($T_{ii}$ atau $V_{ii}$):** ambil koefisien di depan $\dot{\eta}_i^2$ (atau $\eta_i^2$), lalu **kalikan $2$** (untuk menyerap faktor $\frac{1}{2}$).
    
-   **Elemen luar diagonal ($T_{ij}$ atau $V_{ij}$ dengan $i \neq j$):** dalam penjumlahan $\sum_{i,j}$, suku silang muncul dua kali ($T_{ij}\dot{\eta}_i\dot{\eta}_j + T_{ji}\dot{\eta}_j\dot{\eta}_i$). Karena kita memilih matriks simetris ($T_{ij} = T_{ji}$), maka nilainya adalah **sama persis** dengan koefisien $\dot{\eta}_i\dot{\eta}_j$ setelah dikali $2$ dibagi $2$—alias **setengah dari koefisien total** $\dot{\eta}_i\dot{\eta}_j$ jika faktor $\frac{1}{2}$ sudah ditarik keluar (contohnya pada papan 6: $-2kl^2\theta_1\theta_2$ di dalam $\frac{1}{2}(\dots)$ menjadi $-kl^2$ di posisi $(1,2)$ dan $-kl^2$ di posisi $(2,1)$).
    

Dengan begitu, $L$ dapat ditulis ringkas dalam bentuk perkalian matriks:

  

$$L = \frac{1}{2}\dot{\bar{\eta}}^t [T]\dot{\bar{\eta}} - \frac{1}{2}\bar{\eta}^t [V]\bar{\eta}$$

### Langkah 2: Mengubah Skalar $L$ menjadi Persamaan Gerak Matriks

Terapkan persamaan Euler-Lagrange untuk setiap koordinat $\eta_k$ ($k = 1, \dots, n$):

  

$$\frac{d}{dt}\left(\frac{\partial L}{\partial \dot{\eta}_k}\right) - \frac{\partial L}{\partial \eta_k} = 0$$

Mengapa faktor $\frac{1}{2}$ menghilang saat diturunkan? Perhatikan turunan $\frac{\partial V}{\partial \eta_k}$:

  

$$\frac{\partial}{\partial \eta_k}\left(\frac{1}{2}\sum_{i,j} V_{ij}\eta_i\eta_j\right) = \frac{1}{2}\sum_j V_{kj}\eta_j + \frac{1}{2}\sum_i V_{ik}\eta_i$$

Karena $V_{ik} = V_{ki}$ (simetris) dan $i, j$ hanyalah indeks dummy penjumlahan, kedua suku itu identik dan bergabung menghilangkan $\frac{1}{2}$:

  

$$\frac{\partial L}{\partial \eta_k} = -\sum_i V_{ki}\eta_i, \qquad \text{dan dengan cara sama:} \quad \frac{\partial L}{\partial \dot{\eta}_k} = \sum_i T_{ki}\dot{\eta}_i$$

Substitusi ke Euler-Lagrange memberi $n$ persamaan diferensial linear terkopel:

  

$$\sum_i T_{ki}\ddot{\eta}_i + \sum_i V_{ki}\eta_i = 0 \quad \Longleftrightarrow \quad [T]\ddot{\bar{\eta}} + [V]\bar{\eta} = 0$$

### Langkah 3: Menghilangkan Turunan Waktu dengan _Ansatz_ Harmonik

Persamaan $[T]\ddot{\bar{\eta}} + [V]\bar{\eta} = 0$ masih berupa **persamaan diferensial** karena ada $\ddot{\bar{\eta}}$. Untuk mengubahnya menjadi **persamaan aljabar nilai eigen**, kita masukkan tebakan solusi (_ansatz_) di mana seluruh koordinat berosilasi dengan frekuensi tunggal $\omega$ yang sama:

  

$$\bar{\eta}(t) = [a]\,e^{-i\omega t}$$

Ketika diturunkan dua kali terhadap waktu, operator $\frac{d^2}{dt^2}$ berubah menjadi perkalian skalar $-\omega^2$:

  

$$\ddot{\bar{\eta}}(t) = -\omega^2 [a]\,e^{-i\omega t}$$

Masukkan ke persamaan gerak:

  

$$-\omega^2 [T][a]\,e^{-i\omega t} + [V][a]\,e^{-i\omega t} = 0$$

Karena $e^{-i\omega t} \neq 0$, kita bisa membagi kedua ruas dengannya dan memfaktorkan $[a]$:

  

$$\left([V] - \omega^2[T]\right)[a] = 0$$

Bentuk $[V][a] = \omega^2[T][a]$ inilah **masalah nilai eigen tergeneralisasi** (_generalized eigenvalue problem_), dengan $\omega^2$ sebagai nilai eigen dan $[a]$ sebagai vektor eigen.

  

### Langkah 4: Syarat Determinan (Persamaan Karakteristik)

Persamaan $\left([V] - \omega^2[T]\right)[a] = 0$ adalah sistem persamaan linear homogen ($M[a] = 0$).

  

-   Jika matriks $M = [V] - \omega^2[T]$ memiliki invers ($M^{-1}$), kita bisa mengalikan kedua ruas dengan $M^{-1}$ sehingga memaksa $[a] = M^{-1}0 = 0$. Artinya sistem hanya diam (solusi trivial).
    
-   Agar sistem **benar-benar berosilasi** ($[a] \neq 0$), matriks $M$ **tidak boleh memiliki invers** (singular). Syarat mutlaknya adalah determinannya harus nol:
    
    $$\det\left([V] - \omega^2[T]\right) = 0$$
    

Inilah **persamaan karakteristik** (atau persamaan sekuler) yang menghasilkan frekuensi-frekuensi alami $\omega_l$ sistem.


Untuk mendapatkan energi kinetik $T$ dan matriks $[T]$ dari dua bandul tergandeng pegas, kita turunkan langsung dari posisi Kartesius masing-masing massa:

  

### 1. Menentukan Energi Kinetik $T$ dari Koordinat Posisi

Misalkan titik gantung bandul 1 berada di $(0, 0)$ dan titik gantung bandul 2 berada di $(d, 0)$, masing-masing dengan panjang tali tetap $l$ dan massa $m$ (pegas dianggap tak bermassa sehingga tidak menyumbang energi kinetik).

  

Posisi masing-masing massa saat menyimpang sejauh sudut $\theta_1$ dan $\theta_2$ dari garis vertikal adalah:

  

$$x_1 = l\sin\theta_1, \qquad y_1 = -l\cos\theta_1$$

$$x_2 = d + l\sin\theta_2, \qquad y_2 = -l\cos\theta_2$$

Turunkan terhadap waktu $t$ menggunakan aturan rantai ($l$ dan $d$ konstan) untuk memperoleh komponen kecepatan:

  

$$\dot{x}_i = l\cos\theta_i\,\dot{\theta}_i, \qquad \dot{y}_i = l\sin\theta_i\,\dot{\theta}_i \qquad (i = 1, 2)$$

Kuadrat kelajuan masing-masing bandul adalah:

  

$$v_i^2 = \dot{x}_i^2 + \dot{y}_i^2 = l^2\dot{\theta}_i^2\left(\cos^2\theta_i + \sin^2\theta_i\right) = l^2\dot{\theta}_i^2$$

_(Secara fisis: karena panjang tali $l$ kaku, kecepatan massa selalu tegak lurus tali dengan besar $v_i = l\dot{\theta}_i$.)_

  

Maka energi kinetik total sistem adalah:

  

$$T = \frac{1}{2}m v_1^2 + \frac{1}{2}m v_2^2 = \frac{1}{2}ml^2\dot{\theta}_1^2 + \frac{1}{2}ml^2\dot{\theta}_2^2$$

_(Perhatikan bahwa untuk sistem ini, koefisien di depan $\dot{\theta}_i^2$ sudah konstan dan tidak bergantung pada $\theta_1, \theta_2$. Jadi, tidak ada suku orde tinggi $\eta_k\dot{\eta}_i\dot{\eta}_j$ yang perlu dibuang saat masuk ke aproksimasi osilasi kecil.)_

  

### 2. Mengubah $T$ menjadi Matriks $[T]$

Bentuk umum energi kinetik untuk 2 derajat kebebasan dalam formulasi matriks adalah:

  

$$T = \frac{1}{2}\dot{\bar{\theta}}^t [T]\dot{\bar{\theta}} = \frac{1}{2}\begin{pmatrix} \dot{\theta}_1 & \dot{\theta}_2 \end{pmatrix} \begin{pmatrix} T_{11} & T_{12} \\ T_{21} & T_{22} \end{pmatrix} \begin{pmatrix} \dot{\theta}_1 \\ \dot{\theta}_2 \end{pmatrix}$$

Jika perkalian matriksnya dijabarkan:

  

$$T = \frac{1}{2}\left(T_{11}\dot{\theta}_1^2 + T_{12}\dot{\theta}_1\dot{\theta}_2 + T_{21}\dot{\theta}_2\dot{\theta}_1 + T_{22}\dot{\theta}_2^2\right)$$

Sekarang, cocokkan koefisiennya satu per satu dengan hasil kita tadi, $T = \frac{1}{2}\left(ml^2\dot{\theta}_1^2 + ml^2\dot{\theta}_2^2 + 0\cdot\dot{\theta}_1\dot{\theta}_2 + 0\cdot\dot{\theta}_2\dot{\theta}_1\right)$:

  

-   $T_{11} = ml^2$
    
-   $T_{22} = ml^2$
    
-   $T_{12} = T_{21} = 0$ (tidak ada suku silang $\dot{\theta}_1\dot{\theta}_2$)
    

Sehingga diperoleh matriks energi kinetik:

  

$$[T] = \begin{pmatrix} ml^2 & 0 \\ 0 & ml^2 \end{pmatrix}$$

_(Cara cepat lain yang setara: elemen matriksnya selalu bisa dihitung lewat turunan parsial kedua di titik kesetimbangan, $T_{ij} = \left.\frac{\partial^2 T}{\partial \dot{\theta}_i \partial \dot{\theta}_j}\right\vert{}_{\theta^0}$.)_

  

**Mengapa $[T]$ di sini berbentuk diagonal?**

Karena titik gantung kedua bandul terpisah dan tetap, kecepatan bandul 1 hanya bergantung pada $\dot{\theta}_1$ dan kecepatan bandul 2 hanya bergantung pada $\dot{\theta}_2$. Keduanya hanya saling memengaruhi lewat pegas di energi potensial $[V]$. Jika sistemnya berupa **bandul ganda (_double pendulum_)**—di mana posisi massa kedua bergantung pada posisi massa pertama—barulah muncul suku silang $\dot{\theta}_1\dot{\theta}_2$ dan elemen luar diagonal $T_{12} \neq 0$.

Untuk mendapatkan energi kinetik $T$ dan matriks $[T]$ dari dua bandul tergandeng pegas, kita turunkan langsung dari posisi Kartesius masing-masing massa:

  

### 1. Menentukan Energi Kinetik $T$ dari Koordinat Posisi

Misalkan titik gantung bandul 1 berada di $(0, 0)$ dan titik gantung bandul 2 berada di $(d, 0)$, masing-masing dengan panjang tali tetap $l$ dan massa $m$ (pegas dianggap tak bermassa sehingga tidak menyumbang energi kinetik).

  

Posisi masing-masing massa saat menyimpang sejauh sudut $\theta_1$ dan $\theta_2$ dari garis vertikal adalah:

  

$$x_1 = l\sin\theta_1, \qquad y_1 = -l\cos\theta_1$$

$$x_2 = d + l\sin\theta_2, \qquad y_2 = -l\cos\theta_2$$

Turunkan terhadap waktu $t$ menggunakan aturan rantai ($l$ dan $d$ konstan) untuk memperoleh komponen kecepatan:

  

$$\dot{x}_i = l\cos\theta_i\,\dot{\theta}_i, \qquad \dot{y}_i = l\sin\theta_i\,\dot{\theta}_i \qquad (i = 1, 2)$$

Kuadrat kelajuan masing-masing bandul adalah:

  

$$v_i^2 = \dot{x}_i^2 + \dot{y}_i^2 = l^2\dot{\theta}_i^2\left(\cos^2\theta_i + \sin^2\theta_i\right) = l^2\dot{\theta}_i^2$$

_(Secara fisis: karena panjang tali $l$ kaku, kecepatan massa selalu tegak lurus tali dengan besar $v_i = l\dot{\theta}_i$.)_

  

Maka energi kinetik total sistem adalah:

  

$$T = \frac{1}{2}m v_1^2 + \frac{1}{2}m v_2^2 = \frac{1}{2}ml^2\dot{\theta}_1^2 + \frac{1}{2}ml^2\dot{\theta}_2^2$$

_(Perhatikan bahwa untuk sistem ini, koefisien di depan $\dot{\theta}_i^2$ sudah konstan dan tidak bergantung pada $\theta_1, \theta_2$. Jadi, tidak ada suku orde tinggi $\eta_k\dot{\eta}_i\dot{\eta}_j$ yang perlu dibuang saat masuk ke aproksimasi osilasi kecil.)_

  

### 2. Mengubah $T$ menjadi Matriks $[T]$

Bentuk umum energi kinetik untuk 2 derajat kebebasan dalam formulasi matriks adalah:

  

$$T = \frac{1}{2}\dot{\bar{\theta}}^t [T]\dot{\bar{\theta}} = \frac{1}{2}\begin{pmatrix} \dot{\theta}_1 & \dot{\theta}_2 \end{pmatrix} \begin{pmatrix} T_{11} & T_{12} \\ T_{21} & T_{22} \end{pmatrix} \begin{pmatrix} \dot{\theta}_1 \\ \dot{\theta}_2 \end{pmatrix}$$

Jika perkalian matriksnya dijabarkan:

  

$$T = \frac{1}{2}\left(T_{11}\dot{\theta}_1^2 + T_{12}\dot{\theta}_1\dot{\theta}_2 + T_{21}\dot{\theta}_2\dot{\theta}_1 + T_{22}\dot{\theta}_2^2\right)$$

Sekarang, cocokkan koefisiennya satu per satu dengan hasil kita tadi, $T = \frac{1}{2}\left(ml^2\dot{\theta}_1^2 + ml^2\dot{\theta}_2^2 + 0\cdot\dot{\theta}_1\dot{\theta}_2 + 0\cdot\dot{\theta}_2\dot{\theta}_1\right)$:

  

-   $T_{11} = ml^2$
    
-   $T_{22} = ml^2$
    
-   $T_{12} = T_{21} = 0$ (tidak ada suku silang $\dot{\theta}_1\dot{\theta}_2$)
    

Sehingga diperoleh matriks energi kinetik:

  

$$[T] = \begin{pmatrix} ml^2 & 0 \\ 0 & ml^2 \end{pmatrix}$$

_(Cara cepat lain yang setara: elemen matriksnya selalu bisa dihitung lewat turunan parsial kedua di titik kesetimbangan, $T_{ij} = \left.\frac{\partial^2 T}{\partial \dot{\theta}_i \partial \dot{\theta}_j}\right\vert{}_{\theta^0}$.)_

  

**Mengapa $[T]$ di sini berbentuk diagonal?**

Karena titik gantung kedua bandul terpisah dan tetap, kecepatan bandul 1 hanya bergantung pada $\dot{\theta}_1$ dan kecepatan bandul 2 hanya bergantung pada $\dot{\theta}_2$. Keduanya hanya saling memengaruhi lewat pegas di energi potensial $[V]$. Jika sistemnya berupa **bandul ganda (_double pendulum_)**—di mana posisi massa kedua bergantung pada posisi massa pertama—barulah muncul suku silang $\dot{\theta}_1\dot{\theta}_2$ dan elemen luar diagonal $T_{12} \neq 0$.

Berikut 3 contoh soal **Osilasi Kecil** (berurutan dari 1D, 2D dengan kopling di $[V]$, hingga 2D dengan kopling di $[T]$) beserta penyelesaian langkah demi langkahnya:

  

### Soal 1 (Kasus 1D): Osilasi Kecil dalam Potensial Molekuler

Sebuah partikel bermassa $m$ bergerak dalam 1 dimensi ($x \gt 0$) di bawah pengaruh energi potensial:

  

$$V(x) = V_0\left(\frac{a^2}{x^2} - \frac{2a}{x}\right)$$

dengan $V_0 \gt 0$ dan $a \gt 0$. Tentukan titik kesetimbangan stabil $x_0$ serta frekuensi sudut osilasi kecil $\omega$ di sekitar titik tersebut.

  

**Penyelesaian:**

  

1.  **Cari titik kesetimbangan ($\frac{dV}{dx} = 0$):**
    
    $$\frac{dV}{dx} = V_0\left(-\frac{2a^2}{x^3} + \frac{2a}{x^2}\right) = \frac{2aV_0}{x^3}\left(x - a\right) = 0 \implies x_0 = a$$
    
2.  **Uji kestabilan & hitung $V_{xx} = \left.\frac{d^2V}{dx^2}\right\vert{}_{x_0}$:**
    
    $$\frac{d^2V}{dx^2} = V_0\left(\frac{6a^2}{x^4} - \frac{4a}{x^3}\right) \implies V_{xx} = \left.\frac{d^2V}{dx^2}\right\vert{}_{x=a} = V_0\left(\frac{6}{a^2} - \frac{4}{a^2}\right) = \frac{2V_0}{a^2} \gt 0$$
    
    Karena $V_{xx} \gt 0$, maka $x_0 = a$ adalah titik kesetimbangan stabil.
    
3.  **Lagrangian untuk simpangan kecil $\eta = x - a$ ($\eta \ll a$):**
    
    $$L = \frac{1}{2}m\dot{\eta}^2 - \frac{1}{2}V_{xx}\eta^2 = \frac{1}{2}m\dot{\eta}^2 - \frac{V_0}{a^2}\eta^2$$
    
4.  **Frekuensi sudut osilasi kecil:**
    
    $$m\ddot{\eta} + \frac{2V_0}{a^2}\eta = 0 \implies \omega = \sqrt{\frac{V_{xx}}{m}} = \sqrt{\frac{2V_0}{m a^2}}$$
    

### Soal 2 (Kasus 2D, Kopling di $[V]$): Dua Massa dengan Tiga Pegas

Dua benda bermassa sama $m$ terletak di atas lantai horizontal licin dan dihubungkan ke dua dinding tetap oleh tiga pegas: pegas kiri dan kanan berkonstanta $k$, sedangkan pegas tengah yang menghubungkan kedua massa berkonstanta $k'$.

Tentukan matriks $[T]$, matriks $[V]$, frekuensi normal $\omega_1, \omega_2$, serta vektor eigen ternormalisasi $[a_1], [a_2]$.

  

**Penyelesaian:**

  

1.  **Susun $T$ dan $V$ (misalkan simpangan dari kesetimbangan adalah $x_1$ dan $x_2$):**
    
    $$T = \frac{1}{2}m\dot{x}_1^2 + \frac{1}{2}m\dot{x}_2^2$$
    
    $$V = \frac{1}{2}kx_1^2 + \frac{1}{2}k'(x_2 - x_1)^2 + \frac{1}{2}kx_2^2 = \frac{1}{2}\left[(k+k')x_1^2 + (k+k')x_2^2 - 2k'x_1x_2\right]$$
    
2.  **Baca matriks $[T]$ dan $[V]$:**
    
    $$[T] = \begin{pmatrix} m & 0 \\ 0 & m \end{pmatrix}, \qquad [V] = \begin{pmatrix} k+k' & -k' \\ -k' & k+k' \end{pmatrix}$$
    
3.  **Selesaikan persamaan karakteristik $\det([V] - \omega^2[T]) = 0$:**
    
    $$\begin{vmatrix} k+k'-m\omega^2 & -k' \\ -k' & k+k'-m\omega^2 \end{vmatrix} = 0 \implies (k+k'-m\omega^2)^2 - k'^2 = 0$$
    
    Diperoleh dua nilai eigen:
    
    -   $m\omega_1^2 = k + k' - k' = k \implies \omega_1 = \sqrt{\frac{k}{m}}$ (mode sefase)
        
    -   $m\omega_2^2 = k + k' + k' = k + 2k' \implies \omega_2 = \sqrt{\frac{k + 2k'}{m}}$ (mode berlawanan fase)
        
4.  **Cari vektor eigen & normalisasi ($[a_l]^t[T][a_l] = 1$):**
    
    -   Untuk $\omega_1^2 = k/m$: $k'a_{11} - k'a_{21} = 0 \implies a_{11} = a_{21} = c$. Syarat normalisasi $m(c^2 + c^2) = 1 \implies c = \frac{1}{\sqrt{2m}}$.
        
    -   Untuk $\omega_2^2 = (k+2k')/m$: $-k'a_{12} - k'a_{22} = 0 \implies a_{22} = -a_{12}$.
        
        $$[a_1] = \frac{1}{\sqrt{2m}}\begin{pmatrix} 1 \\ 1 \end{pmatrix}, \qquad [a_2] = \frac{1}{\sqrt{2m}}\begin{pmatrix} 1 \\ -1 \end{pmatrix}$$
        

### Soal 3 (Kasus 2D, Kopling di $[T]$): Kereta dengan Bandul di Bawahnya

Sebuah kereta bermassa $M$ dapat bergerak bebas di rel horizontal licin (koordinat $x$). Di bagian bawah kereta tergantung sebuah bandul sederhana bermassa $m$ dan panjang tali $l$ yang menyimpang sebesar sudut $\theta$ dari garis vertikal. Tentukan matriks $[T]$, matriks $[V]$, dan frekuensi-frekuensi normalnya untuk osilasi kecil ($\theta \ll 1$).

  

**Penyelesaian:**

1.  **Posisi dan kecepatan masing-masing massa:**
    
    -   Kereta: $x_M = x, \ y_M = 0 \implies v_M^2 = \dot{x}^2$
        
    -   Bandul: $x_m = x + l\sin\theta, \ y_m = -l\cos\theta \implies \dot{x}_m = \dot{x} + l\cos\theta\,\dot{\theta}, \ \dot{y}_m = l\sin\theta\,\dot{\theta}$
        
        $$v_m^2 = \dot{x}_m^2 + \dot{y}_m^2 = \dot{x}^2 + 2l\cos\theta\,\dot{x}\dot{\theta} + l^2\dot{\theta}^2$$
        
2.  **Aproksimasi osilasi kecil di sekitar $\theta_0 = 0$ ($\cos\theta \approx 1 - \frac{1}{2}\theta^2$):** Pada $T$, evaluasi $\cos\theta$ di $\theta_0 = 0$ ($\cos 0 = 1$), sedangkan suku $-\frac{1}{2}\theta^2\dot{x}\dot{\theta}$ berorde ke-4 sehingga diabaikan:
    
    $$T \approx \frac{1}{2}(M + m)\dot{x}^2 + ml\dot{x}\dot{\theta} + \frac{1}{2}ml^2\dot{\theta}^2$$
    
    $$V = mgl(1 - \cos\theta) \approx \frac{1}{2}mgl\theta^2$$
    
3.  **Baca matriks $[T]$ dan $[V]$:** Perhatikan koefisien suku silang $+ml\dot{x}\dot{\theta}$ terbagi rata menjadi $\frac{1}{2}(ml\dot{x}\dot{\theta} + ml\dot{\theta}\dot{x})$:
    
    $$[T] = \begin{pmatrix} M+m & ml \\ ml & ml^2 \end{pmatrix}, \qquad [V] = \begin{pmatrix} 0 & 0 \\ 0 & mgl \end{pmatrix}$$
    
4.  **Selesaikan persamaan karakteristik $\det([V] - \omega^2[T]) = 0$:**
    
    $$\begin{vmatrix} -(M+m)\omega^2 & -ml\omega^2 \\ -ml\omega^2 & mgl - ml^2\omega^2 \end{vmatrix} = 0$$
    
    $$-(M+m)\omega^2(mgl - ml^2\omega^2) - m^2l^2\omega^4 = 0$$
    
    $$\omega^2\left[Mml^2\omega^2 - (M+m)mgl\right] = 0$$
    
    Diperoleh dua frekuensi normal:
    
    -   $\omega_1 = 0$ (mode gerak translasi bebas seluruh sistem karena tidak ada pegas yang menahan kereta).
        
    -   $\omega_2 = \sqrt{\frac{(M+m)g}{Ml}}$ (mode osilasi relatif antara kereta dan bandul—perhatikan bahwa jika $M \to \infty$, kereta diam dan $\omega_2 \to \sqrt{g/l}$).

Untuk **osilator pegas sederhana**, fungsi pembangkit yang paling umum dipakai adalah **$F_1(q, Q)$**.

Alasannya bukan tebakan acak, melainkan datang langsung dari bentuk Hamiltoniannya:


$$H = \frac{p^2}{2m} + \frac{1}{2}kq^2 = \frac{p^2}{2m} + \frac{1}{2}m\omega^2 q^2 \qquad \left(\omega = \sqrt{\frac{k}{m}}\right)$$

---

### 1. Kenapa Memilih $F_1(q, Q)$?

Perhatikan bahwa $H$ berbentuk penjumlahan dua kuadrat: $p^2 + (m\omega q)^2$. Di trigonometri, penjumlahan dua kuadrat yang hilang variabel sudutnya adalah $\cos^2 Q + \sin^2 Q = 1$.

Kita ingin mengubah $(q, p)$ menjadi $(Q, P)$ sehingga:


$$q \propto \sin Q \quad \text{dan} \quad p \propto m\omega \cos Q$$


Jika keduanya dibagi, faktor skalanya saling mencoret dan menyisakan hubungan langsung antara **$p, q,$ dan $Q$**:


$$\frac{p}{m\omega q} = \frac{\cos Q}{\sin Q} = \cot Q \implies p = m\omega q \cot Q$$

Karena kita punya hubungan $p$ dalam variabel $(q, Q)$, maka fungsi pembangkit yang paling pas dipakai adalah **$F_1(q, Q)$** (sebab aturannya $p = \frac{\partial F_1}{\partial q}$). Dengan mengintegralkan $p$ terhadap $q$, kita peroleh:


$$F_1(q, Q) = \frac{1}{2}m\omega q^2 \cot Q$$

---

### 2. Menurunkan Transformasi $(q, p) \leftrightarrow (Q, P)$

Gunakan dua persamaan untuk $F_1$:

1. **Dari $p = \frac{\partial F_1}{\partial q}$:**

$$p = m\omega q \cot Q$$


2. **Dari $P = -\frac{\partial F_1}{\partial Q}$:**

$$P = -\frac{1}{2}m\omega q^2 \left(-\frac{1}{\sin^2 Q}\right) = \frac{m\omega q^2}{2\sin^2 Q}$$



Dari persamaan kedua, kita dapatkan $q$ dalam variabel baru $(Q, P)$:


$$q = \sqrt{\frac{2P}{m\omega}}\sin Q$$


Masukkan $q$ ini ke persamaan pertama untuk mendapatkan $p$:


$$p = m\omega \left(\sqrt{\frac{2P}{m\omega}}\sin Q\right)\frac{\cos Q}{\sin Q} = \sqrt{2m\omega P}\cos Q$$

*(Bonus: kamu bisa cek cepat pakai Kurung Poisson $\{q, p\}_{Q,P} = 1$, pasti terpenuhi!)*

---

### 3. Menyelesaikan Gerak Tanpa Persamaan Diferensial Orde 2

Karena $F_1$ tidak mengandung waktu $t$ secara eksplisit ($\frac{\partial F_1}{\partial t} = 0$), Hamiltonian barunya adalah $K = H$:


$$K(Q, P) = \frac{2m\omega P \cos^2 Q}{2m} + \frac{1}{2}m\omega^2 \left(\frac{2P}{m\omega}\sin^2 Q\right) = \omega P\left(\cos^2 Q + \sin^2 Q\right) = \omega P$$

Lihat betapa sederhananya $K = \omega P$! Variabel $Q$ benar-benar hilang (koordinat siklik). Sekarang masukkan ke Persamaan Kanonik Hamilton:

1. $\dot{P} = -\frac{\partial K}{\partial Q} = 0 \implies P = \text{konstan} = \frac{E}{\omega}$ (karena $K = E$ energi total).
2. $\dot{Q} = \frac{\partial K}{\partial P} = \omega \implies Q(t) = \omega t + \phi$ (dengan $\phi$ konstanta fase awal).

Terakhir, kembalikan ke $q(t)$:


$$q(t) = \sqrt{\frac{2(E/\omega)}{m\omega}}\sin(\omega t + \phi) = \sqrt{\frac{2E}{k}}\sin(\omega t + \phi)$$

Jadi dengan memilih $F_1(q, Q) = \frac{1}{2}m\omega q^2 \cot Q$, masalah osilator pegas selesai murni lewat aljabar sederhana.
