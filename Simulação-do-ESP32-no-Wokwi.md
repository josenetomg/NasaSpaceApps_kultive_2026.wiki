O Wokwi (wokwi.com) permite simular o ESP32, sensores e displays diretamente no navegador, suportando conexões MQTT via WebSocket.
Componentes no Diagrama (diagram.json do Wokwi):
Placa ESP32 DevKit V1
Sensor de Umidade de Solo Capacitivo (simulado por um potenciômetro conectado à porta analógica GPIO 34).
Um LED RGB ou LED simples (GPIO 2) para indicar o alerta visual de umidade crítica.
Código no Wokwi (sketch.ino):
Utilize o código base MQTT . Ao girar o potenciômetro no simulador do Wokwi, o valor da umidade simulada desce abaixo de 20%, disparando o aviso no console e alterando o estado publicado via MQTT para o broker público (ex: broker.hivemq.com).

