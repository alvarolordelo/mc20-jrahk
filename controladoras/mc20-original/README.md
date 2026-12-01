# MC20 original — SV-YH1.2-Mcu / WA18

Revisão 1.2, 01/12/2026. Moto Chefe Citycoco MC20, 3.000 W, 60 V nominais, código 815628, MCU XCM-V NR116 2134-E (identificação do proprietário). Unidade boa e unidade avariada. Documento de investigação, não manual OEM.

## Mapas de conectores

### 16 vias — vista frontal, trava para cima

![Mapa de 16 vias](../../diagramas/conector-mc20-16-vias.svg)

| 1 F5 | 2 A4 | 3 ZL | 4 F3 | 5 Q | 6 5V | 7 GND | 8 TXD |
|---|---|---|---|---|---|---|---|
| 9 F2 | 10 DV | 11 K1 | 12 K2 | 13 F4 | 14 RXD | 15 C | 16 A3 |

| Pino | Inscrição | Fio | Estado |
|---|---|---|---|
| 4 | F3 | Vermelho/preto | +5 V em aberto; função não confirmada |
| 8 | TXD | Roxo | Rompido na unidade avariada; função não confirmada |
| 11 | K1 | Azul/branco | Seleção da primeira marcha medida |
| 12 | K2 | Amarelo sólido | Seleção da terceira marcha medida; correção da v1.0 |
| 15 | C | Cinza | Rastreado até fio roxo do alarme |
| 16 | A3 | Verde-claro | Rastreado até fio azul do alarme |

Outras dez vias vazias. Numeração de trabalho; vista traseira espelhada.

### 8 vias — mapa de trabalho da serigrafia

![Mapa de 8 vias](conector-8-vias.svg)

| 1 | 2 | 3 | 4 |
|---|---|---|---|
| YB+ | SL/F6 | L | 4.3V |
| VCC (5) | SH/SL (6) | SD (7) | GND (8) |

Conferir serigrafia física antes de usar. GND é referência utilizada; funções das outras vias ainda não validadas. Não confundir SL/F6 com SH/SL. Não há inscrição XS nos três blocos registrados.

### 6 vias — Hall

| HC | HA | HB |
|---|---|---|
| 5V | TDO | GND |

Alimentação Hall medida: 5,02 V. Função TDO não confirmada; não presumir porta de programação.

## Medições de bancada

K1/K2 foram medidos com referência ao verde do conector separado do seletor (continuidade desse verde específico ao GND comum não registrada).

| Marcha | K1 | K2 |
|---|---:|---:|
| 1 | 0 V | ≈5 V |
| 2 | ≈5 V | ≈5 V |
| 3 | ≈5 V | 0 V |

Seleção ativa em nível baixo nas posições extremas. Velocidade real e limites de rotação/corrente por marcha não determinados.

F3: conector avulso fêmea vermelho/preto, +5 V na unidade boa; verde avulso macho adjacente mediu 0,3 Ω até GND do bloco de 8 vias, incluindo pontas. A proximidade física não comprova equivalência nem segurança de conexão.

| Medição | Boa | Avariada |
|---|---|---|
| SL/F6–GND, polaridades opostas | 5,136 / 3,867 MΩ | 5,280 / 3,880 MΩ |
| SL/F6–5V, polaridades opostas | 5,168 / 3,914 MΩ | 5,180 / 3,822 MΩ (no 000) |
| SL/F6–GND ligada | ≈0,8 mV | — |
| L–GND ligada | 5,022 V | — |
| L–GND, polaridades opostas | — | 5,343 / 3,890 MΩ |
| L–5V, polaridades opostas | — | 5,313 / 3,870 MΩ |

