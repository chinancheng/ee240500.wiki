# Lab2 Preview Report 
### Topics
* Booting process of an embedded system board
* OS kernel and file system

### Booting process of an embedded system board
* **Introduction**  
Booting process 主要是指完成硬體啟動到進入操作系統的這段過程，透過 bootloader(啟動操作系統的程式) 來完成。嵌入式系統通常
沒有特定的 bootloader，嵌入式系統會用的 bootloader主要有armboot、redboot、blob、u-boot等等，而u-boot是現在比較常用，功能
也比較強大的bootloader。

* **Related parts of our lab**  
本次實驗主要就是在啟動嵌入式linux系統 Nitrogen6X board，一開始便是安裝 u-boot在board的快閃記憶體。過程包括下載、解壓縮、
複製到SD卡上，之後再將SD卡插到 board上，此時便可以透過連接線將board連接到電腦上，重新寫入u-boot並更新。
  
* **Questions about the topic or our lab**  
 主要是安裝程序，目前沒有問題  

### OS kernel and file system
* **Introduction**  
 OS kernel 為作業系統的核心(程式)，主要功能是在處理軟體對於資料輸出與輸入的要求，及控制程式對於部分硬體的使用權。  
 file system 即為檔案系統，是一種儲存和組織電腦資料的方法，使用檔案和樹形目錄的抽象邏輯概念去管理檔案。

* **Related parts of our lab**  
一種方法是與安裝u-boot的過程類似，也是透過下載、解壓縮、複製到SD卡上，再將SD卡插到 board上，在u-boot環境去讀取SD卡，另一種方法是在u-boot環境下利用tftpboot從host端下載檔案到board的DRAM。成功啟動登入後，進而設定與確認與board的網路連接。

* **Questions about the topic or our lab**  
 主要是安裝程序，目前沒有問題  