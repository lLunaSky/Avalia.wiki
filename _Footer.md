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
---
## 2.HomeController
Responsável pelo fluxo de login, logout e redirecionamento para a página de links após a autenticação. Evita que usuários já logados acessem a página de login novamente.
```ruby
# Controlador responsável pela página inicial, login, logout e redirecionamento de usuários.
class HomeController < ApplicationController
  skip_before_action :authenticate_user!, only: [:index, :create_login]
  before_action :redirect_if_logged_in, only: [:index]

  # Exibe a página de login.
  def index
  end

  # Realiza o processo de login. Busca o usuário pelo email ou matrícula e autentica a senha.
  # Se o usuário estiver pendente (role nil), renderiza a página de login com alerta.
  # Caso contrário, armazena o e-mail na sessão e redireciona para a página de links.
  #
  # @return [void]
  def create_login
    user = find_user_by_login_param(login_param)
    
    if authenticated_user?(user)
      handle_authentication_result(user)
    else
      handle_failed_authentication
    end
  end

  # Realiza o logout, limpando a sessão e redirecionando para a página inicial.
  def logout
    session[:user_email] = nil
    redirect_to root_path, notice: "Logout realizado com sucesso!"
  end

  # Exibe a página de links para usuários autenticados.
  def links
  end

  private

  # Retorna o parâmetro de login (email) enviado pelo formulário.
  def login_param
    params[:email]
  end

  # Retorna o parâmetro de senha enviado pelo formulário.
  def password_param
    params[:password]
  end

  # Procura o usuário usando email ou matrícula.
  #
  # @param login [String] O valor do login.
  # @return [User, nil]
  def find_user_by_login_param(login)
    User.find_by(email: login) || User.find_by(matricula: login)
  end

  # Verifica se o usuário foi autenticado usando o password.
  #
  # @param user [User] O usuário encontrado.
  # @return [Boolean]
  def authenticated_user?(user)
    user&.authenticate(password_param)
  end

  # Trata o resultado da autenticação: se o cadastro está pendente ou se o login foi bem-sucedido.
  #
  # @param user [User]
  def handle_authentication_result(user)
    if user.role.nil?
      handle_pending_approval
    else
      handle_successful_login(user)
    end
  end

  # Em caso de login bem-sucedido, salva o e-mail do usuário na sessão e redireciona para a página de links.
  #
  # @param user [User]
  def handle_successful_login(user)
    session[:user_email] = user.email
    redirect_to links_path, notice: "Login realizado com sucesso!"
  end

  # Se o cadastro do usuário estiver pendente, exibe alerta e renderiza a página de login.
  def handle_pending_approval
    flash.now[:alert] = "O seu cadastro ainda não foi avaliado!"
    render :index
  end

  # Em caso de falha na autenticação, redireciona para a página de login com alerta.
  def handle_failed_authentication
    flash[:alert] = "Login ou senha inválidos."
    redirect_to login_path
  end

  # Se o usuário já estiver logado, redireciona-o para a página de links.
  def redirect_if_logged_in
    if current_user.present?
      redirect_to links_path, notice: "Você já está logado!"
    end
  end
end
```
---