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

### Fonksiyonların Büyüme hızı yavaştan hızlıya doğru
* 1, log n, n, n log n, n^2, n^3, 2^n, n!, n^n