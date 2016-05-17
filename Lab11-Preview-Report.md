# Lab11 Preview Report 
### Topics
* Short range and low power wireless protocols (e.g., zigbee) 
* AT commands  

### Short range and low power wireless protocols (e.g., zigbee) 
  
* **Introduction**   
*zigbee*   
一種低速短距離傳輸的無線網路協定，採用IEEE 802.15.4標準規範(只要符合相同標準規範，不管是哪間公司的產品都能互通使用)，特色是低複雜度、低成本、低功耗、低速率(Short range and low power)。ZigBee協定層從下到上分別為實體層（PHY）、媒體存取層（MAC）、網路層（NWK）、應用層（APL），支援點對點（point-to-point）、單點對多點（point-to-multipoint）或者星狀（star）以及網狀（Mesh）架構。    
*xbee*  
xbee也是採用IEEE 802.15.4標準規範的產品，Digi International（以下簡稱Digi）公司製造，具備資料採集功能的無線通訊模組。主要分成點對點網路通訊模式(s1)及網狀通訊模式(s2)。
* **Related parts of our lab**  
 本實驗會利用 xbee 來與 boe-bot進行無線通訊(X-CTU module)，在boe-bot的 gpio 上接入 remote Xbee board，設定 MY (Source Address)和 DL   (Destination Low Address)。接下來是直接連接到boe-bot上面的xbee，而後透過 Nitrogen6X 進行連接。  
* **Questions about the topic or our lab**    
目前無  
### AT commands   
 
* **Introduction**   
AT commands 也能稱作 Hayes command，中文譯為海斯命令集，主要是由海斯智慧開發出的命令語言，用以改變通訊參數等設定。海斯命令集主要能分為四大項：基本指令集、延伸指令集、特殊指令集、暫存器指令集。每一行均以AT(attention)作為起始點，故又稱為 AT commands。
* **Related parts of our lab**  
與boe-bot進行無線通訊時，使用的指令即為 AT commands。
* **Questions about the topic or our lab**    
目前無          