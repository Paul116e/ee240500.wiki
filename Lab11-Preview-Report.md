# Lab11 Preview Report 
### Topics
* Short range and low power wireless protocols (e.g., zigbee) 
* AT commands 

### Short range and low power wireless protocols (e.g., zigbee)
* **Introduction**  

    * XBee: XBee 是 Digi International（以下簡稱Digi）公司製造，具備資料採集功能的無線通訊模組，支援802.15.4或者ZigBee通訊協定。
    * Zigbee: 是一種低速短距離傳輸的無線網路協定，主要特色有低速、低耗電、低成本、支援大量網路節點、支援多種網路拓撲、低複雜度、快速、可靠、安全。網路的構成方式又稱為拓樸（topology）。ZigBee支援點對點（point-to-point）、單點對多點（point-to-multipoint）或者星狀（star）以及網狀（Mesh）架構，每個網路設備都稱作「節點」。
    設置ZigBee網路時，要決定每個裝置（節點）的任務：

        (1) 協調器（Coordinator）：ZigBee網路包含唯一的協調器，管理網路的設置。

        (2) 路由器（Router）：同一個網路可以包含多個路由，負責轉發其他節點的訊號。

        (3) 終端（Endpoint）：同一個網路可以包含多個終端，ZigBee的終端無法直接和其他終端通訊。

* **Related parts of our lab**  

    本次lab將運用XBee與Nitrogen6X結合，並cross-compile一個C code使其在板子上運作。除此之外，也會與Propeller board結合，執行C code。

* **Questions about the topic or our lab**

    對於XCTU的部分有些不懂，希望能詳細說明


### AT commands
* **Introduction**  

    * AT commands: 海斯命令集（Hayes command set），原本是為了海斯智慧300數據機所開發的一種命令語言。這些命令集是由許多短的字串組成長的命令，用於代表撥號、掛號以及改變通訊參數的動作，大部分的數據機都跟隨海斯命令集所制定的規則。
    海斯指令可以被區分為四個群組：

        (1) 基本指令集：一個大寫字元跟著一個數值，例如：M1

        (2) 延伸指令集：一個"&"以及一個大寫字元跟著一個數值，這是基本指令集的延伸，例如：&M1

        (3) 特殊指令集：通常用一個倒斜線（"\"）或一個百分比符號（"%"）；這很廣泛使用在數據機製造廠商

        (4) 暫存器指令集：Sr＝n 其中 r 代表是暫存器的編號，n代表是要指定給暫存器的數值

* **Related parts of our lab**  

    本此lab將XBee的Terminal與kermit上執行一些AT commands，熟悉其操作

* **Questions about the topic or our lab**

    對於 AT commands 的功能有些不懂，希望能詳細說明