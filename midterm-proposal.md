###Title 
環境探測機 
###Objective
設計能讓車子進行環境探測，目前想法是讓車子能自行避開障礙物，並紀錄走過的路徑，並搭配一些資訊(例如：地形、障礙物位置)，利用 webcam和 openCV 建構出走過路徑周圍的3D圖形。  
* 期中： 1. 利用三軸加速器模擬探測，並將資訊(路徑、高度)傳回網頁。  2. 嘗試使用 webcam 重建周圍 3D圖形。 

###List of software or hardware components 
* webcam 
* accelerometers  
* Nitrogen6X board  
* Ubuntu system (PC)  

###Schematic or flow diagram of your system 
利用 Nitrogen6X 作為三軸加速器 sensor 資訊接受端，再利用 httpd 將資訊傳上 html 網站。設計三軸加速器模擬 的html 網站，
並顯示三軸加速器走過的路徑、高度。最後利用 PC端顯示 html 的網頁。