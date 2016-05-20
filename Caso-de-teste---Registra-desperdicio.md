Caso de teste - Registrar desperdício

Teste 1 - Procedimento correto

Digitar código do cliente ( numérico)
digitar o nome do medicamento 
digitar a quantidade desperdiçada 
selecionar o status (motivo) do desperdício
digitar a data de validade do medicamento
salvar e verificar mensagem de desperdício cadastrado

Teste 2 - erro de paciente não encontrado

Digitar código do cliente ( letras e números)
digitar o nome do medicamento 
digitar a quantidade desperdiçada 
selecionar o status (motivo) do desperdício
digitar a data de validade do medicamento
salvar e verificar mensagem de erro de código de paciente invalido

Teste 3 - erro de paciente não encontrado

Digitar código do cliente ( números) inexistente
digitar o nome do medicamento 
digitar a quantidade desperdiçada 
selecionar o status (motivo) do desperdício
digitar a data de validade do medicamento
salvar e verificar mensagem de erro de código de paciente não encontrado

Teste 4 - erro de medicamento não identificado

Digitar código do cliente ( números) 
digitar o nome do medicamento não cadastrado
digitar a quantidade desperdiçada 
selecionar o status (motivo) do desperdício
digitar a data de validade do medicamento
salvar e verificar mensagem de erro de medicamento não cadastrado

Teste 5 - erro de medicamento não informado

Digitar código do cliente ( números) 
não digitar o nome do medicamento 
digitar a quantidade desperdiçada 
selecionar o status (motivo) do desperdício
digitar a data de validade do medicamento
salvar e verificar mensagem de erro de necessidade de informar o medicamento

Teste 6 - erro de falta de quantidade desperdiçada

Digitar código do cliente ( números) 
digitar o nome do medicamento 
não digitar a quantidade desperdiçada 
selecionar o status (motivo) do desperdício
digitar a data de validade do medicamento
salvar e verificar mensagem de erro de necessidade de informar a quantidade desperdiçada

Teste 7 - erro de falta de quantidade desperdiçada elevada

Digitar código do cliente ( números) 
digitar o nome do medicamento 
digitar a quantidade desperdiçada maior que a quantidade vinculada a cliente
selecionar o status (motivo) do desperdício
digitar a data de validade do medicamento
salvar e verificar mensagem de erro de desperdício superior ao retirado

Teste 8 - erro de falta de selecionar o status do desperdício

Digitar código do cliente ( números) 
digitar o nome do medicamento 
digitar a quantidade desperdiçada 
não selecionar o status (motivo) do desperdício
digitar a data de validade do medicamento
salvar e verificar mensagem de erro por falta do status do desperdício

Teste 9 - erro de falta de data de validade

Digitar código do cliente ( números) 
digitar o nome do medicamento 
digitar a quantidade desperdiçada 
selecionar o status (motivo) do desperdício
não digitar a data de validade do medicamento
salvar e verificar mensagem de erro por falta de data de vencimento