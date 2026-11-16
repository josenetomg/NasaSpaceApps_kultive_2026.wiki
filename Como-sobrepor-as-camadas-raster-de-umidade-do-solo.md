Para exibir camadas raster de satélites como SMAP (umidade do solo) ou GPM (precipitação) diretamente em um mapa interativo com Leaflet.js, existe um desafio técnico: os dados brutos da NASA vêm em formatos pesados (como HDF5, NetCDF ou GeoTIFFs globais). O navegador não consegue ler esses formatos diretamente.
Para resolver isso, existem três abordagens principais utilizadas no desenvolvimento geoespacial:
Abordagens para Renderizar Raster da NASA no Leaflet
Google Earth Engine (GEE) + Leaflet (Recomendado): O GEE processa os dados de SMAP/GPM na nuvem em tempo real e gera Tile URLs (XYZ) leves que o Leaflet consome instantaneamente como qualquer camada de mapa comum.
Serviços WMS (Web Map Service): Utilizar servidores públicos (como o NASA GIBS ou um GeoServer próprio) que já entregam os rasters recortados e coloridos em formato de imagem (PNG tiles).
Processamento Prévio (Python + GDAL): Baixar o arquivo NetCDF/HDF5 do SMAP/GPM, recortar para a região de interesse (ex: Minas Gerais), colorir (gerar paleta) e converter em Cloud Optimized GeoTIFFs (COGs) ou Tiles PNG para hospedar em um bucket S3.
Exemplo Prático: Adicionando Camada Raster (Tiles) no Leaflet
Se você estiver gerando os tiles via Google Earth Engine ou consumindo um serviço WMS/XYZ (como o NASA GIBS para GPM IMERG de chuva ou uma camada raster customizada), a implementação no Leaflet utiliza o método L.tileLayer.
Veja como atualizar o código da fazenda para incluir uma camada de Umidade do Solo (SMAP) e outra de Precipitação (GPM):



JavaScript
// ==========================================
// ADICIONANDO CAMADAS RASTER DE SATÉLITE
// ==========================================

// Exemplo 1: Camada de Precipitação (GPM IMERG - via WMS ou Tiles do GEE/NASA)
// Nota: Substitua a URL pelo endpoint real do seu servidor de tiles ou GEE MapID
const gpmRainLayer = L.tileLayer('https://gibs.earthdata.nasa.gov/wmts/epsg4326/best/GPM_3IMERG_Day/default/{time}/EPSG4326_4km/{z}/{y}/{x}.png', {
    time: '2026-05-20', // Data do evento de chuva
    tileSize: 512,
    attribution: 'NASA GPM / GIBS',
    opacity: 0.65 // Transparência para ver o satélite por baixo
});

// Exemplo 2: Camada de Umidade do Solo (SMAP - via Tile Server customizado ou GEE)
const smapSoilMoistureLayer = L.tileLayer('https://seu-servidor-tiles.com/smap_moisture/{z}/{x}/{y}.png', {
    attribution: 'NASA SMAP',
    opacity: 0.60
});

// Adicionando ao dicionário de camadas de sobreposição (Overlay Maps)
const overlayMaps = {
    "Talhões e APPs": layerTalhoes,
    "Estações IoT (ESP32)": layerSensores,
    "📡 Umidade do Solo (SMAP)": smapSoilMoistureLayer,
    "🌧️ Precipitação / Chuva (GPM)": gpmRainLayer
};

// Atualiza o controle de camadas no mapa
L.control.layers(baseMaps, overlayMaps, { collapsed: false }).addTo(map);


Dica de Engenharia para Dados do SMAP e GPM
Como os pixels originais do SMAP têm baixa resolução espacial (cerca de 9 km a 36 km) e o GPM tem resolução de ~10 km, ao sobrepô-los na fazenda de café o raster parecerá "pixelado". Para uma melhor experiência visual no app mobile:
Aplique interpolação bilinear ou bicúbica no servidor de tiles para suavizar as cores (gradientes contínuos).
Combine o dado de satélite de grande escala com o dado pontual do ESP32 instalado na fazenda para criar uma camada de krigagem ou interpolação local (mapa de calor refinado).
