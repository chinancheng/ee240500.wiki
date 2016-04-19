# Lab7 Preview Report 
### Topics
* Source code debugger  
* System emulator (e.g., QEMU)  


### Source code debugger  
* **Introduction**   
       
**Source code debugger**  
debugger顧名思義就是除錯器，而 Source code debugger 也就是 source-level debugger，其可以顯示出原始碼哪個位置發生錯誤。  
**GNU**   
GNU是一個自由作業系統，其內容軟體完全以GPL(一個被廣泛使用的自由軟體授權條款)方式釋出。支援平台有很多，ARM也其中一。
**gdb**  
gdb全名為 GNU Debugger，主要是GNU系統中的偵錯器，具有移攜性，經過移攜需求的調修與重新編譯，在現今很多的類UNIX作業系統上都可以使用GDB。GDB所能支援除錯的程式語言有C、C++、Pascal以及FORTRAN。   
**gdbserver**    
該程式能夠與另一端的GDB程式溝通，可以利用Serial Cable 或是支援TCP/IP協定傳輸的網路，在TCP/IP網路及協定上加上傳輸GDB專有的除錯操作用通訊協定，就能執行遠端偵錯。  
* **Related parts of our lab**  
此次的lab 一開始便是在lab6 所做出來的rootfs 上安裝許多package，其中包含 gdb, gdbserver。並利用gdb command 來對helloworld 進行 debug。後面也會利用gdbserver 在Nitrogen6X 上進行遠端debug。      
* **Questions about the topic or our lab**  
目前無    
### System emulator     
* **Introduction**     
 
**emulator**  
emulator即為模擬器，透過軟體模擬硬體處理器的功能和指令系統的程式使一個平台上的系統能夠執行其他平台上的軟體。  
**OProfile**  
OProfile是Linux內核支援的一種效能分析機制。Oprofile可以幫助用戶識別諸如循環的展開、高速緩存的使用率低、低效的類型轉換和冗餘操作、錯誤預測轉移等問題。  
**QEMU**  
QEMU是一套模擬處理器的自由軟體，具有高速度及跨平台的特性。其有User mode(啟動為不同中央處理器編譯的Linux程式)跟System mode(模擬整個電腦系統，包括中央處理器及其他週邊裝置，方便系統源代碼進行測試及除錯工作。)兩種模式。  
  
* **Related parts of our lab**  
利用QEMU來模擬arm系統，在上面執行經過cross-compile 的helloworld程式，並利用gdbserver 來進行遠端debug。  
* **Questions about the topic or our lab**  
目前無  