# Tornando o ESP8266 mais robusto #
Para isso, é necessário a instalação do [firmware NodeMCU] (https://github.com/nodemcu/nodemcu-firmware).

A API de comandos [pode ser encontrada aqui](https://github.com/nodemcu/nodemcu-firmware/wiki/nodemcu_api_en).

# Usando luatool para enviar códigos ao ESP8266 #
Para fazer o upload de um código no ESP8266, basta usar o software luatool, disponível [neste repositório](https://github.com/4refr0nt/luatool).

## Exemplo de uso do Luatool ##
Simples:

     sudo python luatool.py --port /dev/ttyACM0 --src init.lua --dest init.lua --verbose

Após enviado script, deve-se reiniciar o microcontrolador. Via serial basta digitar:

     node.restart()


**init.lua** é lido pelo bootstrap do microcontrolador.

**Atenção:** Não é possível enviar dados para o ESP8266 com o luatool se estiver com um monitor serial aberto!
