Para processar os dados do satélite SMAP (nível L4 - NASA/SMAP/SPL4SMGP/008) e gerar tiles (ladrilhos) georreferenciados para a região de Uberlândia e arredores (MG) usando Python, utilizamos a API do Google Earth Engine (GEE).
O script abaixo extrai a umidade do solo na camada superficial (0-5 cm), calcula a média para o período desejado, recorta para os limites da região e gera uma URL de Tiles (XYZ) que pode ser consumida diretamente pelo Leaflet.js no seu aplicativo.
Script Python (Google Earth Engine)



Python
import ee

# 1. Inicializar a API do Google Earth Engine
# (Nota: É preciso ter executado 'earthengine authenticate' previamente no terminal)
try:
    ee.Initialize()
except Exception as e:
    ee.Authenticate()
    ee.Initialize()

# 2. Definir a Região de Interesse (ROI) - Uberlândia e região (MG)
# Polígono delimitando a área de abrangência no Triângulo Mineiro
uberlandia_geom = ee.Geometry.Polygon([[
    [-48.55, -18.70],
    [-47.85, -18.70],
    [-47.85, -19.25],
    [-48.55, -19.25],
    [-48.55, -18.70]
]])

# 3. Carregar a coleção de dados SMAP L4 (Superfície - 0 a 5 cm)
# Coleção oficial atualizada no catálogo do GEE
smap_collection = ee.ImageCollection('NASA/SMAP/SPL4SMGP/008') \
    .filterBounds(uberlandia_geom) \
    .filterDate('2026-01-01', '2026-05-30') \
    .select('sm_surface') # Banda de umidade do solo superficial (m³/m³)

# 4. Reduzir a coleção tirando a média do período e recortando para a região
smap_mean = smap_collection.mean().clip(uberlandia_geom)

# 5. Definir a paleta de visualização (Do seco ao úmido)
vis_params = {
    'min': 0.05,
    'max': 0.45,
    'palette': ['#d73027', '#fc8d59', '#fee08b', '#d9ef8b', '#91cf6d', '#1a9850']
}

# 6. Gerar o Map ID e a URL de Tiles (XYZ) para o Leaflet
map_id_dict = smap_mean.getMapId(vis_params)
tile_url = map_id_dict['tile_fetcher'].url_format

print("=== URL DE TILES GERADA COM SUCESSO ===")
print(tile_url)


Como integrar o resultado no Leaflet.js
A string impressa no console (tile_url) contém a estrutura de coordenadas {z}/{x}/{y} do Earth Engine. Para exibi-la de forma dinâmica no mapa da fazenda em Leaflet que montamos anteriormente, basta registrar a camada assim:



JavaScript
// URL gerada pelo script Python do Google Earth Engine
const smapEarthEngineLayer = L.tileLayer('https://earthengine.googleapis.com/v1/projects/earthengine-legacy/maps/SEU_MAP_ID_GERADO/{z}/{x}/{y}?token=SEU_TOKEN', {
    attribution: 'NASA SMAP / Google Earth Engine',
    opacity: 0.60
});

// Adiciona ao controle de camadas do mapa
overlayMaps["📡 Umidade SMAP (Nuvem GEE)"] = smapEarthEngineLayer;


