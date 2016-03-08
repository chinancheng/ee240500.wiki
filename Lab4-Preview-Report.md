# Lab4 Preview Report 
### Topics
* Network file systems

###  Network file systems  
* **Introduction**   
   
  **Network file systems (NFS)**  
  即為網路檔案系統，主要的功能是透過網路，在不同電腦、不同系統間分享彼此的檔案。NFS就像是個檔案伺服器，可以將遠端的分享的NFS目錄掛載    到自己的PC系統。
    
  **GStreamer**  
  是以流水線設計的多媒體框架，建立各種多媒體功能元件，包括簡單的音訊和影片播放,錄音，串流媒體和音訊編輯，及其他如媒體播放器、影片編輯器。
    
  **DHCP**   
   DHCP (Dynamic Host Configuration Protocol) 伺服器最主要的功能就是自動的將網路參數分配給網域中的電腦， 使用戶端的電腦可以自動的設定好網路的參數值(IP、netmask、network、gateway and DNS address)。  
  
* **Related parts of our lab**  
本次實驗主要是安裝並建立 NFS伺服器在host端，重新recompile一個支援NFS的kernel，並利用新的kernel(SD CARD)開機，利用cross-compile helloworld來進行測試。接下來將NFS的資料夾當作root files system 進行開機(在u-boot環境下進行設定)，再次利用helloworld_arm做測試。

* **Questions about the topic or our lab**  
目前尚無
