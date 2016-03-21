# Lab6 Preview Report 
### Topics
* Root file system build tools (do not limited to Linux or Yocto)

### Root file system build tools
* **Introduction**  

    * Yocto Project: 是一個用來協助建立 Linux 嵌入系統的專案，Yocto 專案包含建立客製 Linux 
    發行版本的各種工具，可以讓對 Linux 嵌入系統不熟的人也可透過這個工具來建立自已的Linux發行版本
    * BitBake: 是一種軟體組建自動化工具程式，以Python語言實作，功能類似於make，特別針對於嵌入式
    Linux交叉編譯器環境所設計研發。它源自於Gentoo Linux的軟體包管理系統，Portage。現在BitBake
    由Yocto計劃與OpenEmbedded負責維護。

* **Related parts of our lab**  

    本次lab將運用 Yocto Project 來建造一個新的 root filesystem ，並運用bitbake將package新增
    至image。

* **Questions about the topic or our lab**

    