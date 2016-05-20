sequencia de testes:

teste 1 ( procedimento correto)

digitar numero de código do paciente (numeros)
digitar medicamento necessário para cliente
digitar quantidade necessária para cliente 
digitar prazo de validade do medicamento
Salvar e verificar mensagem de aceitação

teste 2 ( erro de código de paciente)

digitar numero de código do paciente (letras e números)
digitar medicamento necessário para cliente
digitar quantidade necessária para cliente 
digitar prazo de validade do medicamento
Salvar e verificar mensagem de erro de código invalido

teste 3 ( erro de medicamento )

digitar numero de código do paciente ( números)
digitar medicamento não cadastrado
digitar quantidade necessária para cliente 
digitar prazo de validade do medicamento
Salvar e verificar mensagem de erro de medicamento não castrado

teste 4 ( erro de quantidade )

digitar numero de código do paciente ( números)
digitar medicamento necessário para cliente
não digitar a quantidade necessária para cliente 
digitar prazo de validade do medicamento
Salvar e verificar mensagem de erro de necessidade de quantidade

teste 5 ( erro de prazo de validade vencido )

digitar numero de código do paciente ( números)
digitar medicamento necessário para cliente
digitar a quantidade necessária para cliente 
digitar prazo de validade do medicamento com data anterior ao de retirada
Salvar e verificar mensagem de erro de medicamento vencido

teste 6 ( erro de data de validade)

digitar numero de código do paciente ( números)
digitar medicamento necessário para cliente
não digitar a quantidade necessária para cliente 
não digitar prazo de validade do medicamento
Salvar e verificar mensagem de erro de falta da data de vencimento. 