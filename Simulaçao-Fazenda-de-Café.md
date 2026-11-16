Simulação de Mapas de Uma Fazenda localizada no corredor produtivo entre Uberlândia e Araguari (MG)

Esta aplicação integra camadas de satélite de alta resolução (ESRI World Imagery), desenho georreferenciado de talhões de café, demarcação de áreas de preservação e marcadores interativos simulando as estações IoT baseadas em ESP32 (com dados de umidade do solo, temperatura e status de conexão).

Simulação (Leaflet.js)

HTML
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kultive IoT - Simulação Fazenda de Café (Uberlândia/Araguari)</title>
    <!-- Leaflet CSS -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossorigin=""/>
    <style>
        body, html {
            margin: 0;
            padding: 0;
            height: 100%;
            font-family: Arial, sans-serif;
        }
        #header {
            height: 60px;
            background-color: #1b4d3e;
            color: white;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 20px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.3);
            z-index: 1000;
        }
        #header h1 {
            font-size: 1.2rem;
            margin: 0;
        }
        #map {
            height: calc(100vh - 60px);
            width: 100%;
        }
        .sensor-popup {
            font-size: 0.9rem;
        }
        .sensor-popup b {
            color: #1b4d3e;
        }
    </style>
</head>
<body>

    <div id="header">
        <h1>☕ Kultive IoT — Fazenda Santa Helena (Uberlândia / Araguari - MG)</h1>
        <span id="status-mqtt" style="font-size: 0.85rem; background: #27ae60; padding: 4px 8px; border-radius: 4px;">● MQTT Conectado</span>
    </div>

    <div id="map"></div>

    <!-- Leaflet JS -->
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=" crossorigin=""></script>
    
    <script>
        // 1. Inicialização do Mapa (Centralizado na região rural entre Uberlândia e Araguari)
        const map = L.map('map').setView([-18.7250, -48.2100], 14);

        // 2. Camadas Base (Satélite ESRI e OpenStreetMap)
        const esriSatellite = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}', {
            attribution: 'Tiles © Esri — Source: Esri, i-cubed, USDA, USGS, AEX, GeoEye, Getmapping, Aerogrid, IGN, IGP, UPR-GP, and the GIS User Community'
        }).addTo(map);

        const osmLayer = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
            attribution: '© OpenStreetMap contributors'
        });

        const baseMaps = {
            "Satélite (ESRI)": esriSatellite,
            "Mapa Padrão (OSM)": osmLayer
        };

        // 3. Definição dos Talhões de Café (Polígonos GeoJSON simulados na região)
        const talhaoCatual = [
            [-18.7180, -48.2180],
            [-18.7150, -48.2120],
            [-18.7210, -48.2080],
            [-18.7240, -48.2150]
        ];

        const talhaoMundoNovo = [
            [-18.7260, -48.2140],
            [-18.7230, -48.2070],
            [-18.7300, -48.2020],
            [-18.7330, -48.2100]
        ];

        const appReserva = [
            [-18.7120, -48.2220],
            [-18.7100, -48.2150],
            [-18.7140, -48.2100],
            [-18.7170, -48.2160]
        ];

        // Adicionando Talhões ao Mapa com Estilos Personalizados
        const layerTalhoes = L.layerGroup();

        L.polygon(talhaoCatual, {
            color: '#e67e22',
            fillColor: '#d35400',
            fillOpacity: 0.4,
            weight: 2
        }).bindPopup("<b>Talhão 01:</b> Café Catuai Vermelho<br>Área: 18.5 ha<br>Plantio: 2021").addTo(layerTalhoes);

        L.polygon(talhaoMundoNovo, {
            color: '#f1c40f',
            fillColor: '#f39c12',
            fillOpacity: 0.4,
            weight: 2
        }).bindPopup("<b>Talhão 02:</b> Café Mundo Novo<br>Área: 22.0 ha<br>Plantio: 2019").addTo(layerTalhoes);

        L.polygon(appReserva, {
            color: '#2ecc71',
            fillColor: '#27ae60',
            fillOpacity: 0.5,
            weight: 2
        }).bindPopup("<b>Área de Preservação Permanente (APP)</b><br>Reserva Legal de Mata Nativa").addTo(layerTalhoes);

        layerTalhoes.addTo(map);

        // 4. Estações IoT (ESP32) Posicionadas nos Talhões
        const layerSensores = L.layerGroup();

        const sensor1 = L.marker([-18.7195, -48.2135]).addTo(layerSensores);
        sensor1.bindPopup(`
            <div class="sensor-popup">
                <b>Estação IoT #01 (ESP32)</b><br>
                Status: <span style="color: green;">Online (MQTT)</span><br>
                Umidade Solo (20cm): <b>28.4%</b><br>
                Temperatura Solo: <b>23.2 °C</b><br>
                Bateria Solar: <b>4.18V (98%)</b><br>
                <i>Última atualização: Há 2 min</i>
            </div>
        `);

        const sensor2 = L.marker([-18.7275, -48.2080]).addTo(layerSensores);
        sensor2.bindPopup(`
            <div class="sensor-popup">
                <b>Estação IoT #02 (ESP32)</b><br>
                Status: <span style="color: green;">Online (MQTT)</span><br>
                Umidade Solo (20cm): <b>22.1% (Alerta Seca)</b><br>
                Temperatura Solo: <b>25.1 °C</b><br>
                Bateria Solar: <b>4.05V (85%)</b><br>
                <i>Última atualização: Há 1 min</i>
            </div>
        `);

        layerSensores.addTo(map);

        // 5. Controles de Camadas
        const overlayMaps = {
            "Talhões e APPs": layerTalhoes,
            "Estações IoT (ESP32)": layerSensores
        };

        L.control.layers(baseMaps, overlayMaps, { collapsed: false }).addTo(map);

        // Escala no Mapa
        L.control.scale({ imperial: false, position: 'bottomright' }).addTo(map);
    </script>
</body>
</html>


