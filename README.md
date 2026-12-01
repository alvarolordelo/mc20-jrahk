# MC20 × JRAHK — documentação técnica

**Revisão 1.2 — 01/12/2026.** Projeto de investigação da controladora original e adaptação JRAHK SN12G-OR-2500 à Moto Chefe Citycoco MC20 de 3.000 W, preservando painel e segurança.

## Controladoras (mapas separados)

| Controladora | Documentação | Mapas |
|---|---|---|
| MC20 original — SV-YH1.2-Mcu / WA18 | [Pinagem, medições e pesquisa consolidada](controladoras/mc20-original/README.md) | [16 vias](controladoras/mc20-original/conector-16-vias.svg) · [8 vias](controladoras/mc20-original/conector-8-vias.svg) |
| JRAHK — JR-CON-SN12G-OR-2500 | [Pinagem e ramais próprios](controladoras/jrahk/README.md) | [8 vias — sequência de trabalho](controladoras/jrahk/conector-8-vias.svg) |

Os mapas da JRAHK não devem ser interpretados como equivalências da MC20. As funções pendentes e os limites de evidência estão indicados em cada pasta.

## Estado da adaptação

- Motor: funcionamento suave e direção correta após autoaprendizado.
- Painel original: fio TXD roxo encontrado rompido na unidade avariada; causa da perda de indicação ainda não confirmada.
- JRAHK One-Line: compatibilidade de níveis, direção e protocolo pendente.
- Freios: preservar circuitos originais e validar corte de tração; não aplicar tensão externa ao Low Brake.
- Limitação de 45 km/h na WA18: ainda não comprovada.

## Arquivos compartilhados

- [CSV MC20 16 vias](docs/pinagem-mc20.csv)
- [Plano de testes da adaptação](docs/plano-de-testes.md)
- [Histórico de versões](CHANGELOG.md)

Fotografias originais e dossiês PDF integrais não publicados. O repositório registra descobertas consolidadas, não certifica compatibilidade elétrica.
