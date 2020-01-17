
# Regras da entidade Endereços

***

* ## **EnderecoController.store(req, res)**

**Rota:** /registerEndereco

**Metodo:** POST

**Describe:** Recebe uma requisição do método POST com os dados referente a criação de um endereço de um funcionário já cadastrado previamente. 
 

**REQ:**
Deve ser enviado no corpo da requisição POST os dados de endereço do funcionário:
*	cpf : CPF do funcionário.
*	num: Número da locação do funcionário.
*	rua: Nome da rua.
*	bairro: Nome do bairro.
*	cidade : Nome da cidade.
*	estado: Abreviação do estado.	

**RES:**

**Error:**

Status: 400

Error 01: JSON: {msg: "CPF não encontrado!"})

Error 02: JSON: {msg: "O funcionário já possui um endereço cadastrado!"})

**Sucess:**

Status: 200

JSON: {msg: "Endereço cadastrado com sucesso!", data: <dados do endereço>}


***

* ## **EnderecoController.update(req, res)**

**Rota:** /updateEndereco/<cpf do funcionário>

**Metodo:** PUT

**Describe:** Recebe uma requisição do método PUT com os dados referente a alteração do endereço e o cpf do funcionário da qual será alterado. 
 

**REQ:**

Deve ser enviado, como parâmetro da requisição PUT o CPF do funcionário a qual seja realizar a mudança de endereço:
*	cpf : CPF do funcionário.

Deve ser enviado no corpo da requisição PUT os dados de endereço do funcionário a ser atualizado:
*	num: Número da locação do funcionário.
*	rua: Nome da rua.
*	bairro: Nome do bairro.
*	cidade : Nome da cidade.
*	estado: Abreviação do estado.	

**RES:**

**Error:**

Status: 400

Error 01: JSON: {msg: "Funcionário não encontrado!"})

Error 02: JSON: {msg: "O funcionário '<nome do funcionário>' não possui endereço cadastrado! "})

Error 03: JSON: {msg: "Erro ao atualizar o endereço"})

**Sucess:**

Status: 200

JSON: {msg: "Endereço atualizado com sucesso!"}

