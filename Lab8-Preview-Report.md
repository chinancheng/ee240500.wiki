# Lab8 Preview Report 
### Topics
* Linux device driver
* GPIO and I2C


### Linux device driver
 
* **Introduction**   
Device driver 即為驅動程式，主要是用於軟體程式(software) 與硬體設備(hardware) 溝通的工具。  
Linux device driver 主要可分成三種類型來傳送數據，character device driver (字元裝置)、block device driver (塊裝置)、network device driver (網路介面)。 character device driver 為在存取時沒有緩存的裝置，block device driver 在讀寫時能夠隨機存取且有緩存。而network device 在system 和 device driver 之間有特別的架構進行數據的傳送，系統有對發送、接收數據的緩存，提供流量控制機制。
而在device driver本身又分成兩種不同的形式 Virtual Device Driver 與 Physical Device Driver 。Virtual Device Driver 是透過kernel 所提供的VFS (Virtual File System) 層進行 system calls。Physical Device Driver 是透過 I/O port 或 I/O memory來控制device。
* **Related parts of our lab**  
本次實驗的目的就是熟悉並使用 device driver，並利用scull(char device driver，讓使用者可把一塊記憶區當成字元裝置來使用) 來實作。  
* **Questions about the topic or our lab**    
目前無     
  
### GPIO and I2C
* **Introduction**     
GPIO 即為 General Purpose I/O，一個有彈性的軟體可控制的數位信號，其接腳(PIN)可以依據使用者由程式控制，PIN腳可作為通用輸入（GPI）或通用輸出（GPO）或通用輸入與輸出（GPIO）。  
I2C(Inter-Integrated Circuit)，是一種串列通訊匯流排，使用內送流量備援容錯機制從架構。原理是使用兩條雙向漏極開路（Open Drain）（串列資料（SDA）及串列時脈（SCL））並利用電阻將電位上拉，一開始設計目的是為了讓主機板、嵌入式系統或手機連接低速周邊裝置。而現在的應用有數位類比轉換器（DAC）或 類比數位轉換器（ADC）等等。
* **Related parts of our lab**  
本實驗利用GPIO 還有 DIDO hardware module 來連接 Nitrogen6x 進行實作。 
* **Questions about the topic or our lab**  
目前無  