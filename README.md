# Zigbee2MQTT: dispositivo saiu da rede (Telegram)

Avisa no Telegram quando um dispositivo sai da rede Zigbee e permite abrir, renovar ou fechar o pareamento pelos botões da própria mensagem.

[![Importar blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fandregoncalvespires%2Fz2m-device_leave%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fandregoncalvespires%2Fz2m_device_leave.yaml)

## Requisitos

- Home Assistant 2026.3 ou mais recente
- Zigbee2MQTT e integração MQTT
- Integração Telegram bot em modo *polling* ou *webhooks* (em *broadcast* os botões não funcionam)

## Instalação

1. Clique no botão acima ou vá em **Configurações > Automações e cenas > Blueprints > Importar blueprint** e cole:

   ```
   https://github.com/andregoncalvespires/z2m-device_leave/blob/main/blueprints/automation/andregoncalvespires/z2m_device_leave.yaml
   ```

   Use o endereço do arquivo, como acima. O endereço da página do repositório não funciona na importação.

2. Crie uma automação a partir do blueprint e preencha os campos.

| Campo | Padrão | Descrição |
|---|---|---|
| Bot do Telegram | | Bot que envia o aviso |
| Chat ID | | Chat que recebe o aviso |
| Tópico base do Zigbee2MQTT | `zigbee2mqtt` | Igual ao `base_topic` do Zigbee2MQTT |
| Nome da rede | `Zigbee` | Nome exibido nas mensagens |
| Tempo de pareamento | 254 s | Tempo em que a rede fica aberta |

Tem mais de uma rede? Crie uma automação para cada uma, com o respectivo tópico base.

## Limitação

O aviso depende do evento `device_leave`, enviado quando o dispositivo sai da rede. Bateria descarregada, falta de energia ou perda de sinal normalmente não geram esse evento.
