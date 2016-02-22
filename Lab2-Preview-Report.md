# Lab2 Preview Report 
### Topics
* Booting process of an embedded system board
* OS kernel and file system

### Booting process of an embedded system board
* **Introduction**  
  關於此次實驗，先下載kermit和U-boot，緊接著在解壓縮檔案後將其複製至經處理過的micro SD 
  card中，為了獲得這些檔案，需設置TFTP server和U-boot網路。
  *U-boot：為boot loader的一種。所謂的boot loader就是在OS kernal運行之前進行的一段小
  程序。通過這段小程序，可以初始化硬件設備、建立內存空間的映射圖，從而將系統的軟硬體環
  境帶到一個合適的狀態，以便為最終調用OS kernal準備好正確的環境。
  *TFTP：是作為極簡特殊用途的檔案傳輸通訊協定，與FTP不同的是，只允許檔案的單向傳輸
* **Related parts of our lab**  
  本次Lab主要目的是將Linux嵌入Nitrogen6X(Freescale imx.6 SoC)中，算是日後所有Lab的
  基礎，因此熟悉這樣的操作方式是很重要的。藉由Tftp以及micro SD card的運用，將U-boot
  嵌至Nitrogen6X之中
* **Questions about the topic or our lab**
  暫時沒有問題

### OS kernel and file system
* **Introduction**  
  *OS kernel：kernel是作業系統裡重要的中樞部分，相當於是作業系統的心臟，主管著硬體控制、
   記憶體管理、行程通訊、網路協定、檔案系統等
  *File system：Linux支持多種文件系統，包括ext2、ext3、vfat、ntfs、iso9660、jffs、
   romfs和nfs等，而Linux啟動時，第一個必須掛載的是根文件系統(rootfs)，若系統不能從指
   定設備上掛載根文件系統，則系統會出錯而退出啟動。不同的文件系統類型有不同的特點，因而
   根據存儲設備的硬件特性、系統需求等有不同的應用場合，主要的存儲設備為RAM(DRAM, SDRAM)
   和ROM(常採用FLASH存儲器)。
* **Related parts of our lab**  
  不論是OS kernel還是file system，對於嵌入式系統都是相當重要的，因此理解他們的功能，有
  助於後續的Lab以及Project能順利的進行，才不會一開始就迷航。
* **Questions about the topic or our lab**
  暫時沒有問題  
