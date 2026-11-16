Para configurar notificações locais no Flutter e alertar imediatamente o agricultor quando a umidade do solo enviada pelo ESP32 via MQTT cair abaixo de 20%, utilizamos o pacote flutter_local_notifications.
Abaixo está o passo a passo prático para implementar esse sistema de alerta crítico no seu aplicativo.
Passo 1: Adicionar a Dependência
No arquivo pubspec.yaml do seu projeto Flutter, adicione a dependência do plugin:



YAML
dependencies:
  flutter:
    sdk: flutter
  flutter_local_notifications: ^17.1.2


(Execute flutter pub get no seu terminal para baixar o pacote).
Passo 2: Criar o Serviço de Notificações (notification_service.dart)
Crie uma classe dedicada a inicializar o plugin de notificações e disparar o alerta visual e sonoro quando necessário:



Dart
import 'package:flutter_local_notifications/flutter_local_notifications.dart';
import 'package:flutter/material.dart';

class NotificationService {
  static final NotificationService _instance = NotificationService._internal();
  factory NotificationService() => _instance;
  NotificationService._internal();

  final FlutterLocalNotificationsPlugin flutterLocalNotificationsPlugin =
      FlutterLocalNotificationsPlugin();

  Future<void> init() async {
    // Configuração para Android (ícone padrão do app)
    const AndroidInitializationSettings initializationSettingsAndroid =
        AndroidInitializationSettings('@mipmap/ic_launcher');

    const InitializationSettings initializationSettings =
        InitializationSettings(android: initializationSettingsAndroid);

    await flutterLocalNotificationsPlugin.initialize(initializationSettings);
  }

  Future<void> dispararAlertaSeca(String deviceId, double umidade) async {
    const AndroidNotificationDetails androidDetails = AndroidNotificationDetails(
      'kultive_alertas_criticos', // ID do canal
      'Alertas de Irrigação',     // Nome do canal visível nas configurações do Android
      channelDescription: 'Notificações de umidade crítica do solo (< 20%)',
      importance: Importance.max,
      priority: Priority.high,
      color: Colors.red,
      playSound: true,
      enableVibration: true,
    );

    const NotificationDetails notificationDetails =
        NotificationDetails(android: androidDetails);

    // Dispara a notificação imediata
    await flutterLocalNotificationsPlugin.show(
      id: 0,
      title: '⚠️ Alerta de Seca no Talhão!',
      body: 'A estação $deviceId registrou umidade crítica de ${umidade.toStringAsFixed(1)}%. Verifique a irrigação!',
      notificationDetails: notificationDetails,
    );
  }
}


Passo 3: Inicializar no main.dart
Certifique-se de inicializar o serviço de notificações assim que o aplicativo for aberto:



Dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  
  // Inicializa o serviço de notificações locais
  await NotificationService().init();

  runApp(const MyApp());
}


Passo 4: Integrar com a Escuta MQTT
Quando a mensagem do ESP32 chegar via MQTT no seu serviço, adicione a verificação condicional para disparar a notificação caso a umidade seja menor que 20%:



Dart
// Dentro do seu callback MQTT onde o JSON é decodificado:
final Map<String, dynamic> dados = json.decode(payload);
String deviceId = dados['device_id'] ?? 'ESP32_01';
double umidade = (dados['soil_moisture'] as num).toDouble();

// Verifica se atingiu o nível crítico de seca
if (umidade < 20.0) {
  NotificationService().dispararAlertaSeca(deviceId, umidade);
}


