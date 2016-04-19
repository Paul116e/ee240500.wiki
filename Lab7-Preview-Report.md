# Lab7 Preview Report 
### Topics
* Source code debugger 
* System emulator (e.g., QEMU)

### Source code debugger
* **Introduction**  

    Debugger，是一種用於偵錯其它程式的電腦程式及工具，能夠讓程式碼在指令組模擬器（ISS）
    中可以檢查運行狀況以及選擇性地運行，以便排錯、除錯。當開發的進度遇到瓶頸或找不出哪裡
    有問題時，這技術將是非常有用的，但是將程式運行在debugger之下，這將比直接在運作的平台
    以及處理器上執行還要來得慢。
    典型的debugger通常能夠在程式執行時擁有以下這些功能，例如單步執行（single-stepping)、
    利用中斷點（breakpoint）使程式遇到各種種類的事件（event）時停止（breaking）（一般用
    於使程式停止在想要檢查的狀態）、以及追蹤某些變數的變化。有些除錯器也有能力在想要除錯的
    程式在執行狀態時，去改變它的狀態，而不僅僅只是用來觀察而己。
* **Related parts of our lab**  

    Debugging是嵌入式系統中極為重要的一環，如何快速找到錯誤發生的位置以及如何解決問題，是
    我們必須學會的。本次lab我們使用的debugger是gdb，為一種GNU Debugger，在如今許多的類
    UNIX作業系統上都可以使用，而現有gdb所能支援除錯的程式語言有C、C++、Objective-C、Pascal、
    Free Pascal、Fortran、Java等。
* **Questions about the topic or our lab**

    目前沒有問題

### System emulator (e.g., QEMU)
* **Introduction**  

    QEMU 是一套由Fabrice Bellard所編寫的模擬處理器的自由軟體，具備高速度及跨平台的特性。
    有兩種主要運作模式：
    * User mode模擬模式：亦即使用者模式。QEMU能啟動那些為不同中央處理器編譯的Linux程式。
    而Wine及Dosemu是其主要目標。
    * System mode模擬模式，亦即系統模式。QEMU能模擬整個電腦系統，包括中央處理器及其他週
    邊裝置。它使得為系統源代碼進行測試及除錯工作變得容易。其亦能用來在一部主機上虛擬數部不
    同虛擬電腦。

    * OProfile：Linux 內核支援的一種效能分析機制
* **Related parts of our lab**  

    本次的lab將會運用 QEMU 來執行 Yocto Image，並連結gdbserver進行x86 program的debug，
    並運用 QEMU 執行 oprofile。
* **Questions about the topic or our lab**

    對於oprofile還不太理解，希望能詳細說明