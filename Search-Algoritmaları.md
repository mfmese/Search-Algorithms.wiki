# Algoritma Nedir
*  Algoritmalar yazılırken ya zamandan yada alandan kazanç sağlamaktadırlar.
*  Algoritma karmaşıklık ve büyüme durumu BigO ile ölçülmektedir.

# Arama Algoritma Türleri
## Linear Search
* Tüm elemanlar teker teker aranır. 
* Çok büyük verilerde arama çok zaman alabilmektedir.

## Binary Search
* Aramada ciddi zamandan performans sağlar. özellikle büyük veriler içeren dizilerde.
* Elemanlarının sıralı olması gerekmektedir
* log n zamanda veriyi search edebilmektedir.
* Her defasında veriyi bulabilmek için diziyi 2 ye bölerek ilerler. Bu sayede arama alanını daraltır.

## Quick Sort
* Parçala fethet mantığı ile yapılıyor
* 2 adet pointer bulunur dizinin başında ve sonunda bulunur. Ayrıca pivot noktası bulunur. Pivot noktası genelde ilk başta bulunan eleman olur. 
* pointerlar üzerindeki verileri birbirleri ile sürekli kıyaslarız pivot elemanından küçük olan sol gruba büyük olan ise sağdaki gruba yerleştirilir.
*  Sol ve sağdaki pointerlar aynı yeri gösterdiklerinde pivot elemanı ortaya yerleştirilir.
* Maliyet Sıralama Performansı 
* * Dizileri parçalama maliyeti O(n)
* * Kaç adımda tek elemana ineceği O(log2n)
* * Ortalama beklenen performans nlogn dir. 
* * En kötü durumda yani parçalama yapılamıyorsa O(n^2) dir.
* * En iyi durumda ise O(n) dir.

### Fonksiyonların Büyüme hızı yavaştan hızlıya doğru
* 1, log n, n, n log n, n^2, n^3, 2^n, n!, n^n