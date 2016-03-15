# Lab5 Preview Report 
### Topics
* Accelerometers
* Web framework like ruby on rails, django, etc.

### Accelerometers
* **Introduction**  

    Accelerometers(加速度感測器)是一種能夠測量加速力的電子設備，加速力就是當物體在加速過程
    中作用在物體上的力，例如重力即為一例。加速度感測器可應用在控制，手柄振動和搖晃，儀器儀錶，
    汽車制動啟動檢測，地震檢測，報警系統，玩具，結構物、環境監視，工程測振、地質勘探、鐵路、
    橋樑、大壩的振動測試與分析；滑鼠，高層建築結構動態特性和安全保衛振動偵察上，用途十分廣泛。

* **Related parts of our lab** 
 
    本次lab將連接Nitrogen6X board與另一塊板子FRDM-KL25Z，並讀取FRDM-KL25Z上之3-axis 
    accelerometer(三軸加速度感測器)所獲得的資訊。
    * 3-axis accelerometer為加速度感測器的一種，大多採用壓阻式、壓電式和電容式工作原理，產
    生的加速度正比於電阻、電壓和電容的變化，通過相應的放大和濾波電路進行採集，在航空、機器人、
    汽車和醫學等領域得到廣泛的應用。

* **Questions about the topic or our lab**

    目前沒有問題

### Web framework like ruby on rails, django, etc.
* **Introduction**  

    Web framework簡單來說就是當你開發 Web 應用程式時所用的框架。它通常會提供：
    1. 一個既定的程式骨架--你必須按照它的規範寫程式，例如把資料庫相關的程式與跟畫面溝通的程式
    分開，而不是全部寫在同一個檔案。這對於程式的開發速度、再利用性、和程式可讀性等等都有相當大
    的好處。
    2. 強大且豐富的函式庫(Libraries)--通常會提供一些開發網站所需要且常用的功能，例如使用者認
    證、安全機制、URL mapping、資料庫連接等等。讓你在開發網站時可以直接使用函式庫，然後專注在
    客製化自己的功能。 
    Ruby on Rails(簡稱Rails或RoR)是使用Ruby這套開放原始碼(採用MIT授權)、物件導向程式語言所
    開發的Web開發框架，主要用於開發資料庫網站應用程式。Rails是一套專業的開發框架，採用了MVC
    (Model-View-Control)模式、內建支援單元測試和整合測試、支援Ajax和RESTful介面、ORM機制，
    以及支援各種最新的業界標準像是HTML5、JQuery等等功能。

    * Django：可以說是Python最著名的Web Framework，擁有免費開放原始碼，著重快速開發、高效能，
    並遵從DRY(Don't Repeat Yourself)守則，致力於淺顯易懂和優雅的程式碼，使用類似Model–view–
    controller(MVC) pattern的架構。
    * AJAX：即「Asynchronous JavaScript and XML」（非同步的JavaScript與XML技術），指的是
    一套綜合了多項技術的瀏覽器端網頁開發技術。AJAX應用可以僅向伺服器傳送並取回必須的資料，並在
    用戶端採用JavaScript處理來自伺服器的回應，因為在伺服器和瀏覽器之間交換的資料大量減少，伺服
    器回應更快。同時，很多的處理工作可以在發出請求的用戶端機器上完成，Web伺服器的負荷也減少了。

* **Related parts of our lab**  

    本次的lab將會運用AJAX/HTML5來呈現於3-axis accelerometer所獲取之資訊，因此對於web framework
    及其特性，應有基本的認知。

* **Questions about the topic or our lab**

    對於web framework之運作方式還有些不懂，希望能有更詳細的說明。  
