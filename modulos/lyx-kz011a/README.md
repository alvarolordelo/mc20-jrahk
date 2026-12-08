[English — full section](../../README.en.md#rf-module) · [Português — página principal](../../README.md)

# LYX-KZ011A

![Mapa lógico](conector-5-vias.svg)

### LYX-KZ011A / S-DH237 — relé RF

Módulo identificado nas fotos e vídeo fornecidos pelo operador. Relé Songle SRD-12VDC-SL-C, bobina de 12 V; controle remoto RF. Cinco bornes, conforme vista frontal da foto de referência e legenda do verso.

| Borne | Inscrição | Cor observada no chicote da foto | Função |
|---|---|---|---|
| 1 | NC | Verde | Contato normalmente fechado |
| 2 | COM | Preto | Comum |
| 3 | NO | Vermelho | Contato normalmente aberto |
| 4 | +V | Vermelho | Alimentação positiva 12 V |
| 5 | −V | Preto | Retorno de alimentação |

Os três primeiros são contatos, não entradas lógicas. A ordem deve ser confirmada na serigrafia da unidade antes de qualquer conexão. O módulo possui inscrições OUTSET, 1=M, 2=T e 3=L. O vídeo de referência apresenta modos de programação e limpeza de configurações; a limpeza não equivale a reset operacional. A função de memória após interrupção de alimentação ainda não foi confirmada.

| Momento do vídeo | Conteúdo identificado |
|---|---|
| 00:35–00:40 | Alimentação e demonstração COM/NO |
| 01:00 | Modo pulso |
| 01:13 | Modo paralelo A/B |
| 01:24 | Modo padrão |
| 01:38 | Modo temporizado |
| 01:52 / 02:10 | Modos 5 e 6, detalhes pendentes |
| 02:37 | Limpeza de configurações |

**Escopo:** identificação do módulo e ensaio independente de bancada. Não há integração RF homologada na MC20. Não utilizar farol, freios, seletor ou outros comandos de segurança para mascarar ou desativar limitadores em circulação. K2 é entrada lógica de 5 V, não fonte de 12 V. Preservar iluminação e chicote originais. A tensão e capacidade de VCC do conector de 8 vias ainda não foram verificadas.
