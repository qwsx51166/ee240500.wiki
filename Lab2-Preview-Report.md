# Lab2 Preview Report
### Topics
* Booting process of an embedded system board
* OS kernel and file system

### Booting process of an embedded system board
* **Introduction**  
 在CPU連接電源啟動時，為了初始化CPU使得Linux可以在系统主存中跑起来，並讓Linux系統符合啟動，必须要有一個先於內核啟動的程式，他就是所谓的引導加載程式（BootLoader）。而Boot Loader並不是Linux才需要，是幾乎所有的運行操作系统的設備都具備的。我们的PC的BOIS就是BootLoader的一部分，對於Linux PC来说，BootLoader = BIOS + GRUB/LILO。因此學習如何藉由U-boot移植系統是重要的!
* **Related parts of our lab**  
  一開始要先安裝啟動kermit然後安裝下載解壓縮(tar)U-boot檔案到SD卡當中，其中SD卡還要注意分割硬碟區塊大小，之後把SD卡插到實驗用的板子Nitrogen6X上，最後就可以用RS232 to USB來連接電腦，並成功移植U-boot系統到電腦上!
* **Questions about the topic or our lab**

 目前還不熟悉boot loader核心概念，尚未有問題！  

### OS kernel and file system
* **Introduction**  
 Kernel核心對於硬體來說相當重要，不管在Linux或Windows下若開發出來的硬體系統並不支援，等於沒有作用，然後支援就是能夠透過系統核心去操控這些硬體。因此實驗中教導了兩種移植系統的方法，學習此方法對於未來實驗皆是相當重要的!
* **Related parts of our lab**  
 此實驗一樣要將檔案安裝下載並解壓縮(tar)，然後移植到SD卡上，一樣SD卡也要注意分割硬碟區塊大小，完成後將SD卡插入Nitrogen6X上並測試是否登錄成功，完成之後可以透過RAMDISK來登錄做測試，看起來繁瑣的安裝步驟也是對後來的實驗影響頗大！
* **Questions about the topic or our lab**

  目前沒有問題，往往實際操作才會發現問題所在！   