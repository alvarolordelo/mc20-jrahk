# Plano de testes — v1.0

1. Com bateria desconectada e capacitores descarregados, identificar por continuidade o conector intermediário do TXD roxo na MC20 em reparo; comparar com a unidade boa. Recuperar terminal e isolamento apropriados. Não energizar controladora danificada por água.
2. Na unidade boa, identificar a referência de terra e medir o TXD em repouso, nas três marchas e com roda suspensa. Usar instrumentos adequados à tensão do veículo; osciloscópio com medição isolada apropriada. Registrar níveis, forma, temporização e dados. Multímetro sozinho não confirma protocolo.
3. Comparar com a saída One-Line da JRAHK sem interligar as saídas. Confirmar compatibilidade de níveis, referência, direção e protocolo antes de qualquer conexão.
4. Investigar K1/K2 acionando seletor de marcha na unidade boa; F3, C e A3 por rastreamento do chicote e mudanças controladas de funções. Não injetar tensão em pinos desconhecidos.
5. Identificar alimentação e sinal das duas manetes e da luz de freio. Confirmar lógica Low Brake com documentação e medições; nunca aplicar 12 V à entrada de baixo nível. Se necessário, projetar interface isolada apropriada com profissional qualificado.
6. Validar corte de tração por cada manete separadamente, com roda suspensa de forma segura. Confirmar compatibilidade do BMS antes de testar eventual regeneração. Não usar a scooter na rua até concluir os testes de segurança.

## Registro de medições

| Unidade | Pino/fio | Estado | Tensão | Frequência/forma | Resultado |
|---|---|---|---|---|---|
| MC20 boa | TXD roxo | Repouso | — | — | Pendente |
| MC20 boa | TXD roxo | Marchas 1/2/3 | — | — | Pendente |
| MC20 boa | TXD roxo | Roda girando | — | — | Pendente |
| JRAHK | One-Line candidato | Repouso/marchas/rotação | — | — | Pendente |
