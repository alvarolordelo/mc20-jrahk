# KeAiYa-MX-12GC — validação do seletor de 3 marchas (18/12/2026)

## Contexto
Adaptação da controladora KeAiYa-MX-12GC ao chicote original da MC20. Testes relatados pelo operador com multímetro HT208D, controladora energizada para tensão DC e roda motriz suspensa para ensaio funcional. Velocidades são **indicações do painel sem carga**, não velocidades reais aferidas.

## Ligações testadas
- MC20 K1, azul/branco → entrada **cinza** (Low Speed) da KeAiYa.
- MC20 K2, **amarelo/vermelho**, conforme identificação física atual do operador → entrada **rosa** (High Speed) da KeAiYa. **Atenção:** o README histórico registra K2 como amarelo sólido; essa divergência de cor precisa ser reconciliada com o chicote físico antes de alterar mapas antigos.
- Fio preto de GND do seletor na KeAiYa ficou sem emenda dedicada; continuidade ao negativo da bateria foi medida, indicando GND comum pelo chicote existente. Não inferir que se pode ligar outros negativos indiscriminadamente.

## Tensões medidas, referência: ponta preta no GND preto KeAiYa
| Posição | Entrada rosa (High) | Entrada cinza (Low) | Interpretação |
|---|---:|---:|---|
| 1ª | ~4,8 V | ~0 V | baixa ativa, alta aberta |
| 2ª | 4,83 V | ~4,8 V | ambas abertas |
| 3ª | 3,2 mV (0,0032 V) | ~4,8 V | alta ativa, baixa aberta |

Valores aproximados relatados oralmente; na 1ª/3ª, ~4,8 V representa a leitura arredondada. A entrada ativa é aterrada pelo seletor; não aplicar tensão externa. Leituras em circuito energizado confirmam a comutação elétrica dos dois sinais, mas não permitem inferir toda a lógica interna do firmware.

## Teste funcional no cavalete
| Marcha | Velocidade indicada no painel |
|---|---:|
| 1ª | 58 km/h |
| 2ª | 72 km/h |
| 3ª | 90 km/h |

O operador confirmou que as três marchas ficaram distintas e funcionando, assim como o restante das funções da moto, no fim da sessão. Antes houve comportamento intermitente: a 3ª indicava ~72 km/h em vez de ~90 km/h. Após novos testes/reinicialização, a 3ª funcionou. **Causa não determinada**: inicialização, contato intermitente ou condição operacional permanecem hipóteses, não diagnósticos.

## Estado e próximos cuidados
- Seletor de 3 marchas: **validado eletricamente e funcionalmente nesta sessão**.
- Demais funções: operador informou que estão funcionando perfeitamente; sem medições adicionais detalhadas neste registro.
- Antes de fechar carenagem: desligar/desconectar bateria; isolar emendas e terminais, fixar chicote longe de partes móveis, conferir conectores, ventilação e proteção da controladora; testar freios/corte do motor e reinicialização.
- Não repetir ou modificar as emendas do seletor sem nova evidência. Monitorar eventual recorrência da falha.
- Ensaios no cavalete não comprovam velocidade em via pública, segurança sob carga nem homologação.
