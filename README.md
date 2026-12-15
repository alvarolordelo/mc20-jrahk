<p align="center"><strong>Português (Brasil)</strong> &nbsp; | &nbsp; <a href="README.en.md">English</a></p>

<p align="center"><img src="assets/banner.svg" alt="MC20 — engenharia reversa" width="100%"></p>

<p align="center"><strong><a href="#mc20-original">MC20 ORIGINAL</a> &nbsp; / &nbsp; <a href="#engenharia-reversa">ENGENHARIA REVERSA</a> &nbsp; / &nbsp; <a href="#limitacao-de-velocidade">LIMITAÇÃO</a> &nbsp; / &nbsp; <a href="#jrahk">JRAHK</a> &nbsp; / &nbsp; <a href="#keaiya-mx-12gc">KEAIYA NOVA</a> &nbsp; / &nbsp; <a href="#modulo-rf">MÓDULO RF</a> &nbsp; / &nbsp; <a href="#pesquisa">PESQUISA</a> &nbsp; / &nbsp; <a href="#roadmap">ROADMAP</a></strong></p>

<img src="assets/metas.svg" alt="3.000 W, 60 V, 44 km/h indicados e resistor interno de 1 kΩ" width="100%">

*Revisão 2.2 · 13/12/2026. Resultado de 44 km/h relatado em bancada, não homologação.*

> [!IMPORTANT]
> Projeto de diagnóstico e documentação. As medições correspondem às unidades examinadas. Preservar sistemas de segurança e manter a velocidade conforme a classificação legal do veículo. Não confundir velocidade indicada no cavalete com velocidade real sob carga. Não energizar placas avariadas.

---

<a id="mc20-original"></a>

## MC20 original

<img src="assets/etapas/01.svg" alt="Etapa 01" width="100%">

Moto Chefe Citycoco MC20, 3.000 W, 60 V nominais; placa **SV-YH1.2-Mcu**, código **815628**, revisão **WA18**, microcontrolador com marcação **XCM-V NR116 2134-E**. Duas unidades: uma funcional e uma avariada usada para rastreamento desenergizado.

### 16 vias — vista frontal, trava para cima

![Mapa de 16 vias](controladoras/mc20-original/conector-16-vias.svg)

| 1 F5 | 2 A4 | 3 ZL | 4 F3 | 5 Q | 6 5V | 7 GND | 8 TXD |
|---|---|---|---|---|---|---|---|
| 9 F2 | 10 DV | 11 K1 | 12 K2 | 13 F4 | 14 RXD | 15 C | 16 A3 |

| Pino | Inscrição | Fio | Estado |
|---|---|---|---|
| 4 | F3 | Vermelho/preto | +5 V em aberto; comando de limite global confirmado em bancada |
| 8 | TXD | Roxo | Fio associado ao painel, com reparo relatado. A exibição de velocidade e marcha após o reparo ainda precisa ser confirmada. Protocolo pendente. |
| 11 | K1 | Azul/branco | Seleção da primeira marcha medida |
| 12 | K2 | Amarelo sólido | Seleção da terceira marcha medida; correção da v1.0 |
| 15 | C | Cinza | Rastreado até fio roxo do alarme |
| 16 | A3 | Verde-claro | Rastreado até fio azul do alarme |

Outras dez vias vazias. Numeração de trabalho; vista traseira espelhada.

### 8 vias — mapa de trabalho da serigrafia

![Mapa de 8 vias](controladoras/mc20-original/conector-8-vias.svg)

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


#### Marchas e medições anteriores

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


---

<a id="engenharia-reversa"></a>

## Engenharia reversa

<img src="assets/etapas/02.svg" alt="Etapa 02" width="100%">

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

<img src="controladoras/mc20-original/rastreio-f3.svg" alt="Circuito parcial F3 e resistor em série" width="100%">

---

<a id="limitacao-de-velocidade"></a>

## Limitação de velocidade

<img src="assets/etapas/03.svg" alt="Etapa 03" width="100%">

### Resultado funcional — 03/12/2026

**F3 foi identificado experimentalmente como comando de limitação global de velocidade na MC20 original WA18.** O operador relatou teto indicado de 44 km/h nas três posições do seletor, em ensaio com resistor externo de aproximadamente 10 kΩ. Antes do ensaio, o histórico com roda suspensa indicava aproximadamente 65 km/h na primeira marcha e 80 km/h na terceira.

