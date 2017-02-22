# Midterm Report
### 題目：環境探測機 
### 硬體：  
* accelerometers
* Nitrogen6X board
* Ubuntu system (PC)   
      
### 內容：
* 利用三軸加速器模擬車子的前進後退轉彎，紀錄軌跡在HTML網頁上。  
* HTML的網頁上有障礙物的存在，當車子快碰到障礙物時，網頁會發出警告。  [Picture](https://raw.githubusercontent.com/guy14301/ee240500/master/2.jpg) 
* 網頁中黑色的位置是起點。
* 按下STOP鍵，紅色的點會出現在物體最後的位置，其為運動的終點。  [Picture](https://raw.githubusercontent.com/guy14301/ee240500/master/3.jpg)  
* 會在網頁下方顯示當前X軸、Y軸的速度，與X、Y的位置。 [Picture](https://raw.githubusercontent.com/guy14301/ee240500/master/4.jpg)  
* 向哪個方向傾斜，物體就會往那個方向移動。(例如：向前傾就會向前行走)  [Picture](https://raw.githubusercontent.com/guy14301/ee240500/master/1.jpg)  
     
### 需要改善的地方：    
* 紀錄的軌跡有違現實物體的運動，我所記錄的軌跡會出現以直角或是尖銳的軌跡進行轉彎，但是在現實中汽車也不是以這種角度進行轉向。一種方法是改變三軸加速器模擬的設定，往左傾或往右傾只能轉向但不能加速，只能利用向前傾與向後傾來進行向前、後加速。另一種方法是修正我的數學計算。  
  
* 忽略要將撞到障礙物的位置記錄下來，因為是環境探測機，我應要嘗試將周圍的障礙物(快要撞到障礙物時的位置)資訊記錄下來，而不是只發出WARNING，並要將資訊統整顯示在網頁上。  
      
### CODE：  
* **midterm HTML webpage** [HTML](https://github.com/guy14301/ee240500/blob/master/midterm.html)   
 