
# Regras da entidade Funcionários

* ## **FuncionarioController.store(req, res)**

**Rota:** /registerNewFunc

**Metodo:** POST

**Describe:** Recebe uma requisição do método POST com os dados referente a criação de um novo funcionário no sistema.
 

**REQ:**
Deve ser enviado no corpo da requisição POST os dados do novo funcionário:
*	cpf : CPF do funcionário.
*	name : Nome completo do funcionário. 
*	tel : Telefone completo (com DDD), somente números.
*	ano_nasc : Ano de nascimento no padrão ano-mes-dia (Ex: 1999-01-09).
*	user_name : Nome de usuário do funcionário usado na aplicação mobile.
*	password : Senha do usuário usado na aplicação mobile.
⦁	level : Permissão do usuário do sistema (1: Admin, funcionário).

**RES:**

**Error:**

Status: 400

JSON: {msg: "Funcionário já cadastrado no sistema"})

**Sucess:**

Status: 200

JSON: {msg: "Funcionário cadastrado no sistema.", data: <dados do funcionário>}


* ## **FuncionarioController.update(req, res)**

**Rota:** /updateFunc

**Metodo:** PUT

**Describe:** Recebe uma requisição do método PUT com os dados referente a alteração de um funcionário no sistema. 


**REQ:**
Deve ser enviado no corpo da requisição POST os novos dados do funcionário:
*	cpfSearch: CPF do funcionário a ter os dados alterados 
*	cpf : CPF do funcionário.
*	name : Nome completo do funcionário. 
*	tel : Telefone completo (com DDD), somente números.
*	ano_nasc : Ano de nascimento no padrão ano-mes-dia (Ex: 1999-01-09).
*	user_name : Nome de usuário do funcionário usado na aplicação mobile.
*	password : Senha do usuário usado na aplicação mobile.
*	level : Permissão do usuário do sistema (1: Admin, funcionário).

**RES:**

**Error:** 

Status: 400

JSON: {msg: "Não foi possível realizar a alteração!"})

**Sucess:**

Status: 200

JSON: {msg: "Funcionário atualizado com sucesso", data: <dados do funcionário atualizados>}



* ##	**FuncionarioController.search(req, res)**

**Rota:** /searchFunc

**Metodo**: GET

**Describe:** Recebe uma requisição do método GET com um número de CPF e retorna os dados do funcionário, se existente no banco de dados. 


**REQ:**

Deve ser enviado no corpo da requisição GET o CPF do funcionário a ser buscado:
*	cpf : CPF do funcionário.

**RES:**

**Error:**

Status: 400

JSON: {msg: "Funcionário não encontrado!"})

**Sucess:**

Status: 200

JSON: {data: <dados do funcionário>}



* ##	**FuncionarioController.delete(req, res)**

**Rota:** /searchFunc

**Metodo:** DELETE

**Describe:** Recebe uma requisição do método DELETE com o CPF do funcionário a ser deletado do sistema, o endereço é removido juntamente com o funcionário.


**REQ:**

Deve ser enviado no corpo da requisição DELETE o CPF do funcionário a ser buscado:
*	cpf : CPF do funcionário.

**RES:**

**Error:**

Status: 400

JSON: {msg: "Funcionário não encontrado!"})

**Error 02:**

Status: 400

JSON: {msg: "Não foi possível realizar a operação!"})

**Sucess:** 

Status: 200

JSON: {msg:"Funcionário removido!", data: <dados do funcionário>}
