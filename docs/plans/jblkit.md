# Plano: leitura de L/R/estojo do JBL via JBLKit (#165)

Status: adiado a pedido do Lucas (2026-11-30). Nada implementado.

## Por que
O macOS não expõe os lados do JBL TUNE230NC TWS: o `IOBluetoothDevice` devolve só um nível único, que oscila (50% e depois 90% em minutos). O fix #164 (lados por chaves KVC) só vale para fones que as exponham. O BudDock já lê L, R e estojo desse fone e do TUNE FLEX por um canal BLE proprietário.

## O que o BudDock já tem (`BudDock/JBL`, sem pacote)
- Serviço `65786365-6C70-6F69-6E74-2E636F6D0000`; notifica em `…0001`, recebe escrita em `…0002`.
- Só duas escritas: `aa 9b 02 01 01` (ativa notificações) e `aa 25 01 00` (pede a bateria).
- Quadro `aa 25 <tam> 01 00 00 L R 00 CASO …`: bit 7 = carregando, 7 bits baixos = %, `0x7F` ou 0 = sem leitura (fica de fora, igual à regra do `QCYSides`).
- Periférico BLE anuncia com sufixo `-LE`; nome normalizado para casar com o áudio do macOS.
- Leitura vale 5 min; reconsulta a cada 2 min.

## Decisão
Pacote `JBLKit` em repo próprio (precedente: QCYKit, ADR 0008). BudDock e LogiBattery usam o mesmo código; o LogiBattery só lê.

## Passos (3 PRs)
1. **JBLKit**: extrair `JBLProtocol`, `JBLBatteryFrame`, `JBLBLEClient`, transporte e agendador, com os testes e fakes do BudDock. Tag `0.1.0`.
2. **BudDock**: trocar `BudDock/JBL` pelo pacote (`from:` no `project.yml`), sem mudar comportamento.
3. **LogiBattery**: adapter em `Core/BLE` (`JBLLiveReader`, uma leitura por scan, timeout, somente leitura, como `QCYLiveReader`) e `JBLSides` para `[DeviceSide]`. `LiveScanner` troca o item do sistema pelo resultado, casando por nome normalizado (sem `-LE`), e mantém os lados do sistema se a leitura expirar. Reusar `Device.sides`; popover, anel e widget não mudam (T13). ADR novo, `docs/ARCHITECTURE.md` e `docs/TESTING.md` no mesmo PR. Versão: `feat`, MINOR.

## Riscos
- Dois apps conectados ao mesmo fone por BLE (BudDock e LogiBattery) podem disputar a conexão: medir antes; se brigar, o LogiBattery só escuta anúncios ou leitura única com desconexão.
- Permissão de Bluetooth do LogiBattery já existe (QCY); confirmar o texto de uso.
- Protocolo é proprietário e medido em dois modelos (TUNE FLEX, TUNE 230NC TWS); firmware novo pode mudar o quadro.

## Testes
Quadro com L/R/estojo, bit de carga, `0x7F` e 0 fora, estojo sozinho sem lados, timeout mantém lados do sistema, normalização do nome `-LE`. Smoke com hardware fora do CI.
