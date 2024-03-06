Welcome to the Algoritma-Struktur-Data wiki!

CHAPTER 1 :INTRODUCTION TO ALGORITHMS

Algoritma adalah sekumpolan instruksi yang dapat di gunakan untuk menyelesaikan suatu task atau suatu tugas tertentu	
Gambaaran global tentang algoritma struktur data contohnya adalah pada :binary search contoh studikampus pertamannya  adalah apabila kita mencari suatu kata pada kamus yang berawali dengan huruf k .langkah awal kita untuk mencarinnya adalah dengan cara mencari kata tersebut dari awal sampai menemukan angka yang kita cari, tetapi seperti yang kita ketahui bahwa pada kamus di di mulai dengan alfabet a-z yang mana kita tidak mungkin mencari kata yang berawal dengan k teresebut di awal dan pasti kita mulai mencariinya di pertengahan , contoh pada algoritma bionery sourch adalah apabila kita mencari suatu kata pada dictionary dan apabila kata yang kit acari tersebut terdapat pada dictionary maka  algoritma akan mengembalikan posisi dari kata tersebut dan apabila kata tersebut tidak di temukan maka binary search akan mengembalikan kata null/ kosong 
Contoh simple pencariannya (problem) ada pada saat bermain tebak angka contohnya adalah : - saya sedang memikirkan angka 1-100 dan teman saya mencoba untuk menebak angka tersebut dan setiap tebakan tersebut saya akan menjelaskan anka tersebut terlalu tinggi , terlalu rendah dan benar dan setiap angka yang salah tersebut akan saya eliminasi untuk mencari angka yang bener selanjutnya , sampai angka tersebut benar .   Tetapi yang lebih menarik dari binary search ini adalah setiap tebakan kita akan menebak nilai Tengah sehingga dapat mengeliminasi lebih bannyak contohnya angka 1-100 maka binary search akan menebak angka 50 untuk mengeliminasi setengah angka dari angka tebakan tersebut 
Contoh performa binary search ke 2 adalah apabila kita di hadapkan dalam suatu kasus yang di mana kita mencari suatu kata pada 240,000 kata di kamus untuk kondid terburuk berapa Langkah yang perlu di lakukan pada cara simple search dan binary search . untuk simple search kita memerlukan maximal Langkah adalah 240,000 langkah sedangkan pada binary search hannya memerlukan maximal 18 kata di mana kate tersebuh di ambil tengahnya setiap mencarinya contohnya dari 240,000 kata maka akan menebak pada tengahnya sehingga 120,000 kata lainnya tereliminasi dan begitu seterusya 

LOGARITHM adalah kebalikan dari exponensial/ perpangkatan contohnya 10**2 = 100 sedangkan pada logarithm adalah 	LOG 10 basis pada 100 = 2 , LOG basis 10 pada 1000=3 dan LOG basis 2 dari 8 adalah 3 
Binary search hanyya bisa di gunakan apabila list yang kita miliki telah terurut contohnya daftar kata pada kamus 
Binary search pada python 
Pertama membahas tentang len yang di mana len pertama di mulai dari 0 dan len terakhir di mulai dari – 1 . low = 0   ,   high =len (list) -1, untuk setiap tahapan pencarian akan menggunakan list tersebut dan mengembalikan kata yang ada pada list tersebut . dalam setiap literasinnya 	kita memeriksa pada setiap element di posisi tengah dengan cara mid = (low+high)/2

Kedua contohnya adalah :
# Notes
def binary_search(arr, item):
    low = 0
    high = len(arr) - 1

    while low <= high:
        mid = (low + high) // 2
        guess = arr[mid]
        if guess == item:
            return mid
        if guess > item:
            high = mid - 1
        else:
            low = mid + 1
    return None

my_list = [1, 3, 5, 7, 9, 10, 11,12,13]
print(binary_search(my_list, 12))  # => 1
print(binary_search(my_list,-1))

#Running Time 
perbandingan antara simple search dan binary search . jika simple search apabila kita memiliki 4.000.000 kata maka maximal untuk mendapatkan kata tersebut adalah 4.000.000 sedangkan pada binary search kita hannya membutuhkan maximal 32 cara . simpelnya simple search menggunakan linear time sedangkan binary search menggunakan logarithmich time .
 
Big O Notation  
Big O notation adalah notasi husus yang di gunakan untuk mendeskripsikan seberapa cepat algoritma , kali ini akan membahas bagaimana sih pengaplikasian big O notation yang dapat membantu kita membandingkan running times antar eberapa algoritma 
contoh kasus : bob di suruh oleh nasa menghitungmenggunakan algoritma yang mana yang tempat terbaik untuk mendarat di bulan di mana bob di berikan waktu hannya selama 10 detik saja , bob di mencoba untuk mengerjakannya dan menggunakan algoritma binary search yang mana hannya menggunakan waktu beberapa detik dan lebih cepat dibandingkan dengan simpel search . di mana untuk mengecek element dibutuhkan 1 milisecond , sedangkan bob memerlukan memeriksa 100 algoritma , pada saat menggunakan algoritma simpe search bob memerlukan untuk memeriksa ke 100 algoritma tersebut sedangkan menggunakan bionery serch membutuhkan 7 milisecond =Log2 100 = 7 

visualisasi big o nation : intinnya big O nation adalah menghitung algoritma operasi tersebut yang mana yang baik untuk di gunakan dan lenih cepat serta lebih baik untuk di gunakan 

Big O Nation Recap : 
jadi algoritma itu tidak di hitung menggunakan satuan detik 
