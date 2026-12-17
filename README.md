# asterisk-app-codigo

Dialplan Asterisk (`app_codigo.conf`) com o contexto `[APP_CODIGO]`.

## Funcionamento

1. Toca um áudio e lê até 4 dígitos (código) do chamador, com timeout de 5s.
2. Na primeira tentativa usa o áudio principal; nas demais, o áudio de erro.
3. Se o código existir no contexto `tradutor-ddr-CODIGOS`, a chamada é direcionada para ele.
4. Se nada for digitado ou o código for inválido, repete até `MAXTRY` (2) tentativas.
5. Esgotadas as tentativas, envia a chamada para a fila `gcallcenter-MARLEIDE`, toca `vm-goodbye` e desliga.

## Uso

Inclua o arquivo na configuração do Asterisk (ex.: `#include app_codigo.conf` no `extensions.conf`) e recarregue o dialplan (`dialplan reload`).
