# MC20 × JRAHK — documentação técnica

**Versão 1.0 — 29/11/2026.** Projeto de adaptação da controladora JRAHK SN12G-OR-2500 à MC20 Citycoco 3000 W, preservando o painel e os circuitos de segurança originais. Há uma segunda MC20 idêntica funcionando para comparação.

## Conector original de 16 vias

![Diagrama validado pelo proprietário](diagramas/conector-mc20-16-vias.svg)

Vista frontal, trava para cima, TXD no canto superior direito. Numeração de trabalho, não oficial. As seis cores e posições foram confirmadas pelo proprietário. As funções elétricas não foram validadas.

| Pino | Inscrição | Cor | Função / estado |
|---|---|---|---|
| 4 | F3 | Vermelho/preto | Desconhecida nesta unidade; não presumir One-Line |
| 8 | TXD | Roxo | Transmissão de dados provável; fio rompido; hipótese de marcha e velocidade |
| 11 | K1 | Azul/branco | Possível entrada de seleção de marcha; testar |
| 12 | K2 | Vermelho/amarelo | Possível entrada de seleção de marcha; testar |
| 15 | C | Cinza | Desconhecida |
| 16 | A3 | Verde-claro | Desconhecida |

As outras dez vias estão vazias no chicote observado. O diagrama substitui as versões anteriores com cores trocadas.

## Estado da adaptação

- Motor: funcionamento suave e direção correta relatados após autoaprendizado.
- Painel: ausência de velocidade e marcha, fio roxo TXD encontrado partido. Causa provável, ainda não confirmada por teste após reparo.
- JRAHK: candidato de saída One-Line verde/amarelo, conforme levantamento anterior; conferir na unidade e comparar níveis/protocolo. Não ligar por semelhança de nomes.
- Freios: intenção de migrar do High Brake para Low Brake, preservando luz de freio e evitando tensão externa no Low Brake. Lógica de contatos e regeneração ainda não confirmadas.

## Arquivos

- [Pinagem CSV](docs/pinagem-mc20.csv)
- [Plano de testes](docs/plano-de-testes.md)
- [Histórico de versões](CHANGELOG.md)
- Fotografias originais da placa: disponíveis no pacote local, publicação pendente.
- Referência: https://jrahk.com/jr-con-sn12g-or-2500/

Esta é a versão da documentação, não uma certificação de segurança ou compatibilidade elétrica.
