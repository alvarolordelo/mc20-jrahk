[English — full section](../../README.en.md#original-mc20) · [Português — página principal](../../README.md)

# MC20 original — SV-YH1.2-Mcu / WA18

Revisão 2.0, 08/12/2026. Moto Chefe Citycoco MC20, 3.000 W, 60 V nominais, código 815628, MCU XCM-V NR116 2134-E (identificação do proprietário). Unidade boa e unidade avariada. Documento de investigação, não manual OEM.

## Mapas de conectores

### 16 vias — vista frontal, trava para cima

![Mapa de 16 vias](conector-16-vias.svg)

| 1 F5 | 2 A4 | 3 ZL | 4 F3 | 5 Q | 6 5V | 7 GND | 8 TXD |
|---|---|---|---|---|---|---|---|
| 9 F2 | 10 DV | 11 K1 | 12 K2 | 13 F4 | 14 RXD | 15 C | 16 A3 |

| Pino | Inscrição | Fio | Estado |
|---|---|---|---|
| 4 | F3 | Vermelho/preto | +5 V em aberto; comando de limite global confirmado em bancada |
| 8 | TXD | Roxo | Fio roxo reparado no histórico; associado ao painel; protocolo pendente |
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

- White Siberia LKY-MTD12-1.2: F3 = limitação de velocidade por software; LCD separado; L = seleção de partida. ZL, F3, Q, 5V e GND aparecem na mesma ordem relativa. **Outra revisão**, evidência comparativa anterior ao teste funcional da WA18. [Esquema oficial](https://white-siberia.ru/upload/iblock/1e4/zsv8yuib1khrrv260otamj4wwv52x6jx.pdf).
- [Electrotransport, relato #2413](https://electrotransport.ru/index.php?topic=16367.2412): 29/30 inscrições coincidem por bloco (DV/DY diverge); outras fotos do fórum têm arranjo físico diferente. SL/F6 como limite de velocidade e L como limite de potência são conjecturas do autor; F3 também aparece como comunicação de um fio em outra variante.
- [SHB0768F](https://www.monorim.it/en/esc-controllers/1873-brushless-sine-wave-motor-controller-kit-48v-84v-50a-3000w-throttle-display.html): F3 LCD, L freio baixo, K1/K2 marchas, C roda, A3 antifurto, conforme ficha comercial de outra placa.
- Mangosteen M1S-45: dossiê de homologação e9*168/2013*11759*02 e ensaio IDIADA CN21030714 declaram corte a 530 rpm e resultado de 45 km/h; M1S-25, 280 rpm e 25 km/h. Não transferir RPM sem medir circunferência da roda e calibrar.
- [CN200983567Y](https://patents.google.com/patent/CN200983567Y/zh): exemplo analógico por frequência Hall e potenciômetro. [CN102874371A](https://patents.google.com/patent/CN102874371A/zh): configuração serial persistente. Não identificados na WA18.
- Fase audiovisual: [Fanco 37 km/h](https://www.youtube.com/watch?v=GqNc_pe5IlA), [Fanco 45 km/h](https://www.youtube.com/watch?v=Ywxrx5FVAhk), [Rooder](https://www.youtube.com/watch?v=vbg0dIKmBh4), [Citycoco Harley](https://www.youtube.com/watch?v=9-sEkvzkKP8), [Moto Chefe X12](https://www.youtube.com/watch?v=yMSEUiba6Ak), [White Siberia Trike](https://www.youtube.com/watch?v=Y8iCCSg9buU). Descrições/prévias consultadas; quadros reproduzíveis do YouTube indisponíveis. Quadros reais do Rutube e prévia do Bilibili não identificaram a WA18.
- Fabricantes candidatos: [Wuxi Xincheng](https://www.xcmmcu.com/) e [Taizhou Chifeng](https://www.tzchifeng.com/). Nenhum vínculo exato comprovado. XCM-K/SH79F1611U e Renesas 78K0R são hipóteses comparativas incompatíveis; [programador experimental](https://github.com/stancecoke/Parameter-Setting-Tool-for-EBike-Controller) não validado para NR116.

**Estado atualizado:** F3 identificado em ensaio funcional de bancada; L e SL/F6 permanecem indeterminados. OEM, datasheet exato e firmware não identificados. Preservar o limite de circulação, freios e iluminação.

### Medições de 03/12/2026 — placa avariada, desenergizada

Instrumento HT208D; valores ditados pelo operador. “Sinal” representa o terminal indicado no cabeçalho. Leituras em circuito, não de componentes isolados.

#### Resistência

| Ponta preta | Ponta vermelha | F3 | K1 | TXD |
|---|---|---:|---:|---:|
| Sinal | 5V | 3,900 MΩ | 10,00 kΩ | 3,725 MΩ |
| 5V | Sinal | 5,282 MΩ | 10,01 kΩ | 5,193 MΩ |
| Sinal | GND | 3,890 MΩ | 12,30 kΩ | 3,724 MΩ |
| GND | Sinal | 5,284 MΩ | 12,30 kΩ | 5,196 MΩ |

Entre as linhas de alimentação: preta GND / vermelha 5V = 2,300 kΩ; polaridade inversa = 2,296 kΩ.

Entre F3 e TXD: preta F3 / vermelha TXD = 14,85 MΩ; inversa = 14,54 MΩ. Sem interligação direta de baixa resistência observada.

#### Teste de diodo

| Ponta preta | Ponta vermelha | F3 | K1 | TXD |
|---|---|---:|---:|---:|
| Sinal | GND | 1,816 V | 1,735 V | 1,745–1,746 V |
| GND | Sinal | 2,309 V | 2,235 V | 2,308 V |
| 5V | Sinal | 1,811 V | 1,707 V | 1,808 V |
| Sinal | 5V | 2,266 V | 2,123 V | 2,255 V |

Entre F3 e TXD: preta TXD / vermelha F3 = 2,762 V; inversa = 2,766 V.

#### Rastreamento físico

- **F3:** continuidade até a extremidade do resistor próxima ao F4; componente medido em 0,995 kΩ nas duas polaridades. Outra extremidade rastreada visualmente e por continuidade até a primeira perna superior do lado do MCU voltado ao conector de 16 vias. Numeração oficial do pino ainda não determinada. Ponto A = extremidade do resistor ligada ao F3; ponto B = perna do MCU confirmada pelo operador. A orientação é relativa à foto, não à numeração do encapsulamento.
- Extremidade do resistor voltada ao MCU: ponta vermelha nesse ponto, preta no GND = 5,292 MΩ; preta no 5V = 5,280 MΩ.
- **TXD:** resistor próximo ao A3 medido em aproximadamente 1 kΩ, com trilha relatada até a segunda ou terceira perna da borda superior do MCU, pelo lado direito. Pino exato pendente.
- **K1:** 10,00/10,01 kΩ para 5V; 12,30 kΩ para GND nas duas polaridades. A soma aproximada de 10 kΩ + 2,3 kΩ explica a leitura e sustenta a hipótese de pull-up resistivo. Não é esquema OEM.
- F3 e TXD têm assinaturas elétricas semelhantes, mas isso não determina direção, protocolo ou função. O teste funcional posterior identifica o papel de F3 nesta unidade.

Na unidade funcional, F3 mediu −26 mV inicialmente desligada, 5,02 V estáveis ligada e 2,5 mV após desligamento. Resistor externo adquirido: 9,90 kΩ (nominal 10 kΩ).

### Resultado funcional — 03/12/2026

**F3 foi identificado experimentalmente como comando de limitação global de velocidade na MC20 original WA18.** O operador relatou teto indicado de 44 km/h nas três posições do seletor, em ensaio com resistor externo de aproximadamente 10 kΩ. Antes do ensaio, o histórico com roda suspensa indicava aproximadamente 65 km/h na primeira marcha e 80 km/h na terceira.

| Posição | Limite indicado no ensaio |
|---|---:|
| 1ª | 44 km/h |
| 2ª | 44 km/h |
| 3ª | 44 km/h |

Em ensaio posterior no cavalete, a ativação do limitador durante o giro produziu redução suave segundo o operador. A retirada do comando restaurou a resposta do motor rapidamente. Isso não caracteriza a desaceleração sob carga nem autoriza comutação em movimento.

**Limites de evidência:** velocidade indicada pelo painel; não houve aferição GPS ou dinamômetro documentada, validação térmica, teste de frenagem sob carga, confirmação de repetibilidade em outro lote ou homologação. Não foi documentada a segurança de ligação direta sem resistor. A unidade deve permanecer limitada conforme sua classificação e requisitos de circulação. Testes de funcionamento original sem limitação somente em ambiente privado, protegido e supervisionado.

[CSV de 16 vias](../../docs/pinagem-mc20.csv) · [Plano de testes da adaptação](../../docs/plano-de-testes.md)