| Posição | Limite indicado no ensaio |
|---|---:|
| 1ª | 44 km/h |
| 2ª | 44 km/h |
| 3ª | 44 km/h |

Em ensaio posterior no cavalete, a ativação do limitador durante o giro produziu redução suave segundo o operador. A retirada do comando restaurou a resposta do motor rapidamente. Isso não caracteriza a desaceleração sob carga nem autoriza comutação em movimento.

**Limites de evidência:** velocidade indicada pelo painel; não houve aferição GPS ou dinamômetro documentada, validação térmica, teste de frenagem sob carga, confirmação de repetibilidade em outro lote ou homologação. Não foi documentada a segurança de ligação direta sem resistor. A unidade deve permanecer limitada conforme sua classificação e requisitos de circulação. Testes de funcionamento original sem limitação somente em ambiente privado, protegido e supervisionado.

---

<a id="jrahk"></a>

## JRAHK

<img src="assets/etapas/04.svg" alt="Etapa 04" width="100%">

Revisão documental 1.2 — 01/12/2026. Etiqueta relatada: 36/48/60/72/84 V, 45 A, High/Low Electrical Level. [Referência do fabricante](https://jrahk.com/jr-con-sn12g-or-2500/).

#### Mapas próprios da JRAHK

##### Conector de 8 vias — numeração de trabalho ditada em 27/11

<img src="controladoras/jrahk/conector-8-vias.svg" alt="Mapa de cores JRAHK" width="100%">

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

##### Conectores/ramais identificados no histórico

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

#### Pendências

Confirmar fisicamente vista frontal/traseira, ocupação, cores e continuidade do conector de 8 vias; confrontar o diagrama do fabricante com a unidade. Não atribuir funções aos oito números com base apenas nas cores. Mapa antigo de equivalências MC20/JRAHK não constitui ligação autorizada.


**Histórico adicional:** houve curto no ramal de alarme em 29/11; a integridade da JRAHK permanece pendente. A adaptação foi interrompida após o incidente. Não presumir que o motor funcional no primeiro teste comprova a integridade atual. Painel original de 12 V relatado; protocolo e alimentação devem ser validados separadamente.

<a id="keaiya-mx-12gc"></a>

### Nova controladora — KeAiYa-MX-12GC (13/12/2026)

Unidade nova, distinta da JR-CON-SN12G-OR-2500 anterior. Objetivo: reaproveitar o chicote original da MC20 e reposicionar os terminais somente após validação da pinagem, sem cortar fios.

#### Identificação da unidade — etiqueta original

<img src="controladoras/keaiya-mx-12gc/foto-controladora.jpg" alt="Fotografia da controladora KeAiYa-MX-12GC do operador, com os conectores de 8, 16 e 6 vias" width="360">

*Foto real da unidade, em prévia reduzida; dados da etiqueta original transcritos abaixo.*

| Especificação / English | Etiqueta |
|---|---|
| Modelo / Model | KeAiYa-MX-12GC |
| Tecnologia | BLDC, FOC, onda senoidal multimodo |
| Tensão nominal / Nominal Voltage | 36 / 48 / 60 / 72 / 84 V |
| Tensão de entrada / Input Voltage | 31–95 V |
| Corrente máxima do barramento / Max Bus Current | 40–50 A |
| Corrente máxima de fase / Max Phase Current | 90–140 A |
| Ângulo de fase / Motor Phase Angle | 120° / 60° |
| Freio / Brake | Low / High Level |

Valores de etiqueta, não medições nem confirmação da parametrização específica da unidade.

#### Conector A — 8 vias

<img src="controladoras/keaiya-mx-12gc/conector-8-vias.svg" alt="Mapa de trabalho de 8 vias da nova KeAiYa-MX-12GC" width="100%">

| Pino | Cor observada / manual | Função identificada no chicote e manual |
|---|---|---|
| 1 | Amarelo/preto | **Freio de nível baixo**<br>Low-level Brake Signal |
| 2 | Laranja | **Ignição; ramal do alarme**<br>Electric Door Lock |
| 3 | Vermelho | **Positivo da alimentação do alarme**<br>Power+ (Anti-theft Alarm Power) |
| 4 | Marrom/branco (pareceu roxo/branco) | **Provável sinal de fase do motor para o alarme**<br>Phase Signal |
| 5 | Verde/preto | **Seleção sequencial de marchas**<br>Variable-speed Gear (Jog Three-speed Gear) |
| 6 | Azul/vermelho | **Comando antifurto**<br>Anti-theft Alarm Signal |
| 7 | Verde/vermelho | **Função de motor diferencial**<br>Special For Differential Motor |
| 8 | Preto | **Negativo comum, com ramificações observadas no chicote**<br>GND / Power− |

**Estado:** 8/8 cores registradas pelo operador. Funções atribuídas documentalmente, ainda sem validação elétrica nesta unidade. A numeração segue a grade de trabalho com trava para cima e terminais voltados ao observador; confirmar orientação e continuidade antes de repinar. A vista do lado dos fios é espelhada. O pino 4 foi padronizado pela nomenclatura Brown/White do manual; a continuidade até o ramal correspondente permanece pendente.

**Segurança:** manter alarme e função diferencial desconectados nos testes iniciais. Não presumir que a função diferencial é acionada pelo GND. Confirmar tensões, polaridade, continuidade e compatibilidade dos freios e da ignição antes de conectar à bateria; não usar este mapa como autorização de ligação direta.

**Padrão de documentação:** descrição em português na primeira linha e nomenclatura original em inglês do manual na segunda, também para os próximos conectores. Confirmar as etiquetas físicas quando houver divergência.

<a id="manual-keaiya-mx-12gc"></a>

#### Manual fornecido com a KeAiYa-MX-12GC

A unidade KeAiYa-MX-12GC usada neste projeto veio acompanhada do manual Jiangsu Wuxi Bull Technology, conforme confirmado pelo proprietário em 15/12/2026. O proprietário digitalizou o exemplar e compartilhou as quatro imagens em 13/12/2026. O manual descreve várias famílias de controladoras e alerta para diferenças entre lotes. A tabela abaixo resume as funções descritas no manual. As correspondências por cor ainda precisam de validação elétrica na unidade do projeto.

| Circuito / English | Cores de referência do manual | Observação técnica |
|---|---|---|
| Sensores Hall / Hall Sensor | Vermelho/preto; amarelo, verde, azul; preto | Alimentação de 5 V, três sinais Hall e GND, respectivamente. |
| Ignição / Electric Door Lock | Vermelho; laranja | Vermelho na tensão da bateria; laranja é a entrada de habilitação da controladora. |
| Autoaprendizado / Intelligent Recognition | Dois brancos | Identificação de fases e tensão; alguns modelos limitam a janela de reconhecimento a 120 s. |
| Acelerador / Accelerator Handle | Vermelho/branco; verde/branco; preto | Alimentação nominal 4,3 V (variantes 4,2 ou 5 V), sinal e GND. |
| Freio baixo / Low-level Brake | Amarelo/preto; preto | Corte de tração por sinal baixo; exemplos de acionamento por GND. |
| Freio alto / High-level Brake | Roxo | Corte de tração por nível alto; exemplo de sinal de 12 V. Não equivale à entrada de freio baixo. |
| Ré / Reverse Gear | Azul/preto; preto | Sinal de ré e GND. |
| Três marchas por seletor / Shift Three-speed Gear | Rosa; preto; cinza | Marcha alta, GND e marcha baixa. |
| Três marchas sequenciais / Jog Three-speed Gear | Verde/preto; preto | Comando de mudança de marcha e GND. |
| Piloto automático / Constant Speed Cruise Control | Azul/branco; preto | Comando de cruzeiro e GND. |
| Painel de dados / Multiple Data Meter | Amarelo/verde | Saída de dados; protocolo não especificado. |
| Velocímetro Hall / Hall Meter | Azul/verde | Saída de velocidade baseada em Hall; formato elétrico não especificado. |
| Velocímetro de fase / Phase Meter | Marrom | Saída associada à fase; não presumir nível lógico seguro para o painel. |
| Alimentação do alarme / Anti-theft Alarm Power | Vermelho; preto | Positivo e negativo. Confirmar tensão admissível do alarme da MC20. |
| Sinais do alarme / Anti-theft Alarm Signal | Laranja; azul/vermelho; marrom/branco | Ignição, comando antifurto e sinal de fase. |
| Motor diferencial / Special For Differential Motor | Dois verde/vermelho | Função específica; manter isolada na MC20 até identificação. |

**Implicações para a adaptação:** o operador relatou que o vermelho grosso do pino 3 do conector A (8 vias) também segue para o ramal de ignição. Isso é coerente com o manual genérico, que distingue o positivo de alimentação da entrada laranja comutada pela chave. A continuidade de cada ramal e a tensão na unidade real ainda precisam ser medidas. A MC20 usa acessórios de 12 V conforme levantamento anterior: não alimentar diretamente com a tensão da bateria sem confirmar o conversor DC-DC e o circuito original. A saída amarela/verde de dados é candidata a investigação em relação ao TXD roxo do painel original, mas a compatibilidade de protocolo e tensão permanece desconhecida.

**Sequência de validação:** com bateria isolada e energia residual descarregada, conferir continuidade, polaridade e pinagem; confirmar adequação da alimentação e da ignição; testar o motor com a roda suspensa e a scooter estabilizada, mantendo alarme e opcionais isolados; validar acelerador e corte de tração pelos freios antes de qualquer circulação. O fabricante adverte que a inversão de polaridade ou o contato de alimentação com fios de sinal pode destruir a controladora. A documentação genérica não substitui as medições no chicote.

**Digitalizações enviadas pelo proprietário**

1. [Fabricante e instalação](controladoras/keaiya-mx-12gc/manual/01-fabricante-e-instalacao.webp)
2. [Instalação e identificação dos fios](controladoras/keaiya-mx-12gc/manual/02-instalacao-e-identificacao-dos-fios.webp)
3. [Diagrama geral e ignição](controladoras/keaiya-mx-12gc/manual/03-diagrama-geral-e-ignicao.webp)
4. [Diagnóstico, freios e iluminação](controladoras/keaiya-mx-12gc/manual/04-diagnostico-freios-e-iluminacao.webp)

#### Conector B — 16 vias

**Vista frontal dos terminais, trava para cima.** Numeração de trabalho (vista do lado dos fios espelhada). Pinos 1–8 recuperados da captura anterior; pinos 9–16 da sequência corrigida pelo operador.

<img src="controladoras/keaiya-mx-12gc/conector-16-vias.svg" alt="Mapa de cores e funções documentais de 16 vias KeAiYa-MX-12GC" width="100%">

| 1 Marrom | 2 Preto | 3 Azul/branco | 4 Rosa | 5 Cinza | 6 Vazio | 7 Preto | 8 Vermelho/branco |
|---|---|---|---|---|---|---|---|
| 9 Laranja | 10 Amarelo/verde | 11 Azul/cinza | **12 Roxo** | 13 Azul/preto | 14 Branco | 15 Branco/verde | 16 Vazio |

| Pino | Cor observada | Função / English | Evidência |
|---|---|---|---|
| 1 | Marrom | Velocímetro de fase<br>Phase Meter | Manual — cor coincidente; não validado |
| 2 | Preto | Possível GND; ramal a identificar<br>Possible GND; branch unknown | Hipótese — não validada |
| 3 | Azul/branco | Piloto automático<br>Constant Speed Cruise Control | Manual — cor coincidente; não validado |
| 4 | Rosa | Marcha alta<br>Shift Three-speed Gear — High | Manual — cor coincidente; não validado |
| 5 | Cinza | Marcha baixa<br>Shift Three-speed Gear — Low | Manual — cor coincidente; não validado |
| 6 | Vazio | Sem fio<br>Unoccupied | Vazio — observado |
| 7 | Preto | Possível GND; ramal a identificar<br>Possible GND; branch unknown | Hipótese — não validada |
| 8 | Vermelho/branco | Alimentação do acelerador<br>Accelerator Handle — Supply | Manual — cor coincidente; não validado |
| 9 | Laranja | Possível ignição; destino a confirmar<br>Possible Electric Door Lock | Hipótese — não validada |
| 10 | Amarelo/verde | Saída de dados para o painel<br>Multiple Data Meter | Manual — cor coincidente; não validado |
| 11 | Azul/cinza | Não identificada; não equivale a azul/verde<br>Unidentified; not Blue/Green | Pendente — sem correspondência exata |
| 12 | Roxo | Freio de nível alto<br>High-level Brake | Manual — cor coincidente; não validado |
| 13 | Azul/preto | Comando de ré<br>Reverse Gear | Manual — cor coincidente; não validado |
| 14 | Branco | Possível autoaprendizado; par não comprovado<br>Possible Intelligent Recognition; pair unverified | Hipótese — não validada |
| 15 | Branco/verde | Não identificada; não equivale a verde/branco<br>Unidentified; not Green/White | Pendente — sem correspondência exata |
| 16 | Vazio | Sem fio<br>Unoccupied | Vazio — observado |

**Estado (13/12/2026):** 16/16 posições físicas registradas (14 ocupadas, 2 vazias); 8/14 fios com correspondência funcional de cor no manual genérico (M), 4/14 hipóteses (H), 2/14 sem identificação (P), 0/14 funções validadas eletricamente nesta unidade. As correspondências por cor do manual que acompanha a unidade ainda precisam de validação elétrica.

- Pinos 1, 3, 4, 5, 8, 10, 12 e 13: funções documentais por coincidência de cor, não resultado de teste elétrico. Pino 10 recuperado do levantamento anterior: Multiple Data Meter (saída, protocolo e amplitude desconhecidos). Pino 12: High-level Brake; 12 V é exemplo do manual, não tensão autorizada nesta unidade.
- Pinos 2 e 7: preto é referência GND em vários circuitos do manual, mas os destinos e a continuidade entre eles e A8 não estão demonstrados. Pino 9: laranja coincide com Electric Door Lock, porém A2 já tem essa atribuição; ramificação e função B9 ainda não comprovadas.
- Pino 11: manter azul/cinza observado, sem corrigir para azul/verde (Hall Meter). Pino 15: manter branco/verde, sem inverter para verde/branco (sinal de acelerador). Pino 14: o manual cita dois brancos para autoaprendizado; um branco isolado não comprova a função nem identifica seu par.
- Pino 8: 4,3 V nominal e variantes 4,2/5 V no manual; tensão e polaridade reais não medidas. Pino 1: saída associada à fase, nível elétrico desconhecido.
- Não repinar, interligar saídas, aplicar 12 V ou tensão de bateria, acionar ré, cruzeiro ou autoaprendizado por este mapa. Priorizar recuperar as quatro digitalizações e os registros anteriores; quando necessário, rastrear ramais com bateria isolada e energia residual descarregada, sem repetir medições existentes.

Fonte: [manual fornecido com a KeAiYa-MX-12GC](#manual-keaiya-mx-12gc) e cores observadas pelo operador em 13/12/2026.

[CSV específico do conector B](controladoras/keaiya-mx-12gc/pinagem-16-vias.csv)

#### Progresso dos conectores

| Conector | Progresso do levantamento físico |
|---|---|
| A — 8 vias | 8/8 cores; validação elétrica pendente |
| B — 16 vias | 16/16 posições; 8 referências de manual, 4 hipóteses, 2 funções pendentes, 2 vazias; 0/14 validadas eletricamente |
| C — 6 vias | 0/6; mapeamento pendente |

Painel original: comparar tensão e protocolo TXD com as saídas de velocímetro da nova unidade antes de conectar. Se incompatível, avaliar painel comercial compatível antes de desenvolver uma interface adicional.

---

<a id="modulo-rf"></a>

## Módulo RF

<img src="assets/etapas/05.svg" alt="Etapa 05" width="100%">

<img src="modulos/lyx-kz011a/conector-5-vias.svg" alt="Mapa de cinco bornes do módulo RF" width="100%">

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

---

## Pesquisa

<img src="assets/etapas/06.svg" alt="Etapa 06" width="100%">

Três fases de investigação documental e audiovisual precederam o teste físico de 03/12. A evidência russa direcionou a investigação do F3; o resultado na unidade examinada veio do ensaio do operador, não de equivalência presumida entre placas.

- White Siberia LKY-MTD12-1.2: F3 = limitação de velocidade por software; LCD separado; L = seleção de partida. ZL, F3, Q, 5V e GND aparecem na mesma ordem relativa. **Outra revisão**, evidência comparativa anterior ao teste funcional da WA18. [Esquema oficial](https://white-siberia.ru/upload/iblock/1e4/zsv8yuib1khrrv260otamj4wwv52x6jx.pdf).
- [Electrotransport, relato #2413](https://electrotransport.ru/index.php?topic=16367.2412): 29/30 inscrições coincidem por bloco (DV/DY diverge); outras fotos do fórum têm arranjo físico diferente. SL/F6 como limite de velocidade e L como limite de potência são conjecturas do autor; F3 também aparece como comunicação de um fio em outra variante.
- [SHB0768F](https://www.monorim.it/en/esc-controllers/1873-brushless-sine-wave-motor-controller-kit-48v-84v-50a-3000w-throttle-display.html): F3 LCD, L freio baixo, K1/K2 marchas, C roda, A3 antifurto, conforme ficha comercial de outra placa.
- Mangosteen M1S-45: dossiê de homologação e9*168/2013*11759*02 e ensaio IDIADA CN21030714 declaram corte a 530 rpm e resultado de 45 km/h; M1S-25, 280 rpm e 25 km/h. Não transferir RPM sem medir circunferência da roda e calibrar.
- [CN200983567Y](https://patents.google.com/patent/CN200983567Y/zh): exemplo analógico por frequência Hall e potenciômetro. [CN102874371A](https://patents.google.com/patent/CN102874371A/zh): configuração serial persistente. Não identificados na WA18.
- Fase audiovisual: [Fanco 37 km/h](https://www.youtube.com/watch?v=GqNc_pe5IlA), [Fanco 45 km/h](https://www.youtube.com/watch?v=Ywxrx5FVAhk), [Rooder](https://www.youtube.com/watch?v=vbg0dIKmBh4), [Citycoco Harley](https://www.youtube.com/watch?v=9-sEkvzkKP8), [Moto Chefe X12](https://www.youtube.com/watch?v=yMSEUiba6Ak), [White Siberia Trike](https://www.youtube.com/watch?v=Y8iCCSg9buU). Descrições/prévias consultadas; quadros reproduzíveis do YouTube indisponíveis. Quadros reais do Rutube e prévia do Bilibili não identificaram a WA18.
- Fabricantes candidatos: [Wuxi Xincheng](https://www.xcmmcu.com/) e [Taizhou Chifeng](https://www.tzchifeng.com/). Nenhum vínculo exato comprovado. XCM-K/SH79F1611U e Renesas 78K0R são hipóteses comparativas incompatíveis; [programador experimental](https://github.com/stancecoke/Parameter-Setting-Tool-for-EBike-Controller) não validado para NR116.


---

## Roadmap

<img src="assets/etapas/07.svg" alt="Etapa 07" width="100%">

| Etapa | Estado |
|---|---|
| Mapas MC20 de 16, 8 e 6 vias | Registrados; funções pendentes identificadas |
| K1/K2 | Seleção de marchas confirmada |
| F3 | Limite indicado de 44 km/h observado em bancada |
| Rastreamento F3 | Resistor 995 Ω e perna física do MCU confirmados pelo operador |
| Rastreamento TXD | Resistor ~1 kΩ; pino exato e protocolo pendentes |
| JRAHK | Primeiro teste do motor concluído; integridade após curto pendente |
| Módulo RF | Identificado; ensaios independentes e validação de segurança pendentes |
| Validação do limite | Repetibilidade, velocidade real e comportamento sob carga pendentes |
| OEM e MCU | Datasheet e esquema originais ainda não encontrados |

- [x] Consolidar medições, mapas e pesquisa comparativa.
- [x] Registrar a descoberta funcional de F3 e o rastreamento físico.
- [ ] Confirmar velocidade real, repetibilidade, frenagem e comportamento sob carga em ambiente apropriado.
- [ ] Confirmar função de L, SL/F6, SH/SL e tensão/capacidade de VCC.
- [ ] Validar integridade da JRAHK e comunicação do painel.
- [ ] Avaliar o módulo RF exclusivamente em bancada independente.

**Arquivos complementares:** [CSV da pinagem](docs/pinagem-mc20.csv) · [CSV das medições](docs/medicoes-2026-12-03.csv) · [Plano de testes](docs/plano-de-testes.md) · [Histórico](CHANGELOG.md). O conteúdo principal e os mapas estão nesta página; os arquivos separados preservam a organização por controladora.

---

<p align="center"><strong>MC20 · ENGENHARIA REVERSA</strong><br>Documentação de bancada · Goiânia, Brasil</p>
