# Truthy - Falsy Value
 Truthy dan falsy merupakan sebuah istilah dalam pemrograman terkait dengan evaluasi boolean. Setiap nilai dalam Javascript mengandung nilai Truthy dan Falsy, sehingga nilai tersebut dapat dievaluasi menjadi benar atau salah.

 Setiap kali proses evaluasi boolean seperti dalam operasi logika, pernyataan kondisional, atau perulangan terdapat proses konversi nilai-nilai tersebut menjadi benar atau salah.

 ## Definisi Truthy Value
 - Nilai truthy merupakan suatu nilai yang dievaluasi kemudian menghasilkan nilai true. Semua nilai yang tidak secara eksplisit bernilai falsy adalah bernilai truth.
 
 #### Contoh truthy value:
  - Non-zero numbers: 42, -1, 3.14
  - Non-empty strings: "hello", "0", " "
  - Objects and arrays: {}, []
  - Functions: function() {}
  - Dates: new Date()
  - Symbols: Symbol()
  - BigInt values other than 0n: 10n

 ## Definisi Falsy Value
 - Nilai falsy merupakan suatu nilai yang dievaluasi kemudian menghasilkan nilai false. 
  #### Contoh falsy value :
  - false
  - 0 (nol)
  - string kosong
  - null
  - undefined
  - NaN

#
# Flowchart Looping
 ### 1. For Loop
 ```mermaid
 flowchart TD
 start@{shape: circ}
 init@{shape: rect, label: "Inisialisasi"}
 cekCon@{shape: diamond, label: "Cek kondisi"}
 state@{shape: rect, label: "statement"}
 up@{shape: rect, label: "update"}
 stop@{shape: dbl-circ}

 start-->init-->cekCon
 cekCon-->|false| stop
 cekCon-->|true| state-->up
 up-->cekCon
 ```

 ### 2. While Loop
 ```mermaid
 flowchart TD
 start@{shape: circ}
 while@{shape: diamond, }
 command@{shape: rect, }
 stop@{ shape: dbl-circ}

 start-->while
 command-->while
 while-->|true| command
 while-->|false| stop
 ```

 ### 3. Do-while Loop
 ```mermaid
 flowchart TD
 start@{shape: circ, }
 do@{shape: rect}
 command@{shape: rect, }
 while@{ shape: diamond, }
 stop@{shape: dbl-circ}

 start-->do-->command-->while
 while-->|true| command
 while-->|false| stop
 ```

# Switch Case Statement
 Switch case statement merupakan mekanisme yang dilakukan untuk mengontrol alur program dengan membuat percabangan berdasarkan proses evaluasi suatu expression. Switch akan mengeksekusi blok kode berdasarkan expression tersebut. 
 
 Switch case ini biasa digunakan sebagai alternatif dari serangkaian seleksi kondisi if-else yang terlalu panjang karena terdapat banyak kemungkinan kondisi yang dapat dicapai.

 ### Contoh Penggunaan Switch Case
  1. Menyeleksi nilai ujian seorang siswa apakah termasuk kategori nilai A+, A, B+, B, C+, C, D+, D, atau E.
  2. Memilih menu pada ATM
  3. dll