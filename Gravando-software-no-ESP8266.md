# Ferramentas #
Para fazer o upload de um código no ESP8266, basta usar o software luatool, disponível [neste repositório](https://github.com/4refr0nt/luatool).

## Exemplo de uso do Luatool ##
Simples:

     sudo python luatool.py --port /dev/ttyACM0 --src init.lua --dest init.lua --verbose

** init.lua ** é lido pelo bootstrap do microcontrolador.

** Atenção: ** Não é possível enviar dados para o ESP8266 com o luatool se estiver com um monitor serial aberto!