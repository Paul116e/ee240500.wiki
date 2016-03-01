# Lab3 Preview Report 
### Topics
* Cross-compiler tool chains
* CMake

### Cross-compiler tool chains
* **Introduction**

    Cross-compiler為一種跨平台的編譯器，在工作站上(通常是x86)運作並產生目標所需要的code，
    在嵌入式系統中經常使用。Cross-compiler toolchain大致由Binutils、Kernel headers、
    GNU Compiler Collection(GCC)、C library所組成。
    * ARM：Advanced RISC Machine，最初的名稱為Acorn RISC Machine，是一個32位元精簡指令集
   （RISC）處理器架構，非常適用於行動通訊領域，符合其主要設計目標低成本、高效能、低耗電的特性。
* **Related parts of our lab**

    由於我們不是只會單純在PC上進行program的compile，而是常常在接上Nitrogen6X後進行(往後的lab
    更是如此)，因此，本次實驗先讓我們下載Cross-compiler toolchain，並接上版子compile先前lab1 
    的Helloworld，讓我們熟悉其操作。
* **Questions about the topic or our lab**

    除了lab中使用的GCC之外，是否還有其他的Cross-compiler? 
  
### CMake
* **Introduction**

    CMake為「cross platform make」的縮寫，是開放原始碼的跨平台的自動化建置系統。CMake並不直接
    建構出最終的軟體，而是依照平台、編譯器產生標準的建構檔（如Unix Makefile或Microsoft Visual 
    Studio的projects/workspaces)，然後再依一般的建置方式使用。和標準的GNU開發工具相比，CMake 
    的角色比Make更高階，比較接近Autotools，而且支援多種不同的平台與編譯器。
    * OpenCV：全名為Open Source Computer Vision Library，是一個跨平台的電腦視覺庫(主要介面為
    C++)，可用於開發實時的圖像處理、電腦視覺以及模式識別程式。
* **Related parts of our lab**

    在本次lab中，將試著recompile kernel與修改rootfs，CMake對於這樣的過程扮演著重要的角色。
* **Questions about the topic or our lab**

    目前沒有問題。