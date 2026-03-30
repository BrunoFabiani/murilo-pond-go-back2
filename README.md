# murilo-pond-go-back2

## Sensores 

- Sensor digital: botão
- Pino utilizado: GP2
- Faixa esperada: LOW e HIGH

- Sensor analógico: potenciômetro
- Pino utilizado: GP26, correspondente ao A0
- Faixa esperada: 0 a 1023, 0% a 100%, 0V a 3.3V

## Frameworks e Ferramentas Utilizadas

- Arduino Framework
- Raspberry Pi Pico W
- Wokwi
- WiFi.h
- HTTPClient.h
- Private Wokwi IoT Gateway
- wokwigw



Este projeto foi desenvolvido para a Atividade Ponderada 2, com o objetivo de integrar o Raspberry Pi Pico W a um sistema de monitoramento já existente. A proposta foi implementar a leitura de sensores digitais e analógicos, realizar a conexão com a rede Wi‑Fi e preparar o envio de telemetria para o backend desenvolvido na Atividade 1.

Para os testes, foi utilizado o simulador Wokwi, com um botão representando o sensor digital e um potenciômetro representando o sensor analógico. Os resultados foram acompanhados pelo monitor serial e comparados com o comportamento esperado do backend.

### Sensores digitais

 ![Sensor digital](image1.png)
Ele lê com o digital read o input da entrada 2. Se a leitura não é igual a leitura anterior ele chama o millis() pra marcar quando mudou. Caso o tempo maior que 50ms tenha passado ele muda o estado da variavel (que esta ratreando o estado) e checa se mudou de LOW pra HIGH ou de HIGH pra LOW.

### Sensores Analógicos
![Sensores Analógicos](image2.png)
Ele lê o valor analógico da entrada A0 com analogRead(). Depois disso, ele pega as 10 últimas leituras para fazer uma média móvel e suavizar o valor. Em seguida, ele aplica uma calibração com valor mínimo e máximo esperados, e faz o tratamento de escala convertendo a leitura em média, porcentagem e tensão.

### Conectividade Wi-Fi
![Wi-Fi](image4.png)
Ele consegue se conectar à rede Wi‑Fi corretamente, o que é comprovado pela mensagem de sucesso e pelo IP atribuído no monitor serial. Com o uso do Private Wokwi IoT Gateway, também foi possível enviar a telemetria para o backend da Atividade 1 utilizando a rota `/telemetry`.
![Wokwigw](image6.png)

### Envio de Telemetria

![Telemetria](image5.png)
O firmware foi configurado para enviar os dados no mesmo formato esperado pelo backend da Atividade 1, contendo os campos `device_id`, `timestamp`, `sensor_type`, `reading_nature` e `value`. Durante os testes, o backend recebeu as requisições corretamente e respondeu com status `201`, comprovando o envio bem-sucedido da telemetria.

## Configuração de Rede

  - SSID utilizado no simulador: `Wokwi-GUEST`
  - Senha utilizada no simulador: vazia
  - Host utilizado para integração local: `host.wokwi.internal`
  - Porta utilizada: `8080`
  - Rota utilizada: `/telemetry`

  ## Como Executar

  1. Subir o backend da Atividade 1 com `docker compose up --build`
  2. Rodar o wokwigw
  3. No Wokwi, ativar `Enable Private Wokwi IoT Gateway` no Wokwi
  4. Rodar a simulação
  5. Acompanhar o monitor serial e os logs do backend

