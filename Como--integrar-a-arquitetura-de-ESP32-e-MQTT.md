Para integrar a arquitetura de ESP32 e MQTT com o conceito de visualização em mapa do Kultive App IoT (focado em estações de telemetria e sensores de campo), a melhor abordagem é estabelecer uma ponte bidirecional na nuvem. O ESP32 coleta dados de sensores (umidade do solo, temperatura, etc.) e publica via MQTT, enquanto o aplicativo mobile assina esses tópicos para renderizar a telemetria em tempo real sobre os talhões e envia comandos (como atuação de irrigação ou ajustes de amostragem) de volta ao campo.
Arquitetura de Comunicação MQTT (ESP32 ⇄ Broker ⇄ App Mobile)



[ ESP32 + Sensores ] ──(MQTT / Wi-Fi ou 4G)──► [ Broker MQTT (HiveMQ / EMQX / AWS IoT) ] ◄──(MQTT / WebSockets)── [ App Mobile (Flutter / React Native) ]


Publicação pelo ESP32: O microcontrolador lê periodicamente as portas analógicas/digitais ou barramentos I2C (ex: sensores de umidade do solo capacitivos, DHT22) e publica um payload JSON em um tópico estruturado.
Broker MQTT na Nuvem: Atua como o "correio central", gerenciando a entrega das mensagens.
Consumo pelo App Mobile: O aplicativo conecta-se ao broker MQTT (geralmente via protocolo seguro com suporte a WebSockets ou TCP) para exibir os dados instantâneos no mapa da fazenda.
1. Código Base para o ESP32 (Publicação de Sensores)
Este exemplo demonstra como conectar o ESP32 ao Wi-Fi e publicar dados simulados ou reais de sensores do solo e ambiente via MQTT usando a biblioteca PubSubClient.



C++
#include <WiFi.h>
#include <PubSubClient.h>

// Configurações de Rede Wi-Fi
const char* ssid = "SEU_SSID_WIFI";
const char* password = "SUA_SENHA_WIFI";

// Configurações do Broker MQTT (ex: broker público para testes ou broker próprio)
const char* mqtt_server = "broker.hivemq.com";
const int mqtt_port = 1883;

WiFiClient espClient;
PubSubClient client(espClient);

// Tópico MQTT exclusivo para esta estação/talhão
const char* mqtt_topic_pub = "kultive/estacao/talhao_01/telemetria";
const char* mqtt_topic_sub = "kultive/estacao/talhao_01/comando";

unsigned long lastMsg = 0;
const long interval = 5000; // Envia a cada 5 segundos

void setup_wifi() {
  delay(10);
  Serial.println();
  Serial.print("Conectando a ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi conectado!");
}

void callback(char* topic, byte* payload, unsigned int length) {
  Serial.print("Mensagem recebida no tópico [");
  Serial.print(topic);
  Serial.print("] ");
  
  String mensagem = "";
  for (int i = 0; i < length; i++) {
    mensagem += (char)payload[i];
  }
  Serial.println(mensagem);

  // Aqui você pode tratar comandos recebidos do aplicativo (ex: acionar relé de irrigação)
}

void reconnect() {
  while (!client.connected()) {
    Serial.print("Tentando conexão MQTT...");
    // ID único para o ESP32
    String clientId = "ESP32Client-Kultive";
    if (client.connect(clientId.c_str())) {
      Serial.println("Conectado ao Broker MQTT!");
      client.subscribe(mqtt_topic_sub); // Ouve comandos enviados pelo celular
    } else {
      Serial.print("falha, rc=");
      Serial.print(client.state());
      Serial.println(" nova tentativa em 5 segundos");
      delay(5000);
    }
  }
}

void setup() {
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, mqtt_port);
  client.setCallback(callback);
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  client.loop();

  unsigned long now = millis();
  if (now - lastMsg > interval) {
    lastMsg = now;

    // Leitura simulada de sensores (substitua pelas leituras reais nas portas ADC / I2C)
    float umidadeSolo = analogRead(34) * (100.0 / 4095.0); // Exemplo de leitura de umidade em %
    float temperatura = 26.5; 
    float tensaoBateria = 4.12;

    // Criando o payload em formato JSON leve
    String payload = "{";
    payload += "\"device_id\": \"ESP32_01\",";
    payload += "\"soil_moisture\": " + String(umidadeSolo, 1) + ",";
    payload += "\"temperature\": " + String(temperatura, 1) + ",";
    payload += "\"battery\": " + String(tensaoBateria, 2);
    payload += "}";

    Serial.print("Publicando telemetria: ");
    Serial.println(payload);
    
    client.publish(mqtt_topic_pub, payload.c_str());
  }
}

2. Integração no Aplicativo Mobile (Recepção e Envio via MQTT)
No lado do aplicativo mobile (desenvolvido em Flutter ou React Native), o fluxo MQTT opera da seguinte forma:
Biblioteca MQTT no App: Utiliza pacotes como mqtt_client (Flutter) ou react-native-mqtt.
Conexão em Tempo Real: O app se conecta ao mesmo broker utilizando um Client ID único e assina o tópico da estação (kultive/estacao/talhao_01/telemetria).
Atualização no Mapa: Quando uma nova mensagem JSON chega, o estado do aplicativo é atualizado instantaneamente, alterando a cor do marcador da estação no mapa (por exemplo: verde se a umidade estiver ideal, vermelho se estiver abaixo de um limite crítico).
Envio de Comandos do Celular para o ESP32: Quando o agricultor interage com o mapa e clica em "Enviar Comando" ou "Ativar Bomba", o aplicativo publica uma string JSON ou comando simples (ex: {"cmd": "irrigar_on"}) no tópico de comando (kultive/estacao/talhao_01/comando), que é imediatamente interceptado pela função callback() do ESP32 no campo.
