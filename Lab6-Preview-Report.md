# Lab6 Preview Report 
### Topics
* Root file system build tools (do not limited to Linux or Yocto)


### Root file system build tools (do not limited to Linux or Yocto)
* **Introduction**    
**Git**  
Git 是一個分散式版本控制軟體，目的是為更好地管理Linux內核開發而設計，採用分散式版本庫的作法，不需要藉由伺服器端軟體，即能運作版本控制，因此原始碼的釋出和交流極其方便。  
**Bitbake**  
一種軟體組建自動化工具程式，功能與make相似，主要是針對嵌入式Linux交叉編譯器環境所設計研發。  
**Yocto**   
一個自由軟體專案計劃，提供模板、工具幫助開發者創建基於Linux內核的系統，支持ARM, PPC, MIPS, x86 (32 & 64 bit)等硬體。同時可以創造出提供嵌入式linux發行版的軟體工具。它提供跨平台工具、元數據以及流程以利於快速和可複製的開發Linux嵌入式系統。

* **Related parts of our lab**  
本實驗的目標主要是利用 Yocto來建置一個新的 root file system，新增新的 package到新的 image。
* **Questions about the topic or our lab**  
不太清楚什麼是device tree blob ?  
zimage 與 uimage的差別 ?  
不太了解 1.7 提到的 layer (custom layer) ?
   
