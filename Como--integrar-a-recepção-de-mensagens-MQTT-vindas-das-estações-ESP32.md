Para integrar a recepção de mensagens MQTT vindas das estações ESP32 diretamente em um mapa interativo no Flutter, utilizamos o pacote mqtt_client. O aplicativo atua como um subscriber (assinante) do tópico MQTT, escutando em tempo real os pacotes JSON enviados pelos dispositivos no campo e atualizando a posição e os dados dos marcadores no mapa.
1. Adicionar a Dependência MQTT
No arquivo pubspec.yaml do seu projeto Flutter, adicione o pacote oficial de MQTT:



YAML
dependencies:
  flutter:
    sdk: flutter
  mqtt_client: ^10.4.1
  flutter_map: ^7.0.0 # Ou outro pacote de mapas de sua preferência


(Execute flutter pub get no terminal).
2. Criar o Serviço MQTT (mqtt_service.dart)
Este serviço gerencia a conexão com o Broker MQTT, a inscrição (subscribe) no tópico das estações de café e o tratamento das mensagens recebidas:



Dart
import 'dart:convert';
import 'package:mqtt_client/mqtt_client.dart';
import 'package:mqtt_client/mqtt_server_client.dart';

class MqttService {
  late MqttServerClient client;
  final String broker = "broker.hivemq.com"; // Seu broker (ex: HiveMQ, EMQX ou local)
  int port = 1883;
  String clientId = "KultiveMobile_${DateTime.now().millisecondsSinceEpoch}";

  // Callback acionado sempre que um dado novo chega do ESP32
  Function(Map<String, dynamic>)? onTelemetryReceived;

  Future<void> conectar() async {
    client = MqttServerClient(broker, clientId);
    client.port = port;
    client.keepAlivePeriod = 60;
    client.logging(on: false);
    client.secure = false; // Mude para true se usar SSL/TLS

    final connMessage = MqttConnectMessage()
        .withClientIdentifier(clientId)
        .startClean()
        .withWillQos(MqttQos.atLeastOnce);
    
    client.connectionMessage = connMessage;

    try {
      print("Conectando ao Broker MQTT...");
      await client.connect();
    } catch (e) {
      print("Exceção ao conectar MQTT: $e");
      client.disconnect();
      return;
    }

    if (client.connectionStatus!.state == MqttConnectionState.connected) {
      print("Conectado com sucesso ao Broker MQTT!");

      // Tópico curinga para escutar todas as estações de café da fazenda
      const topic = "kultive/estacao/+/telemetria";
      client.subscribe(topic, MqttQos.atLeastOnce);

      // Ouvinte de mensagens recebidas em tempo real
      client.updates!.listen((List<MqttReceivedMessage<MqttMessage?>> c) {
        final recMessage = c[0].payload as MqttPublishMessage;
        final payload = MqttPublishPayload.bytesToStringPayload(recMessage.payload.message);

        try {
          final Map<String, dynamic> data = json.decode(payload);
          if (onTelemetryReceived != null) {
            onTelemetryReceived!(data); // Passa o JSON para a UI
          }
        } catch (e) {
          print("Erro ao decodificar JSON do ESP32: $e");
        }
      });
    } else {
      print("Falha na conexão MQTT. Status: ${client.connectionStatus}");
    }
  }

  void desconectar() {
    client.disconnect();
  }
}


3. Integrar no Mapa do Aplicativo (mapa_screen.dart)
Na tela do mapa, inicializamos o MqttService e atualizamos o estado da tela sempre que o ESP32 publicar um novo pacote de umidade ou temperatura:



Dart
import 'package:flutter/material.dart';
import 'package:flutter_map/flutter_map.dart';
import 'package:latlong2/latlong.dart';
import 'mqtt_service.dart';

class MapaTalhoesScreen extends StatefulWidget {
  @override
  _MapaTalhoesScreenState createState() => _MapaTalhoesScreenState();
}

class _MapaTalhoesScreenState extends State<MapaTalhoesScreen> {
  final MqttService _mqttService = MqttService();
  
  // Armazena os dados das estações recebidos via MQTT (chave = device_id)
  Map<String, Map<String, dynamic>> estacionesData = {};

  @override
  void initState() {
    super.initState();
    _iniciarMqtt();
  }

  void _iniciarMqtt() async {
    // Configura o que acontece quando chega telemetria do ESP32
    _mqttService.onTelemetryReceived = (dados) {
      setState(() {
        String deviceId = dados['device_id'] ?? 'desconhecido';
        estacionesData[deviceId] = dados; // Atualiza dados em tempo real
      });
      print("Dados atualizados no mapa para: ${dados['device_id']}");
    };

    await _mqttService.conectar();
  }

  @override
  void dispose() {
    _mqttService.desconectar();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text("Kultive IoT — Telemetria ao Vivo"),
        backgroundColor: Color(0xFF1B4D3E),
      ),
      body: FlutterMap(
        options: MapOptions(
          initialCenter: LatLng(-18.7250, -48.2100), // Região Uberlândia/Araguari
          initialZoom: 14.0,
        ),
        children: [
          TileLayer(
            urlTemplate: 'https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}',
            userAgentPackageName: 'com.kultive.app',
          ),
          MarkerLayer(
            markers: [
              // Exemplo de Marcador dinâmico baseado no ESP32 #01
              Marker(
                point: LatLng(-18.7195, -48.2135),
                width: 80,
                height: 80,
                child: GestureDetector(
                  onTap: () {
                    // Exibe pop-up com dados do ESP32
                    final dados = estacionesData['ESP32_01'];
                    showDialog(
                      context: context,
                      builder: (ctx) => AlertDialog(
                        title: Text("Estação ESP32 #01"),
                        content: Text(
                          dados != null
                              ? "Umidade: ${dados['soil_moisture']}%\nTemperatura: ${dados['temperature']}°C\nBateria: ${dados['battery']}V"
                              : "Aguardando primeiro pacote MQTT...",
                        ),
                      ),
                    );
                  },
                  child: Container(
                    decoration: BoxDecoration(
                      color: Color(0xFF1B4D3E),
                      shape: BoxShape.circle,
                      border: Border.all(color: Colors.white, width: 2),
                    ),
                    child: Icon(Icons.sensors, color: Colors.white, size: 28),
                  ),
                ),
              ),
            ],
          ),
        ],
      ),
    );
  }
}


