# Final Report
###題目 (topic)：貼身攝影車 (tracking shot boe-bot)  
###軟硬體 (hardware and software list) ：  
webcam  
boe-bot   
opencv  
Nitrogen6X board    
Ubuntu system (PC)  
Qt  
###內容 (content) :  
原本的目標是設計能讓boe-bot搭載 webcam 對特定的人(或物體)進行跟拍，在開始前先存入被拍攝對象會一直出現在畫面的配件或部分(ex：鞋子)，並在拍攝途中利用 opencv 對該物在畫面的位置進行辨認，進而來對前進方向做判斷。而後我將它修改成只能對特定的顏色做辨識，我以橘色的瓶蓋來進行實作。  

My original goal was using boe-bot with webcam to tracking the specific human or object.       
主要做法是 (my method to implement) ：    
1.利用 webcam 獲得影像資訊  
  use webcam to get the video.  
2.利用 opencv 對影片進行處理，判斷橘色最大面積的重心點的位置，如果偏左，XBee 就會送出向左轉的指令，而偏右亦是如此。  
  use opencv library to process the video from webcam and judge where the largest area of orange color is. If it is near    left side of the video frame, XBee will send a command to control boe-bot to turn left. So does the right side.    
3.判斷橘色面積的大小，如果大於一定的值，XBee 就會送出向後退的指令。若小於一定的值，XBee 就會送出向前進的指令。  
  Judge how large is the orange color area. If it is bigger than a constant I gave, XBee will send a command to control boe-bot to go back. As well, if it is smaller than a constant I gave,  XBee will send a command to control boe-bot to go straight.

### 需要改善的地方：
1.我的 boe-bot 行進寫得不夠平滑，因為我主要是 boe-bot 接收到指令就會像像那個方向前進一小段，若要比較平滑可能要改成接收到下一個指令前都在做上一個指令的動作。  
2.判斷遠近很容易因為面積而誤判遠近(例如：放得很近，但是是側面面向 webcam，這時就會發生誤判。)  但是考慮到只有一個 webcam 很難做到景深辨識，因此我還是使用判斷面積的方法。  
 
###CODE：
**[fimal.cpp](https://github.com/guy14301/ee240500/blob/master/final.cpp)**
