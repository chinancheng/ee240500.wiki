###Title 
貼身攝影車
###Objective 
設計能讓boe-bot搭載 webcam 對特定的人(或物體)進行跟拍，初步的想法是在開始前先存入被拍攝對象會一直出現在畫面的配件或部分(ex：鞋子)，並在拍攝途中利用 opencv 對該物在畫面的位置進行辨認，進而來對前進方向做判斷。(暫時先不考慮判斷目標消失畫面中的情況，而該目標物設定成以慢速移動的情況。)而在行進途中，會有避開障礙物等功能，傳回行進速度等資訊。
 

###List of software or hardware components 
* webcam 
* boe-bot  (sensors)  
* opencv
* Nitrogen6X board  
* Ubuntu system (PC)  

###Schematic or flow diagram of your system 
利用 Nitrogen6X 作為 boe-bot 資訊接受端，再利用 httpd 將資訊傳上 html 網站。在網站顯示出目標物的視頻及相關資訊，
最後利用 PC端顯示 html 的網頁。