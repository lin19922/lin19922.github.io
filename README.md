<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>客户地址地图</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
        }
        h1 {
            text-align: center;
        }
        #map {
            width: 100%;
            max-width: 800px;
            height: 400px;
            margin: 20px auto;
            border: 1px solid #ccc;
        }
        #searchBox {
            text-align: center;
            margin-bottom: 10px;
        }
        #address {
            width: 60%;
            padding: 8px;
            font-size: 14px;
        }
        #searchBtn {
            padding: 8px 12px;
            font-size: 14px;
        }
    </style>
    <!-- 引入高德地图 JS SDK -->
    <script src="https://webapi.amap.com/maps?v=2.0&key=cb17986ac7b79039bdb864ffd02213ac"></script>
</head>
<body>
    <h1>客户地址地图</h1>
    <div id="searchBox">
        <input type="text" id="address" placeholder="请输入客户地址，例如：上海市徐汇区" />
        <button id="searchBtn">搜索</button>
    </div>
    <div id="map"></div>

    <script>
        // 初始化地图
        var map = new AMap.Map('map', {
            center: [121.4737, 31.2304], // 默认上海
            zoom: 11
        });

        // 创建地理编码实例
        var geocoder = new AMap.Geocoder();

        // 搜索地址并显示标记
        function searchAddress() {
            var address = document.getElementById('address').value.trim();
            if (!address) {
                alert("请输入地址");
                return;
            }

            geocoder.getLocation(address, function(status, result) {
                if (status === 'complete' && result.geocodes.length) {
                    var location = result.geocodes[0].location;
                    map.setCenter(location);  // 地图中心移动
                    map.setZoom(15);          // 放大到街道级别
                    map.clearMap();           // 清除之前的标记
                    new AMap.Marker({
                        map: map,
                        position: location
                    });
                } else {
                    alert("未找到该地址，请检查输入");
                }
            });
        }

        // 点击按钮触发搜索
        document.getElementById('searchBtn').addEventListener('click', searchAddress);

        // 回车键也能搜索
        document.getElementById('address').addEventListener('keyup', function(e){
            if(e.key === "Enter") searchAddress();
        });
    </script>
</body>
</html>
