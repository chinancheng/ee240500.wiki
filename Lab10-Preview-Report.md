# Lab10 Preview Report 
### Topics
* Motor controls with microcontrollers
* Compass sensors

### Motor controls with microcontrollers
 
* **Introduction**   
Motor controls with microcontrollers 即是 programmable electric motors，也能稱為 Servomotor。Servomotor 主要由三項裝置所構成，Controller、伺服放大器及驅動、感測裝置。  
特色主要是：  
1.能對位置做定位控制，也能對動作進行速度控制。  
2.轉速可以被精確控制、速度控制範圍也較廣，還可以根據需求隨時變更速度。  
3.能迅速做出正轉與逆轉，也能迅速加減速。  
4.當由靜態轉為動態運作或反之由動態轉為靜態運作之間所費時間相當短。  
5.如果有外力附加仍可以保持位置。並在額定容量範圍內瞬間產生大轉矩，輸出功率大且效率也高。  
* **Related parts of our lab**  
本次實驗主要是利用兩個 Servomotor進行實作，進行方向(順時針、逆時針)及速度(r.p.m)，還有stop、pause(delay)等功能測試。接下來就能對boe-bot進行控制行走距離。  
* **Questions about the topic or our lab**    
目前無  
### Compass sensors  
 
* **Introduction**   
Compass sensors 即為電子羅盤，主要能區分為兩種形式，平面電子羅盤和三維電子羅盤。平面電子羅盤限制比較多，必須在使用時保持羅盤的水平，不然當羅盤發生傾斜時，測量結果會失去準確度。三維電子羅盤在其內部加入傾角感測器，當羅盤發生傾斜時可以對羅盤進行傾斜計算，這樣即使羅盤發生傾斜，數據依然較準確。而三維電子羅盤主要由三維磁阻感測器(測量地球磁場)、雙軸傾角感測器(進行傾斜計算)和MCU微控制器(處理數據及訊號)構成。  
* **Related parts of our lab**  
這次實驗用到的 Compass sensors 是 3-Axis Digital Compass HMC5883L(三維電子羅盤) ，利用compass_read() function去讀進數值。有助於boebot判斷行進方向，輔助accelerometers的數據判讀。  
* **Questions about the topic or our lab**    
目前無          