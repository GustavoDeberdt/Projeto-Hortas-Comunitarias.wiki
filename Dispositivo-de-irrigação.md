Desenvolvemos um dispositivo de irrigação automática para hortas, utilizando componentes eletrônicos que medem continuamente as condições ambientais e controlam a irrigação de forma inteligente e remota. A seguir, um resumo do dispositivo e de cada um dos seus componentes:

Dispositivo Geral

O sistema de irrigação automática é baseado no microcontrolador ESP32, que utiliza sensores de temperatura e umidade (DHT22), um sensor de luminosidade (LDR), e um módulo relé para controlar uma bomba de água. O sistema coleta dados ambientais, processa essas informações, e controla a irrigação da horta, enviando os dados para um servidor MQTT para monitoramento remoto.

![image](https://github.com/GustavoDeberdt/Projeto-Hortas-Comunitarias/assets/111803994/c67193f8-2916-4c5b-a0b6-343d4c7de4ea)


Componentes e Suas Funções

ESP32

Função: Microcontrolador central com capacidades Wi-Fi e Bluetooth, responsável por coletar dados dos sensores, processar as informações e controlar o módulo relé.
Conexões: Alimentação (3.3V e GND), sensores (GPIO 15 para DHT22, GPIO 32 para LDR), e módulo relé (GPIO 22).

![image](https://github.com/GustavoDeberdt/Projeto-Hortas-Comunitarias/assets/111803994/84ba69b9-7538-413b-8221-20b10524dfc1)



Sensor de Temperatura e Umidade (DHT22)

Função: Mede a temperatura e a umidade do ar, fornecendo dados para determinar a necessidade de irrigação.
Conexões: VCC (3.3V), GND, e saída de dados (GPIO 15 do ESP32).

![image](https://github.com/GustavoDeberdt/Projeto-Hortas-Comunitarias/assets/111803994/5ab73621-a85e-4441-bc39-fe246bafd94f)



Sensor de Luminosidade (LDR)

Função: Mede a intensidade da luz para ajustar a irrigação, preferindo horários mais frescos do dia.
Conexões: VCC (3.3V), GND, e saída de sinal analógico (GPIO 32 do ESP32).

![image](https://github.com/GustavoDeberdt/Projeto-Hortas-Comunitarias/assets/111803994/15a73643-6850-47c1-8a44-dd8500f21a6b)



Módulo Relé

Função: Atua como um interruptor eletrônico, ligando ou desligando a bomba de água conforme os comandos do ESP32.
Conexões: VCC (5V do ESP32), GND, e pino de controle (IN) (GPIO 22 do ESP32), com as saídas do relé ligadas à bomba de água.

![image](https://github.com/GustavoDeberdt/Projeto-Hortas-Comunitarias/assets/111803994/1d8833a7-d1e3-4dba-a349-673bc6e3a68f)



Esse dispositivo garante uma irrigação eficiente e controlada automaticamente, promovendo um ambiente ideal para o crescimento das plantas na horta.