SL/F6 tem continuidade registrada com ambos os lados do jumper 000 e um pad vazio. Sem mudança relevante nas três marchas e com freio; ao acelerar, 0,8→1,2 mV; após desligar, transiente relatado de 16,4 mV. Teste anterior de aterramento não reduziu a velocidade indicada; não repetir sem comprovação. Houve divergência histórica kΩ/MΩ; conferir visor. L→A/B/C/D: 3,858 / 3,845 / 3,840 / 3,860 MΩ; C–D 10,03 kΩ (pontos de bancada, não pino C). X/Y: cada um 0,632 V em direta e OL em reversa; leituras de resistência 20 kΩ e 3,86 MΩ, associação/topologia a conferir.

## Investigação comparativa (fases 1–3)

- White Siberia LKY-MTD12-1.2: F3 = limitação de velocidade por software; LCD separado; L = seleção de partida. ZL, F3, Q, 5V e GND aparecem na mesma ordem relativa. **Outra revisão**, sem polaridade de acionamento comprovada na WA18. [Esquema oficial](https://white-siberia.ru/upload/iblock/1e4/zsv8yuib1khrrv260otamj4wwv52x6jx.pdf).
- [Electrotransport, relato #2413](https://electrotransport.ru/index.php?topic=16367.2412): 29/30 inscrições coincidem por bloco (DV/DY diverge); outras fotos do fórum têm arranjo físico diferente. SL/F6 como limite de velocidade e L como limite de potência são conjecturas do autor; F3 também aparece como comunicação de um fio em outra variante.
- [SHB0768F](https://www.monorim.it/en/esc-controllers/1873-brushless-sine-wave-motor-controller-kit-48v-84v-50a-3000w-throttle-display.html): F3 LCD, L freio baixo, K1/K2 marchas, C roda, A3 antifurto, conforme ficha comercial de outra placa.
- Mangosteen M1S-45: dossiê de homologação e9*168/2013*11759*02 e ensaio IDIADA CN21030714 declaram corte a 530 rpm e resultado de 45 km/h; M1S-25, 280 rpm e 25 km/h. Não transferir RPM sem medir circunferência da roda e calibrar.
- [CN200983567Y](https://patents.google.com/patent/CN200983567Y/zh): exemplo analógico por frequência Hall e potenciômetro. [CN102874371A](https://patents.google.com/patent/CN102874371A/zh): configuração serial persistente. Não identificados na WA18.
- Fase audiovisual: [Fanco 37 km/h](https://www.youtube.com/watch?v=GqNc_pe5IlA), [Fanco 45 km/h](https://www.youtube.com/watch?v=Ywxrx5FVAhk), [Rooder](https://www.youtube.com/watch?v=vbg0dIKmBh4), [Citycoco Harley](https://www.youtube.com/watch?v=9-sEkvzkKP8), [Moto Chefe X12](https://www.youtube.com/watch?v=yMSEUiba6Ak), [White Siberia Trike](https://www.youtube.com/watch?v=Y8iCCSg9buU). Descrições/prévias consultadas; quadros reproduzíveis do YouTube indisponíveis. Quadros reais do Rutube e prévia do Bilibili não identificaram a WA18.
- Fabricantes candidatos: [Wuxi Xincheng](https://www.xcmmcu.com/) e [Taizhou Chifeng](https://www.tzchifeng.com/). Nenhum vínculo exato comprovado. XCM-K/SH79F1611U e Renesas 78K0R são hipóteses comparativas incompatíveis; [programador experimental](https://github.com/stancecoke/Parameter-Setting-Tool-for-EBike-Controller) não validado para NR116.

**Prioridade:** F3 (evidência comparativa forte), SL/F6 (função indeterminada), L (atribuições conflitantes). Não há esquema original, OEM, firmware ou método de limite de 45 km/h comprovado para WA18. Preservar chicote original e usar rastreio desenergizado, referência de medição validada e observação passiva profissional. Não ligar fios avulsos, injetar tensão, alterar freios ou gravar firmware desconhecido.

[CSV de 16 vias](../../docs/pinagem-mc20.csv) · [Plano de testes da adaptação](../../docs/plano-de-testes.md)
