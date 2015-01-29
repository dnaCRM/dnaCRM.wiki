# Recursos a serem desenvolvidos 14/JAN/2015
----------

## Notas:
> * Os cadastros complementares serão acessíveis somente por usuários de nível **administrador** e **devem ser implementados com Ajax**. 
> * Usar os formulários de cadastro de Telefone, Endereço e Endereço de Morador como referência.

## Cadastros complementares
* Categorias
* Categorias-valores
* Profissões
* Instituições de Ensino
* Cursos
* Relacionamentos entre pessoas

### Categorias
* Deve ser cadastrado o nome da categoria.

### Categoria-valor
* Deve ser possível cadastrar a Categoria-valor e a qual categoria ela pertence.

### Profissões
* Deve ser cadastrado o nome da profissão.

### Instituições de Ensino
* Deve ser possível cadastrar a Instituição bem como o seu tipo.
* O tipo virá da tabela de categoria-valor.

### Cursos
* Fica no mesmo cadastro de categoria-valor.

### Relacionamentos entre pessoas
* Este é um caso à parte e deverá ser cadastrado o nome do relacionamento, o gênero (M ou F).
* Após o cadastro do nome do relacionamento deverá ser possível definir o seu relacionamento par (exemplo: Quando alguém é cadastrado como **pai** em um perfil, esse perfil se torna **filho** desse alguém.


----------
20/01/2015

Todos os recursos foram implementados e as tabelas Instituição de Ensino e Condomínio foram removidas.
Agora Condomínio e Instituição de Ensino são cadastradas como Pessoa Jurídica e devem ser categorizadas de acordo com o tipo de empresa e ramo de atividade.