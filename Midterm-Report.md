# Midterm Report
### Title: Maze Game
### How to setup and run

    * 設計一個內建有兩張迷宮地圖(Normal/Hard)的網頁，透過Nitrogen6x讀取accelerometers的
    資料(運用kl25_sensors.c將資料讀取至sensor data files xdata.0 or xdata.1)，操控
    accelerometers作為移動的方式，控制迷宮內的笑臉走到終點。
    * 移動判斷方式:
      上: 以是否碰觸accelerometers作為判斷標準
      下: 以是否將accelerometers提離桌面作為判斷標準
      左: 平放於桌面，並向左傾斜accelerometers
      右: 平放於桌面，並向右傾斜accelerometers
    
### Codes (Html5/Javascript)

    <!DOCTYPE html>
    <html>
    <head>
	<meta charset= "UTF-8" />
	<title>The Maze</title>
	<style>

	canvas {
		border: 6px double black;
		background: #2894FF;
		padding-left: 0;
		padding-right: 0;
		margin-left: auto;
		margin-right: auto;
		display: block;
		width: 650px;
	}
 
	img {
		display: none;
	}
 
	button {
		padding: 3px;
		font-size: 16px;
		height:30px; 
		width:70px; 
		margin: 0 auto; 
		position:relative;
		top:30%; 
		left:44%;	
	}

	body {
		background-image: url('Background.jpg');
		background-repeat: no-repeat;
		background-size: cover;
	}

	</style>
	<font color="Black" size="7">
	<p align="center"><b>Midterm Project</b></p>
	<font color="Black" size="3">
	<div style="position: relative;left: 27%">
		<h2><u>How to play?</u></h2>
		<ul>
			<li><b>Left/Right:</b> Put FRDM-KL25Z on the desk, and tilt it to the left/right.</li>
			<li><b>Up:</b> Pick up FRDM-KL25Z. <b>Down:</b> Touch FRDM-KL25Z(finger).</li>
			<li><b>Demo video: </b><a href="demo_video.mp4" target="_blank">Click here!</a></li>
		</ul>
	</div>
	</font>
	<label id="minutes" style="width:50px;margin: 0 auto;text-align: center;font-size: 30px;position: absolute;right: 50%">00</label>
	<label id="seconds" style="width:50px;margin: 0 auto;text-align: center;font-size: 30px;position: absolute;right: 47%">00</label><br>
	<script>

    /* Setup a timer to show how long the player stay at the page */
    var minutesLabel = document.getElementById("minutes");
    var secondsLabel = document.getElementById("seconds");
    var totalSeconds = 0;
    setInterval(setTime, 1000);

    function setTime() {
        ++totalSeconds;
        secondsLabel.innerHTML = pad(totalSeconds%60);
        minutesLabel.innerHTML = pad(parseInt(totalSeconds/60));
    }

    function pad(val) {
        var valString = val + "";
        if(valString.length < 2) {
            return "0" + valString;
        }
        else {
            return valString;
         }
    }
	
	/* Get data from xdata */
    var batch = 30;
	var samples = batch;
	var timecycle = 0;
	var requestCounter = 0;
	var interval = 0;
	var nodata = 0;
	var serverAddressBase = "xdata.";
	var serverAddress = "xdata.0"; //default file to get from server

	d1 = [];
	d2 = [];
	d3 = [];
	tp = [];

	// Pre-pad the arrays with # of samples null values
	for (var i = 0; i < samples; ++i) {
		d1.push(null);
		d2.push(null);
		d3.push(null);
		tp.push(null);
	}

	var xmlHttp = createXmlHttpRequestObject();

	// creates XMLHttpRequest Instance
	function createXmlHttpRequestObject() {
		var xmlHttp;
		try {
			xmlHttp = new XMLHttpRequest();
		} catch (e) {
			try {
				xmlHttp = new ActiveXObject("Microsoft.XMLHTTP");
			} catch (e) {}
		}

		if (!xmlHttp)
			alert("Error creating the XMLHttpRequest Object");
		else
			return xmlHttp;
	}

	function GetJsonData() {
		nodata = 0;
		if (xmlHttp) {
			try {
				xmlHttp.open("Get", serverAddress, false);
				xmlHttp.onreadystatechange = handleRequestStateChange; 
				xmlHttp.send(null);
			} catch (e) {
				console.log("Can't connect to server\n" + e.toString());
			}
		}
	}

	function handleRequestStateChange() {
		console.log("GetDat::"+xmlHttp.responseText);
		if (xmlHttp.readyState == 4) {
			if (xmlHttp.status == 200 || xmlHttp.status == 0) {
				try {
					handleJsonData();
				} catch (e) {
					console.log("Error reading the response: " + e.toString());
				}
			} else {
				console.log("Problem retrieving data:\n" + xmlHttp.statusText);
			}
		}

	}

	function handleJsonData() {

		var result = xmlHttp.responseText;
		if (result == '') {
			//alert('No data from xmlhttprequest object!');
			throw "no data";
		} else {
			try {
				var jobject = eval("(" + result + ")");
				var i = 0;
				if (jobject.time > timecycle) {
					timecycle = jobject.time;
					if (jobject.xarray.length == 0) {
						throw "no data";
					} else {
						for (i = 0; i < jobject.xarray.length; i++) {							
							d1[i] = jobject.xarray[i][0];
							d2[i] = jobject.xarray[i][1];
							d3[i] = jobject.xarray[i][2];
							tp[i] = jobject.xarray[i][3];
						}
					}
				} else {
					//Do nothing
				}
			} catch (e) {
				//Retry; ignore all json errors
			}
		}
	}

    /* Setup the maze */
	var canvas;
	var context;
 
	// 記錄笑臉圖標的當前位置
	var x = 0;
	var y = 0;
 
	// 記錄笑臉在x軸和y軸方向上每一幀要移動多少像素
	var dx = 0;
	var dy = 0;
 
	window.onload = function () {
		// 設置畫布
		canvas = document.getElementById( "canvas" );
		context = canvas.getContext( "2d" );
 
		// 繪製迷宮背景
		drawMaze( ' maze_normal.png ' , 15, 15);
	}; 
 
	// timer引用，這樣重新加載迷宮的時候可以很方便地停止繪製
	var timer;
 
	function drawMaze(mazeFile, startingX, startingY) {
		// 先停止繪製
		clearTimeout(timer);
 
		// 停止笑臉
		dx = 0;
		dy = 0;
 
		// 加載迷宮圖片
		var imgMaze = new Image();
		imgMaze.onload = function () {
        		// 調整畫布大小以適應迷宮圖片
        		canvas.width = imgMaze.width;
        		canvas.height = imgMaze.height;
 
        		// 繪製迷宮
        		context.drawImage(imgMaze, 0,0);
 
        		// 繪製笑臉
        		x = startingX;
        		y = startingY;
 
        		var imgFace = document.getElementById( "face" );
        		context.drawImage(imgFace, x, y);
        		context.stroke();
 
        		// 10毫秒後繪​​製下一幀
        		timer = setTimeout(drawFrame, 10);
		};
		imgMaze.src = mazeFile;
	}
 
	function move(finger, acc_y, acc_z) {	
		// 如果笑臉在移動，停止
		dx = 0;
		dy = 0;

		if (finger > 0) {
			// 向下移動
			dy = 1;
		}
		else {
			if ( (acc_z > 0) && (acc_z < 3500)) {
				// 向上移動
				dy = -1;
			}
			else {
				// 向右移動
				if (acc_y < -500) {
					dx = 1;
				}
				// 向左移動
				if (acc_y > 500) {
					dx = -1;
				}
			}
		}
	}	

	function checkForCollision() {
		// 取得笑臉所在的像素塊，再稍微擴展一點
		var imgData = context.getImageData(x-1, y-1, 15+2, 15+2);
		var pixels = imgData.data;
 
		// 檢測其中的像素
		for ( var i = 0; n = pixels.length, i < n; i += 4) {
			var red = pixels[i];
			var green = pixels[i+1];
			var blue = pixels[i+2];
			var alpha = pixels[i+3];
 
			// 檢測黑色的牆（如果檢測到，說明撞牆了）
			if (red == 0 && green == 0 && blue == 0) {
				return true ;
			}
			// 檢測灰色的邊（如果檢測到，說明撞牆了）
			/*if (red == 169 && green == 169 && blue == 169) {
				return true ;
			}*/
			// 檢測是否到達橘色的終點 (到達時跳出獲勝訊息)
			if (red == 255 && green == 128 && blue == 0) {
				alert(" You win! ");
				return true;
			}
		}
		// 沒有撞牆
		return false ;
	}
 
	function drawFrame() {
		GetJsonData();
		// 檢測笑臉是否正在哪個方向上移動，如果不是，則什麼也不做。
		if (dx != 0 || dy != 0) {
			// 在笑臉當前位置繪製一塊黃色背景（表示移動痕跡），然後把笑臉移到下一個位置
			context.beginPath();
			context.fillStyle = "rgb(255,244,207)" ;
			context.rect(x, y, 15, 15);
			context.fill()
 
			// 增大位置值
			x += dx;
			y += dy;
 
			// 碰撞檢測（撞牆的話笑臉需要放回上一個位置並停止移動）
			if (checkForCollision()) {
				x -= dx;
				y -= dy;
				dx = 0;
				dy = 0;
			}
 
			// 這裡可以繪製笑臉
			var imgFace = document.getElementById( "face" );
			context.drawImage(imgFace, x, y);
		}

		serverAddress=serverAddressBase+requestCounter;
		if(!nodata){ //Keep the file counter
			requestCounter=(requestCounter+1)%2; //cycle counter
			//alert('Counter changed: '+requestCounter);
		}
		else{
			//alert('Counter keeped: '+requestCounter);
		}
 
		// 10毫秒後繪​​製下一幀
		timer = setTimeout(drawFrame, 10);
		document.getElementById("position").innerHTML=" x="+x +" y="+y;
		move(tp[10], d2[10], d3[10]);
	}
 
	// 畫出 Normal 版迷宮
        function loadEasy() {
		drawMaze( ' maze_normal.png ' , 15, 15); 
	}

    // 畫出 Hard 版迷宮 
	function loadHard() {
		drawMaze( ' maze_hard.png ' , 15, 10);
	}

	</script>
    </head>
    <body>   
	<canvas id= "canvas" >
	</canvas>
	<div>
	<button onclick= "loadEasy()" >Normal</button>
	<button onclick= "loadHard()" >Hard</button>
	<div id="position" style="width:175px;background-color:yellow;opacity: 0.4;margin: 0 auto;text-align: center;font-size: 20px"></div>
	</div>
	<img id= "face" src= " face.png " >
    </body>
    </html>

### Problems encountered

    1. 在Windows上繪製的迷宮地圖，以Ubuntu的Firefox開啟時，會出現顏色改變的問題
    2. 一開始讀取accelerometers資料時，由於只單獨讀取xdata.0，因此出現些許錯誤
 