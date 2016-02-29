# Lab3 Preview Report 
### Topics
* Cross-compiler tool chains
* CMake

### Cross-compiler tool chains
* **Introduction**  
Cross-compiler 即為交叉編譯器，就是在現在的系統平台下產生另一個系統平台下能執行的程式的編譯器。例如：在WINDOWS PC主機產生能在ANDORID 手機上執行的程式。而在嵌入式系統上，則要利用x86 PC主機產生能在嵌入式主機上能執行的程式，以此來彌補大多數嵌入式系統主機資源較少，運算較慢或是沒有軟體開發環境的問題。

* **Related parts of our lab**  
本次實驗一開始就是要安裝 ARM GCC (cross-compiler tool chain for Nitrogen6X)，再利用helloworld程式去測試 ARM GCC 是否能正確cross-compile(是否能正確在 Nitrogen6X board上執行經過cross-compile的 helloworld程式)。  
  
* **Questions about the topic or our lab**  
自訂指令 PRJROOT 和 PRJSRC 除了能減少打一長串目錄的時間外，還有其他特別的意義讓我們特別去自訂？

### CMake
* **Introduction**  
CMake 是「cross platform make」的縮寫，為開放原始碼的跨平台的自動化建置系統。CMake 最大的特色就是依照平台、編譯器產生標準的建構檔(而非執行檔)，然後再依一般的建置方式使用。
 
* **Related parts of our lab**  
本次實驗將透過 CMake 來自動 cross-compile OpenCV。(OpenCV是一個跨平台的電腦視覺庫，使用在開發時的圖像處理、電腦視覺以及模式識別程式。) 並在 board上執行 OpenCV example。

* **Questions about the topic or our lab**  
不太了解檔案或軟體建構的過程以及建構檔的功能 