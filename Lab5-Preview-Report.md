# Lab5 Preview Report 
### Topics
* Accelerometers
* Web framework like ruby on rails, django, etc.

### Accelerometers
* **Introduction**  
   
**Accelerometers**  
即為加速度傳感器，又稱為加速規，是測量加速度的裝置。主要原理是透過阻尼彈簧的系統，將質量塊在振動時的位移量轉為電子訊號輸出的一種振動測量工具。實際上的測量方法是透過質量位移促使壓電材料變形釋出電荷，然後依據電荷釋出量來判斷振動大小。  
  
**SSH**  
全名為Secure Shell，為一項建立在應用層和傳輸層基礎上的安全協定，為電腦上的Shell（殼層）提供安全的傳輸和使用環境。SSH優點為其傳輸的資料可以是經過壓縮的，能加快傳輸的速度，也可以對所有傳輸的資料進行加密，也能夠防止DNS欺騙和IP欺騙。

* **Related parts of our lab**  
首先我們要先在board上安裝SSH必要的環境，之後就能透過SSH登入Nitrogen6X，而不用透過kermit。然後將會透過FRDM-KL25Z board上的 3D accelerometer、touch sensor去補取數據回傳到PC電腦上。
* **Questions about the topic or our lab**  
看不太懂source code(test_recv.c 及test_send.c) 裡所撰寫的內容

### Web framework like ruby on rails, django, etc.
* **Introduction** 
   
**Web framework**  
主要是一種電腦軟體框架，用來支援動態網站、網路應用程式及網路服務的開發。主要分為：模型 - 視圖 - 控制器（MVC（Model view controller））、三部分組織組織模式及內容管理系統（CMS）。Web框架主要的功能其實即是隱藏一些基礎不斷重複的HTTP request 及 HTTP response code 以利使用者作開發。
  
**Ruby on Rails**    
是以Ruby語言撰寫的一種open source Web framework，依照 MVC 結構開發，優點為簡潔、快速。  
  
**Django**  
是由Python撰寫的一種open source Web framework，也是依照 MVC 結構開發，注重元件的重用性和可插拔性。
  
**AJAX**  
即Asynchronous JavaScript and XML的縮寫（非同步的JavaScript與XML技術），AJAX應用可以僅向伺服器傳送並取回必須的資料，並在用戶端採用JavaScript處理來自伺服器的回應。  
  
* **Related parts of our lab**  
本次實驗主要是利用board去開啟sensors-RGraph.html這個網頁。而sensors-RGraph.html是用AJAX的技術去捕捉 sensors 的 data 再使用RGraph library 繪製出三軸的data。

* **Questions about the topic or our lab**  
1. 還是不太了解web framework的作用
2. 為什麼要以html的網頁來查看數據