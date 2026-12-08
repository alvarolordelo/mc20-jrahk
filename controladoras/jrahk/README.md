[English — full section](../../README.en.md#jrahk) · [Português — página principal](../../README.md)

# JRAHK — JR-CON-SN12G-OR-2500

Revisão documental 1.2 — 01/12/2026. Etiqueta relatada: 36/48/60/72/84 V, 45 A, High/Low Electrical Level. [Referência do fabricante](https://jrahk.com/jr-con-sn12g-or-2500/).

## Mapas próprios da JRAHK

### Conector de 8 vias — numeração de trabalho ditada em 27/11

![Mapa de cores JRAHK](conector-8-vias.svg)

| Pino de trabalho | Cor relatada |
|---|---|
| 1 | Amarelo/preto |
| 2 | Laranja |
| 3 | Vermelho |
| 4 | Marrom/branco |
| 5 | Verde/preto |
| 6 | Azul |
| 7 | Verde/marrom |
| 8 | Preto |

Este registro conserva a sequência de cores mais recente informada pelo proprietário, não é pinagem oficial. Houve mapas anteriores com outras cores, numeração e vistas espelhadas. Orientação física e associação individual de funções precisam ser confirmadas antes de repinar. Não usar como equivalência com os conectores da MC20.

### Conectores/ramais identificados no histórico

| Ramal | Fios / estado |
|---|---|
| Motor BLDC | Azul, verde, amarelo — três fases |
| Hall | Vermelho +5 V, preto GND e sinais Hall; mapa completo pendente |
| Acelerador Hall | Vermelho +5 V, preto GND, verde sinal (registro de trabalho; conferir antes de ligar) |
| Autoaprendizado | Dois fios brancos; funcionamento suave e direção correta confirmados no teste |
| Low Brake | Amarelo/preto, referência preta; cerca de 4,5–4,78 V em repouso relatados |
| High Brake | Roxo, conforme identificação anterior; compatibilidade elétrica permanente não confirmada |
| One-Line | Verde/amarelo citado como candidato; protocolo/direção não validados |

O motor da MC20 funcionou com a JRAHK após autoaprendizado. Painel e integração do alarme ainda não validados. Não interligar saídas de comunicação nem aplicar 12 V à entrada Low Brake. Preservar corte de tração pelos freios.

## Pendências

Confirmar fisicamente vista frontal/traseira, ocupação, cores e continuidade do conector de 8 vias; confrontar o diagrama do fabricante com a unidade. Não atribuir funções aos oito números com base apenas nas cores. Mapa antigo de equivalências MC20/JRAHK não constitui ligação autorizada.

[Plano de testes da adaptação](../../docs/plano-de-testes.md) · [MC20 original (documentação separada)](../mc20-original/README.md)
