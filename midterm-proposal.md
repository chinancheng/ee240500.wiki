###Title 
走迷宮及建構迷宮路徑 
###Objective
設計能讓車子自行避開障礙物 ，並走出迷宮。而在走出迷宮後，目前有兩種想法，一種是紀錄走過迷宮的路徑，而後進行路徑分析(較短路經)，而另一種是搭配webcam建構出走過路徑的3D圖形。  
* 期中： 利用三軸加速器模擬走過迷宮，並將資訊傳回網頁，紀錄走過路徑。  

###List of software or hardware components  
* accelerometers  
* Nitrogen6X board  
* Ubuntu system (PC)  

###Schematic or flow diagram of your system 
利用 Nitrogen6X 作為三軸加速器 sensor 資訊接受端，再利用 httpd 將資訊傳上 html 網站。設計模擬迷宮的 html 網站，
並顯示三軸加速器走過的路徑。最後利用 PC端顯示 html 的網頁。