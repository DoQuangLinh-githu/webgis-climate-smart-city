<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="utf-8">
  <title>Bản đồ TP.HCM - Nhúng Dashboard</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/ol@v8.2.0/ol.css">
  <script src="https://cdn.jsdelivr.net/npm/ol@v8.2.0/dist/ol.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
  <style>
    html,body{margin:0;padding:0;height:100%;overflow:hidden;background:#0f172a;font-family:'Inter',sans-serif;color:white}
    #map{width:100%;height:100%}

    /* Panel điều khiển */
    #controls{
      position:absolute;top:15px;left:15px;z-index:1000;
      background:rgba(15,23,42,0.95);backdrop-filter:blur(12px);
      border-radius:16px;padding:16px;width:340px;box-shadow:0 10px 40px rgba(0,0,0,0.6);
      border:1px solid rgba(255,255,255,0.1);
    }
    #search-box{
      width:100%;padding:12px 14px;border:none;border-radius:10px;background:rgba(255,255,255,0.15);
      color:white;font-size:14px;margin-bottom:12px;outline:none;
    }
    #search-box::placeholder{color:#94a3b8}
    .layer-item{
      display:flex;align-items:center;gap:12px;padding:10px 0;font-size:13.5px;
      border-top:1px solid rgba(255,255,255,0.08);
    }
    .layer-item:first-child{border-top:none}
    .layer-color{width:18px;height:18px;border-radius:5px;flex-shrink:0}
    .switch{position:relative;display:inline-block;width:46px;height:24px}
    .switch input{opacity:0;width:0;height:0}
    .slider{position:absolute;cursor:pointer;inset:0;background:#475569;transition:.3s;border-radius:34px}
    .slider:before{position:absolute;content:"";height:20px;width:20px;left:2px;bottom:2px;background:white;transition:.3s;border-radius:50%}
    input:checked+.slider{background:#3b82f6}
    input:checked+.slider:before{transform:translateX(22px)}

    /* Nút vệ tinh & fullscreen */
    #top-right{
      position:absolute;top:15px;right:15px;z-index:1000;display:flex;gap:10px;
    }
    .btn-control{
      background:rgba(255,255,255,0.15);color:white;border:none;width:44px;height:44px;
      border-radius:12px;cursor:pointer;font-size:18px;transition:all .2s;
      backdrop-filter:blur(10px);border:1px solid rgba(255,255,255,0.1);
    }
    .btn-control:hover{background:rgba(255,255,255,0.25);transform:scale(1.05)}

    /* Popup */
    .ol-popup{
      position:absolute;background:rgba(15,23,42,0.98);color:white;padding:16px;border-radius:14px;
      min-width:300px;bottom:45px;left:-150px;box-shadow:0 12px 40px rgba(0,0,0,0.6);
      border:1px solid rgba(255,255,255,0.1);pointer-events:none;z-index:1000;
    }
    .ol-popup:after{content:'';position:absolute;bottom:-10px;left:50%;transform:translateX(-50%);
      border:10px solid transparent;border-top-color:rgba(15,23,42,0.98);}
    .ol-popup .close{position:absolute;top:10px;right:12px;color:#94a3b8;font-size:1.5rem;cursor:pointer}
    .ol-popup h4{margin:0 0 12px;color:#60a5fa;font-size:1.1rem}
    .ol-popup table{font-size:0.92rem;width:100%}
    .ol-popup td{padding:4px 0;color:#e2e8f0}
    .ol-popup td:first-child{color:#94a3b8;font-weight:600;width:110px}
  </style>
</head>
<body>

  <div id="map"></div>

  <!-- Điều khiển góc trái -->
  <div id="controls">
    <input type="text" id="search-box" placeholder="Nhập tên phường, đường, sông, ga...">
    <div id="layer-list"></div>
  </div>

  <!-- Nút góc phải -->
  <div id="top-right">
    <button class="btn-control" id="satellite-btn" title="Chuyển nền vệ tinh"><i class="fas fa-satellite"></i></button>
    <button class="btn-control" id="fullscreen-btn" title="Toàn màn hình"><i class="fas fa-expand"></i></button>
  </div>

  <!-- Popup -->
  <div id="popup" class="ol-popup" style="display:none;">
    <a href="#" id="popup-closer" class="close">×</a>
    <h4 id="popup-title">Thông tin đối tượng</h4>
    <div id="popup-content"></div>
  </div>

  <script>
    // Bản đồ nền
    const osm = new ol.layer.Tile({ source: new ol.source.OSM(), visible: true });
    const satellite = new ol.layer.Tile({
      source: new ol.source.XYZ({
        url: 'https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}',
        attributions: 'Esri, Maxar, Earthstar Geographics'
      }),
      visible: false
    });

    const map = new ol.Map({
      target: 'map',
      layers: [osm, satellite],
      view: new ol.View({
        center: ol.proj.fromLonLat([106.700, 10.775]),
        zoom: 11.5
      })
    });

    // Popup
    const popup = document.getElementById('popup');
    const overlay = new ol.Overlay({ element: popup, autoPan: { animation: { duration: 250 } } });
    map.addOverlay(overlay);
    document.getElementById('popup-closer').onclick = () => { overlay.setPosition(undefined); return false; };

    // Cấu hình lớp
    const layersConfig = [
      {id:'rail',name:'Tuyến đường sắt',file:'hien_trang_tuyen_duong_sat_WGS84.geojson',color:'#7F7F7F',visible:false},
      {id:'road',name:'Mạng lưới đường bộ',file:'hien_trang_mang_luoi_duong_bo_WGS84.geojson',color:'#dc2626',visible:false},
      {id:'waterway',name:'Đường thủy nội địa',file:'hien_trang_tuyen_duong_thuy_noi_dia_WGS84.geojson',color:'#0891b2',visible:false},
      {id:'river',name:'Sông & kênh rạch',file:'hien_trang_song_noi_tinh_WGS84.geojson',color:'#0369a1',visible:false},
      {id:'dike',name:'Hệ thống đê điều',file:'hien_trang_he_thong_de_dieu_WGS84.geojson',color:'#1e40af',visible:false},
      {id:'landuse',name:'Sử dụng đất 2020',file:'hien_trang_su_dung_dat_cap_tinh_WGS84.geojson',color:'#7c2d12',visible:false},
      {id:'city',name:'Ranh giới TP.HCM',file:'tp_hcm_WGS84.geojson',color:'#16a34a',visible:false,width:4},
      {id:'ward',name:'Phường/Xã/Thị trấn',file:'phuong_xa_WGS84.geojson',color:'#f59e0b',visible:false,opacity:0.15}
    ];

    const layerObjects = {};

    layersConfig.forEach(cfg => {
      const div = document.createElement('div');
      div.className = 'layer-item';
      div.innerHTML = `<div class="layer-color" style="background:${cfg.color}"></div>
                       <span style="flex:1">${cfg.name}</span>
                       <label class="switch"><input type="checkbox" ${cfg.visible?'checked':''}><span class="slider"></span></label>`;
      document.getElementById('layer-list').appendChild(div);
      const cb = div.querySelector('input');

      fetch(`data/${cfg.file}`)
        .then(r => r.ok ? r.json() : Promise.reject())
        .then(geojson => {
          const layer = new ol.layer.Vector({
            source: new ol.source.Vector({
              features: new ol.format.GeoJSON().readFeatures(geojson, {
                dataProjection: 'EPSG:4326', featureProjection: 'EPSG:3857'
              })
            }),
            style: new ol.style.Style({
              stroke: new ol.style.Stroke({color: cfg.color, width: cfg.width || 2.5}),
              fill: new ol.style.Fill({color: cfg.color + (cfg.opacity ? Math.round(cfg.opacity*255).toString(16).padStart(2,'0') : '33')})
            }),
            visible: cfg.visible
          });
          map.addLayer(layer);
          layerObjects[cfg.id] = layer;
          cb.addEventListener('change', () => layer.setVisible(cb.checked));
        })
        .catch(() => div.style.opacity = '0.5');
    });

    // Tìm kiếm
    document.getElementById('search-box').addEventListener('input', e => {
      const term = e.target.value.trim().toLowerCase();
      if (!term) return;
      let found = false;
      map.getLayers().getArray().slice(2).forEach(l => {
        if (!l.getVisible()) return;
        l.getSource().forEachFeature(f => {
          if (Object.values(f.getProperties()).join(' ').toLowerCase().includes(term)) {
            map.getView().fit(f.getGeometry().getExtent(), {duration:1000, padding:[120,120,120,120], maxZoom:18});
            found = true;
          }
        });
      });
      if (!found) alert(`Không tìm thấy: "${term}"`);
    });

    // Click popup
    map.on('singleclick', evt => {
      let found = false;
      map.forEachFeatureAtPixel(evt.pixel, f => {
        if (found) return;
        found = true;
        const p = f.getProperties();
        let html = '<table>';
        for (const [k,v] of Object.entries(p)) if (k!=='geometry') html += `<tr><td><strong>${k}</strong></td><td>${v||'—'}</td></tr>`;
        html += '</table>';
        document.getElementById('popup-title').textContent = 'Thông tin';
        document.getElementById('popup-content').innerHTML = html;
        overlay.setPosition(evt.coordinate);
      });
      if (!found) overlay.setPosition(undefined);
    });

    // Nút vệ tinh
    document.getElementById('satellite-btn').onclick = () => {
      osm.setVisible(!osm.getVisible());
      satellite.setVisible(!satellite.getVisible());
    };

    // Fullscreen
    document.getElementById('fullscreen-btn').onclick = () => {
      if (!document.fullscreenElement) {
        document.documentElement.requestFullscreen();
      } else {
        document.exitFullscreen();
      }
    };
  </script>
</body>
</html>