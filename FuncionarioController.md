
# Regras da entidade Funcionários

* ## **FuncionarioController.store(req, res)**

**Rota:** /registerNewFunc

**Metodo:** POST

**Describe:** Recebe uma requisição do metodo POST com os dados referente a criação de um novo funcionario no sistema.
 

**REQ:**
Deve ser enviado no corpo da requisição POST os dados do novo funcionario:
*	cpf : CPF do funcionário.
*	name : Nome completo do funcionário. 
*	tel : Telefone completo (com DDD), somente números.
*	ano_nasc : Ano de nascimento no padrao ano-mes-dia (Ex: 1999-01-09).
*	user_name : Nome de usuario do funcionario usado na aplicação mobile.
*	password : Senha do usuario usado na aplicação mobile.
⦁	level : Permissão do usuario do sistema (1: Admin, 2:Funcionario).

**RES:**

**Error:**

Status: 400

JSON: {msg: "Funcionário já cadastrado no sistema"})

**Sucess:**

Status: 200

JSON: {msg: "Funcionário cadastrado no sistema.", data: <dados do funcionario>}


* ## **FuncionarioController.update(req, res)**

**Rota:** /updateFunc

**Metodo:** PUT

**Describe:** Recebe uma requisição do metodo PUT com os dados referente a alteração de um funcionário no sistema. 


**REQ:**
Deve ser enviado no corpo da requisição POST os novos dados do funcionario:
*	cpfSearch: CPF do funcionário a ter os dados alterados 
*	cpf : CPF do funcionário.
*	name : Nome completo do funcionário. 
*	tel : Telefone completo (com DDD), somente números.
*	ano_nasc : Ano de nascimento no padrao ano-mes-dia (Ex: 1999-01-09).
*	user_name : Nome de usuario do funcionario usado na aplicação mobile.
*	password : Senha do usuario usado na aplicação mobile.
*	level : Permissão do usuario do sistema (1: Admin, 2:Funcionario).

**RES:**

**Error:** 

Status: 400

JSON: {msg: "Não foi possível realizar a alteração!"})

**Sucess:**

Status: 200

JSON: {msg: "Funcionário atualizado com sucessoQ", data: <dados do funcionario atualizados>}



* ##	**FuncionarioController.search(req, res)**

**Rota:** /searchFunc

**Metodo**: GET

**Describe:** Recebe uma requisição do metodo GET com um número de CPF e retorna os dados do funcionário, se existente no banco de dados. 


**REQ:**

Deve ser enviado no corpo da requisição GET o CPF do funcionário a ser buscado:
*	cpf : CPF do funcionário.

**RES:**

**Error:**

Status: 400

JSON: {msg: "Funcionário não encontrado!"})

**Sucess:**

Status: 200

JSON: {data: <dados do funcionario>}



* ##	**FuncionarioController.delete(req, res)**

**Rota:** /searchFunc

**Metodo:** DELETE

**Describe:** Recebe uma requisição do metodo DELETE com o CPF do funcionário a ser deletado do sistema.


**REQ:**

Deve ser enviado no corpo da requisição DELETE o CPF do funcionário a ser buscado:
*	cpf : CPF do funcionário.

**RES:**

**Error:**

Status: 400

JSON: {msg: "Funcionário não encontrado!"})

**Sucess:** 

Status: 200

JSON: {msg:"Funcionário removido!", data: <dados do funcionario>}
