# Sprint - 1
*Especificação dos cenários BDD das histórias de usuário usando o
Cucumber.
Pull Request com as especicações dos testes de aceitação
(BDD) no repositório principal.
Arquivo .txt contendo um link para o repositório.*

---

## Integrantes do Grupo
| Nome                     | Matrícula      | Papel                      |
|--------------------------|----------------|----------------------------|
| Erik Marques             | 231021333      | Scrum Master               |
| Luiz Felipe Cruz         | 231006257      | Product Owner              |
| João Victor de Morais    | 231006130      | Desenvolvedor(a)           |
| Luana Pinho Torres       | 222011623      | Desenvolvedor(a)           |
| Giulia Moura             | 200018795      | Desenvolvedor(a)           |

---

## Funcionalidades Desenvolvidas

| Funcionalidade                 | Regra de Negócio                              Responsável     |                         Pontuação |   
|--------------------------------|---------------------------|-----------------------------------|-----------------------------------|

| Especificar os cenários BDD das histórias de usuário usando o Cucumber | Cada cenário deve ser definido seguindo o formato "Given-When-Then" e deve ser claro e funcional. | João Victor e Erik | 5         |

| Abrir uma Pull Request com as especificações dos testes de aceitação (BDD) no repositório principal | As alterações devem ser submetidas em uma branch específica e passar pela revisão antes do merge. | Luana Torres e Giulia | 3         |

| Entregar um arquivo `.txt` contendo o link para o repositório, o nome e a matrícula dos integrantes | O arquivo deve ser gerado e entregue até a data limite definida pelo cronograma do projeto. | Luiz Felipe e Erik | 2         |

---

## Política de Branching: Trunk-Based Development (TBD)

--- 
Trunk-Based Development é uma prática de controle de versão em que todos os desenvolvedores colaboram em uma única branch principal, chamada de "trunk" (geralmente a branch main ou master), e fazem commits frequentes diretamente nela ou através de Pull Requests de pequenas branches temporárias. Essa abordagem promove integração contínua, simplifica o gerenciamento de branches e reduz conflitos de merge.
---

## Velocity e Pontuação
Abaixo estão os pontos atribuídos às histórias de usuário para o cálculo da métrica **velocity**:

| Sprint       | Histórias de Usuário Desenvolvidas         | Pontos Concluídos |
|--------------|-------------------------------------------|-------------------|
| Sprint 1     | Especificar os cenários BDD das histórias de usuário usando o Cucumber        | 5         |
| Sprint 2     |  Abrir uma Pull Request com as especificações dos testes de aceitação (BDD) no repositório principal         | 3         |
| Sprint 3     |  Entregar um arquivo .txt contendo o link para o repositório, o nome e a matrícula dos integrantes         | 2         |

---




> **Nota:** Este documento deve ser atualizado ao longo do desenvolvimento para refletir as mudanças e progressos do projeto.

# Projeto Avalia - Wiki

Esta wiki documenta a estrutura e as funcionalidades do projeto Avalia, uma aplicação Rails que gerencia autenticação, cadastro, edição de usuários, redefinição de senhas e aprovação de cadastros. A documentação inclui detalhes sobre o que cada controlador faz, seus métodos, parâmetros, valores de retorno e efeitos colaterais.

## Sumário
1. [ApplicationController](#applicationcontroller)
2. [HomeController](#homecontroller)
3. [UsersController](#userscontroller)
4. [EditUsersController](#edituserscontroller)
5. [PasswordResetsController](#passwordresetscontroller)
6. [ApprovalsController](#approvalscontroller)
7. [Stimulus Setup](#stimulus-setup)
8. [Gerando Documentação com RDoc](#gerando-documentação-com-rdoc)

---

## 1. ApplicationController

O `ApplicationController` é a classe base para todos os controladores do projeto. Ele garante que as ações protegidas exijam autenticação e fornece o método `current_user` para acesso ao usuário autenticado.

```ruby
# Controlador base da aplicação. Garante que o usuário esteja autenticado antes de acessar qualquer ação.
class ApplicationController < ActionController::Base
  before_action :authenticate_user!
  helper_method :current_user

  private

  # Verifica se há um usuário autenticado. Se não houver, redireciona para a página inicial com alerta.
  #
  # @return [void]
  def authenticate_user!
    unless current_user
      redirect_to root_path, alert: "Você precisa estar logado."
    end
  end

  # Retorna o usuário atualmente autenticado, com base no e-mail armazenado na sessão.
  #
  # @return [User, nil] O usuário logado ou nil se não houver.
  def current_user
    @current_user ||= User.find_by(email: session[:user_email])
  end
end
```