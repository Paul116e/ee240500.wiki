# Lab8 Preview Report 
### Topics
* Linux device driver 
* GPIO and I2C

### Linux device driver
* **Introduction**  

    Linux 將 driver 分為三種型態，分別是字元、區塊和網路設備。一般而言字元裝置可當作一般檔案存取，
    包含基本的 open、close、I/O control、read 和 write。在 driver 的基本架構中，我們首先向系統
    註冊一個 driver，再向系統註冊我們所提供的 open、close、read 和 write 的服務即可。
    Linux驅動程式的撰寫必須符合核心所定義的「架構」，因為Linux驅動程式是和核心一起運行的，任何驅動
    程式設計錯誤，都可能導致kernel panic!但僅管如此，也不代表驅動程式的撰寫者一定要深入探究核心內
    部的太多細節，只要了解一些常用標準的kernel API與 synchronization之類的問題即可。要想寫出架構
    良好的Linux驅動程式，必須先理解核心某些子系統的運作原理或是各子系統之間的關連性，例如你要撰寫的
    是USB界面的網路卡，那麼你就要先去了解Linux核心所定義的USB子系統的架構，同時你也要去看網路子系統
    的架構，以及USB和網路子系統彼此間的關連性，例如資料流的傳遞和相關的kernel API。「架構」這一詞意
    謂著，核心已事先定義出一般化的資料結構與操作函式，你只要去撰寫特定的部份，通常也就是跟硬體有關的
    部份，所以整個Linux驅動程式並非總是從頭寫起。 

* **Related parts of our lab**  

    本次lab將在linux上編譯與執行scull driver。所謂的scull driver為一種字元裝置驅動程式(char driver)，
    scull的作用是「讓使用者可把一塊記憶區當成字元裝置來使用」，scull所驅動的目標裝置是一塊記憶區，因此不需
    依賴任何特殊硬體，只要有linux平台就可以編譯與執行，不提供任何實用功能，只展示核心與char driver之間軟
    體介面。 

* **Questions about the topic or our lab**

    目前沒有問題   

### GPIO and I2C
* **Introduction**  

    *  GPIO(General Purpose Input/Output): A generic pin on an integrated circuit whose behavior, 
    including whether it is an input or output pin, can be controlled by the user at run time.
    GPIO 是種具有彈性且可以藉由軟體控制 (software-controlled) 的數位訊號，常見於開發版邊緣，以 Pin 的形式
    呈現，這些 Pin 即是開發版與外界溝通的重要橋樑。每個 GPIO 可以被當成 input, output, analog 或 alternate 
    function(其他的功能，如 I2C、SPI、USART、CCP、PWM、Clock 等)。
    * I2C(Inter-Integrated Circuit): 是內部整合電路的稱呼，為一種串列通訊匯流排，由Philips公司在1980年代
    為了讓主機板、手機及嵌入式系統用以連接低速周邊裝置而發展，主要應用在board-to-board，它的設計並不能應用到長
    距離裝置的通訊。不過，I2C bus 可以被應用在各種控制架構上，如系統管理匯流排(System Management Bus, SMBus)、
    電源管理匯流排(Power Management Bus, PMBus)、智慧平台管理介面(Intelligent Platform Management Interface, IPMI)、
    顯示數據通道(Display Data Channel, DDC)、先進電信運算架構(Advanced Telecom Computing Architecture, ATCA)。
    I²C的參考設計使用一個7位元長度的位址空間但保留了16個位址，所以在一組匯流排最多可和112個節點通訊。常見的I²C匯流排
    依傳輸速率的不同而有不同的模式：標準模式(100 Kbit/s)、低速模式（10 Kbit/s），但時脈頻率可被允許下降至零，這代表
    可以暫停通訊。而新一代的I²C匯流排可以和更多的節點（支援10位元長度的位址空間）以更快的速率通訊：快速模式（400 Kbit/s）、
    高速模式（3.4 Mbit/s）。

* **Related parts of our lab**  

    本次lab將運用Nitrogen6X上的GPIO pins作為Input/Output，熟悉其操作方式。
 
* **Questions about the topic or our lab**

    對I2C仍有些不解，希望能詳細說明