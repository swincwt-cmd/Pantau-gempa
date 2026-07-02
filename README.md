# Pantau-gempa
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🌍 Pemantau Gempa Real-Time (Data Ril)</title>
    <script src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&callback=initMap" async defer></script>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', sans-serif; }
        body { background: #0b0f19; overflow: hidden; }
        #map { height: 100vh; width: 100vw; }

        /* Panel Atas */
        .header {
            position: absolute;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(8, 16, 35, 0.85);
            backdrop-filter: blur(14px);
            border: 1px solid rgba(0, 200, 255, 0.3);
            border-radius: 50px;
            padding: 12px 30px;
            z-index: 1000;
            color: white;
            display: flex;
            align-items: center;
            gap: 20px;
            box-shadow: 0 0 40px rgba(0, 150, 255, 0.15);
            flex-wrap: wrap;
            justify-content: center;
        }
        .header h1 {
            font-size: 18px;
            font-weight: 400;
            letter-spacing: 1px;
        }
        .header h1 span {
            color: #00e5ff;
            font-weight: 700;
        }
        .header .badge {
            background: #ff0044;
            padding: 4px 14px;
            border-radius: 30px;
            font-size: 12px;
            font-weight: bold;
            color: white;
            animation: blink 1s infinite;
        }
        @keyframes blink {
            0% { opacity: 1; }
            50% { opacity: 0.3; }
            100% { opacity: 1; }
        }
        .stats {
            display: flex;
            gap: 20px;
            font-size: 14px;
        }
        .stats strong {
            color: #ffaa00;
        }
        .stats .count {
            color: #00ff88;
            font-weight: bold;
            font-size: 18px;
        }

        /* Legenda Bawah */
        .legend {
            position: absolute;
            bottom: 30px;
            left: 30px;
            background: rgba(0, 0, 0, 0.7);
            backdrop-filter: blur(8px);
            border: 1px solid #334;
            border-radius: 12px;
            padding: 15px 20px;
            color: #ccddf9;
            z-index: 1000;
            font-size: 13px;
            line-height: 1.8;
        }
        .legend .dot {
            display: inline-block;
            width: 12px;
            height: 12px;
            border-radius: 50%;
            margin-right: 8px;
        }
        .dot-m5 { background: #ffaa00; }
        .dot-m6 { background: #ff5500; }
        .dot-m7 { background: #ff0044; box-shadow: 0 0 15px #ff0044; }

        @media (max-width: 700px) {
            .header { flex-direction: column; padding: 15px; border-radius: 20px; top: 10px; width: 95%; }
            .header h1 { font-size: 15px; }
            .stats { flex-wrap: wrap; justify-content: center; }
            .legend { display: none; }
        }
    </style>
</head>
<body>

    <!-- HEADER -->
    <div class="header">
        <h1>🌐 <span>MONITOR GEMPA</span> • DATA RIL USGS</h1>
        <div class="badge">🔴 LIVE</div>
        <div class="stats">
            <span>📍 Total Gempa: <span class="count" id="totalQuake">0</span></span>
            <span>💥 Terbesar: <strong id="maxMag">-</strong> M</span>
        </div>
    </div>

    <!-- LEGENDA -->
    <div class="legend">
        <div><span class="dot dot-m5"></span> Magnitudo 5 - 5.9</div>
        <div><span class="dot dot-m6"></span> Magnitudo 6 - 6.9</div>
        <div><span class="dot dot-m7"></span> Magnitudo 7+ (Peringatan)</div>
        <div style="margin-top:8px; font-size:11px; color:#6688aa;">⏱️ Update tiap 5 menit dari USGS</div>
    </div>

    <!-- PETA -->
    <div id="map"></div>

    <script>
        let map;
        let markers = [];

        // 🎨 STYLE PETA DARK & ELEGAN
        const mapStyle = [
            { elementType: "geometry", stylers: [{ color: "#0b1424" }] },
            { elementType: "labels.text.fill", stylers: [{ color: "#5c7a9a" }] },
            { featureType: "road", elementType: "geometry", stylers: [{ color: "#1a2a4a" }] },
            { featureType: "water", elementType: "geometry", stylers: [{ color: "#0a1a2a" }] },
            { featureType: "poi", elementType: "geometry", stylers: [{ color: "#0a1a2a" }] }
        ];

        function initMap() {
            map = new google.maps.Map(document.getElementById("map"), {
                zoom: 3,
                center: { lat: -2.5, lng: 118 }, // Fokus Indonesia
                styles: mapStyle,
                zoomControl: true,
                mapTypeControl: false,
                streetViewControl: false,
                fullscreenControl: true
            });

            // 📡 Ambil Data Gempa RIL dari USGS (Geological Survey AS)
            fetchRealQuakes();
        }

        async function fetchRealQuakes() {
            try {
                // URL ini berisi data gempa Magnitudo 2.5+ dalam 24 jam terakhir (DATA RIL)
                const url = "https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/2.5_day.geojson";
                
                const response = await fetch(url);
                const data = await response.json();

                // Kosongkan marker lama
                clearMarkers();

                let total = data.features.length;
                let maxMag = 0;

                // Loop data gempa
                data.features.forEach((feature, index) => {
                    const coords = feature.geometry.coordinates; // [lng, lat, depth]
                    const mag = feature.properties.mag;
                    const place = feature.properties.place;
                    const time = new Date(feature.properties.time).toLocaleString('id-ID');

                    if (!coords || coords.length < 2) return;
                    
                    const lat = coords[1];
                    const lng = coords[0];

                    if (mag > maxMag) maxMag = mag;

                    // Tentukan warna berdasarkan magnitudo
                    let color = '#ffaa00'; // 5-5.9
                    let scale = 10;
                    if (mag >= 7) { color = '#ff0044'; scale = 18; } // 7+
                    else if (mag >= 6) { color = '#ff5500'; scale = 14; } // 6-6.9

                    // 🔥 Buat Marker / Lingkaran (Circle) biar keliatan kekuatan
                    const marker = new google.maps.Marker({
                        position: { lat: lat, lng: lng },
                        map: map,
                        title: `M ${mag.toFixed(1)} - ${place}`,
                        icon: {
                            path: google.maps.SymbolPath.CIRCLE,
                            scale: scale,
                            fillColor: color,
                            fillOpacity: 0.9,
                            strokeColor: '#ffffff',
                            strokeWeight: 1.5,
                        },
                        animation: google.maps.Animation.DROP
                    });

                    // Info Window detail
                    const info = new google.maps.InfoWindow({
                        content: `
                            <div style="background:#0b1424; color:#e0eaf5; padding:12px; border-radius:8px; max-width:260px; border-left: 4px solid ${color};">
                                <h3 style="margin:0 0 5px; color:${color};">🌋 M ${mag.toFixed(1)}</h3>
                                <p style="margin:0; font-size:13px;">📍 ${place}</p>
                                <p style="margin:5px 0 0; font-size:11px; opacity:0.7;">🕒 ${time}</p>
                                <p style="margin:2px 0 0; font-size:11px; opacity:0.5;">📏 Kedalaman: ${coords[2].toFixed(1)} km</p>
                            </div>
                        `
                    });

                    marker.addListener('click', () => {
                        info.open(map, marker);
                    });

                    // Tampilkan InfoWindow otomatis untuk gempa besar > 6.5 (biar langsung kelihatan)
                    if (mag >= 6.5) {
                        setTimeout(() => info.open(map, marker), 500);
                    }

                    markers.push(marker);
                });

                // Update Statistik
                document.getElementById('totalQuake').innerText = total;
                document.getElementById('maxMag').innerText = maxMag > 0 ? maxMag.toFixed(1) : '-';

                console.log(`✅ ${total} gempa berhasil dimuat. Magnitudo terbesar: ${maxMag.toFixed(1)}`);

                // 🔄 Auto Refresh setiap 5 menit (300000 ms)
                setTimeout(fetchRealQuakes, 300000);

            } catch (error) {
                console.error('Gagal mengambil data gempa:', error);
                document.getElementById('totalQuake').innerText = 'Error';
                // Coba lagi dalam 30 detik jika error
                setTimeout(fetchRealQuakes, 30000);
            }
        }

        function clearMarkers() {
            for (let i = 0; i < markers.length; i++) {
                markers[i].setMap(null);
            }
            markers = [];
        }

        // Handle jika Google Maps error
        window.initMap = initMap;
    </script>
</body>
</html>
