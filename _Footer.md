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
7. [AvaliacoesController](#avaliacoescontroller)
8. [Stimulus Setup](#stimulus-setup)
9. [Gerando Documentação com RDoc](#gerando-documentação-com-rdoc)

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

## 2. HomeController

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

## 3. UsersController

Gerencia o cadastro de novos usuários. Ao cadastrar com sucesso, redireciona para a página de login sem realizar o login automático.

```ruby

# Controlador responsável pela criação de novos usuários.
class UsersController < ApplicationController
  skip_before_action :authenticate_user!, only: [:new, :create]

  # Exibe o formulário para um novo usuário.
  def new
    @user = User.new
  end

  # Cria um novo usuário com os parâmetros permitidos.
  # Se o cadastro for bem-sucedido, limpa qualquer dado de sessão e redireciona para a página de login.
  # Se falhar, exibe os erros e renderiza novamente o formulário.
  def create
    @user = User.new(user_params)
    
    if @user.save
      handle_successful_signup
    else
      handle_failed_signup
    end
  end

  private

  # Trata o caso de cadastro bem-sucedido.
  def handle_successful_signup
    clear_session_email
    redirect_to login_path, notice: "Cadastro realizado com sucesso! Faça login."
  end

  # Trata o caso de falha no cadastro.
  def handle_failed_signup
    set_flash_errors
    render :new
  end

  # Limpa o email da sessão (garante que o login não ocorra automaticamente).
  def clear_session_email
    session[:user_email] = nil
  end

  # Define as mensagens de erro baseadas nos erros do modelo.
  def set_flash_errors
    flash.now[:alert] = @user.errors.full_messages.join(", ")
  end

  # Permite apenas os parâmetros necessários para a criação de um usuário.
  def user_params
    params.require(:user).permit(
      :name,
      :email,
      :password,
      :password_confirmation,
      :role,
      :course,
      :matricula,
      :usuario,
      :formacao
    )
  end
end

```

---

## 4. EditUsersController

Responsável por gerenciar a edição, atualização e exclusão do perfil do usuário. Apenas o usuário proprietário pode editar ou excluir sua conta.

```ruby

# Controlador responsável pela edição, atualização e exclusão de usuários.
# Apenas o usuário autenticado pode editar ou excluir sua própria conta.
class EditUsersController < ApplicationController
  before_action :authenticate_user!
  before_action :set_user, only: [:edit, :update, :destroy]
  before_action :authorize_user!, only: [:edit, :update, :destroy]
  
  # Exibe o formulário de edição do usuário.
  def edit
  end
  
  # Exclui a conta do usuário.
  # Redireciona para a página inicial com uma mensagem de sucesso ou retorna para o formulário com erro.
  def destroy
    if @user.destroy
      redirect_to root_path, notice: 'Conta excluída com sucesso.'
    else
      redirect_to edit_user_path(current_user), alert: 'Erro ao excluir a conta. Tente novamente.'
    end
  end
  
  # Atualiza os dados do usuário.
  # Se a atualização for bem-sucedida, redireciona para a página de links.
  # Caso contrário, exibe os erros e redireciona para a página de edição.
  def update
    if @user.update(user_params)
      handle_successful_update
    else
      handle_failed_update
    end
  end
      
  private
  
  # Redireciona para a página de links com uma mensagem de sucesso.
  def handle_successful_update
    redirect_to links_path, notice: 'Usuário atualizado com sucesso.'
  end
  
  # Lida com a falha na atualização, definindo os erros no flash e redirecionando para o formulário de edição.
  def handle_failed_update
    set_error_flash
    redirect_to edit_user_path(@user), alert: flash[:alert]
  end
  
  # Define os erros do modelo no flash para exibição na view.
  def set_error_flash
    flash[:alert] = @user.errors.full_messages.join(", ")
    flash[:form_params] = user_params.to_h
  end
  
  # Busca o usuário com base no ID dos parâmetros.
  def set_user
    @user = User.find(params[:id])
  end

  # Verifica se o usuário atual é o mesmo que o usuário que está sendo editado.
  # Se não for, redireciona para a página de links com uma mensagem de alerta.
  def authorize_user!
    unless current_user == @user
      redirect_to links_path, alert: 'Você não tem permissão para editar este perfil.'
    end
  end

  # Permite apenas os parâmetros necessários para atualizar o usuário.
  def user_params
    params.require(:user).permit(:usuario, :password, :password_confirmation)
  end
end

```

---

## 5. PasswordResetsController

Gerencia o processo de redefinição de senhas. Apenas administradores ou docentes podem acessar essa funcionalidade para redefinir a senha de um usuário.

```ruby

# Controlador para redefinir senhas de usuários.
class PasswordResetsController < ApplicationController
  before_action :authenticate_user!
  before_action :authorize_admin_or_docente, only: [:index, :reset_password]
  before_action :find_user, only: [:reset_password]
  before_action :validate_user_presence, only: [:reset_password]
  
  # Exibe a página de pesquisa para encontrar um usuário pelo email ou matrícula.
  # Se o parâmetro :email for fornecido, realiza a busca e renderiza a view 'pesquisa'.
  def index
    search_user if params[:email].present?
    render 'pesquisa'
  end
  
  # Redefine a senha do usuário.
  # Gera uma nova senha aleatória de 6 dígitos e atualiza o usuário.
  # Redireciona com uma mensagem de sucesso ou de erro, conforme o resultado.
  def reset_password
    new_password = generate_random_password
    
    if @user.update(password: new_password, password_confirmation: new_password)
      redirect_with_password(new_password)
    else
      redirect_with_errors
    end
  end
  
  private
  
  # Busca o usuário com base no email ou matrícula.
  def search_user
    @user = User.find_by(email: params[:email]) || User.find_by(matricula: params[:email])
  end
  
  # Encontra o usuário pelo ID passado nos parâmetros.
  def find_user
    @user = User.find_by(id: params[:id])
  end
  
  # Verifica se o usuário foi encontrado; caso contrário, redireciona com alerta.
  def validate_user_presence
    return if @user.present?
    redirect_to password_resets_path, alert: "Usuário não encontrado."
  end
  
  # Gera uma senha aleatória de 6 dígitos.
  #
  # @return [String] A nova senha gerada.
  def generate_random_password
    rand(100_000..999_999).to_s
  end
  
  # Redireciona para a página de pesquisa com uma mensagem de sucesso contendo a nova senha.
  #
  # @param password [String] A nova senha gerada.
  def redirect_with_password(password)
    redirect_to password_resets_path(email: @user.email),
                notice: "Senha resetada com sucesso! Nova senha: #{password}"
  end
  
  # Redireciona para a página de pesquisa com uma mensagem de erro se a redefinição falhar.
  def redirect_with_errors
    redirect_to password_resets_path(email: @user.email),
                alert: "Erro ao resetar senha: #{@user.errors.full_messages.join(', ')}"
  end
  
  # Permite o acesso às ações deste controlador apenas a administradores e docentes.
  def authorize_admin_or_docente
    return if current_user.role.in?(%w[administrador docente])
    redirect_to root_path, alert: "Acesso negado."
  end
end

```

---

## 6. ApprovalsController

Gerencia a aprovação e rejeição de cadastros de usuários. Apenas administradores e docentes podem aprovar ou rejeitar usuários pendentes.

```ruby

# Controlador para aprovação ou rejeição de cadastros de usuários.
class ApprovalsController < ApplicationController
  before_action :authenticate_user!
  before_action :authorize_admin_or_docente, only: [:index, :approve_user, :reject_user]
  before_action :set_user, only: [:approve_user, :reject_user]
  
  # Exibe os usuários pendentes de aprovação (aqueles com `role` nulo).
  def index
    @pending_users = User.where(role: nil)
    render 'pending_approvals'
  end
  
  # Rejeita o cadastro do usuário, excluindo seu registro.
  #
  # @return [void] Redireciona para a página de aprovações com uma mensagem de sucesso ou erro.
  def reject_user
    @user.destroy!
    redirect_to pending_approvals_path, notice: "Cadastro recusado com sucesso!"
  rescue ActiveRecord::RecordNotDestroyed => e
    redirect_to pending_approvals_path, alert: "Erro ao recusar cadastro: #{e.message}"
  end

  # Aprova o cadastro do usuário, atualizando o cargo (role) do usuário.
  #
  # @return [void] Redireciona para a página de aprovações com uma mensagem de sucesso ou erro.
  def approve_user
    if @user.update(user_params)
      redirect_pending_approvals(notice: "Cadastro aprovado com sucesso!")
    else
      redirect_pending_approvals(alert: "Erro ao aprovar cadastro: #{@user.errors.full_messages.join(', ')}")
    end
  end
  
  private
  
  # Busca o usuário pelo ID nos parâmetros.
  def set_user
    @user = User.find(params[:id])
  end
  
  # Valida o cargo enviado; se inválido, redireciona com alerta.
  def validate_role
    return if valid_role?(user_params[:role])
  
    redirect_pending_approvals(alert: "Cargo inválido.")
  end
  
  # Verifica se o usuário autenticado tem permissão para aprovar o cadastro.
  def authorize_approval
    return if authorized_to_approve?(user_params[:role])
  
    redirect_pending_approvals(alert: "Você não tem permissão para realizar esta ação.")
  end
  
  # Redireciona para a página de aprovações com uma mensagem flash.
  #
  # @param flash_options [Hash] Opções com :notice ou :alert.
  def redirect_pending_approvals(flash_options)
    redirect_to pending_approvals_path, flash_options
  end
  
  # Permite apenas o parâmetro :role para atualização.
  def user_params
    params.permit(:role)
  end

  # Verifica se o cargo fornecido é válido.
  #
  # @param role [String] O cargo a ser verificado.
  # @return [Boolean] Retorna true se o cargo for válido, false caso contrário.
  def valid_role?(role)
    ["discente", "docente", "administrador"].include?(role)
  end

  # Verifica se o usuário autenticado tem permissão para aprovar o cadastro.
  #
  # @param new_role [String] O novo cargo para o usuário.
  # @return [Boolean] Retorna true se autorizado, false caso contrário.
  def authorized_to_approve?(new_role)
    current_user.role == "administrador" || (current_user.role == "docente" && new_role != "administrador")
  end

  # Restringe o acesso às ações deste controlador apenas para administradores e docentes.
  def authorize_admin_or_docente
    unless current_user && current_user.role.in?(["administrador", "docente"])
      redirect_to root_path, alert: "Acesso negado."
    end
  end
end

```

---

## 7. AvaliacoesController

Gerencia visualização, criação e submissão de avaliações feitas pelos usuários. Ele carrega dados das disciplinas a partir de um JSON e permite que os usuários respondam às perguntas

```ruby

class AvaliacoesController < ApplicationController
  # Lista todas as avaliações disponíveis no JSON
  def index
    # Lê o arquivo JSON que contém as disciplinas e avaliações
    file = File.read(Rails.root.join('db', 'classes.json'))
    # Converte o conteúdo JSON em um array de hashes e armazena em @avaliacoes
    @avaliacoes = JSON.parse(file)
  end

  # Exibe uma avaliação específica e suas perguntas
  def show
    # Lê o JSON novamente para buscar os detalhes da avaliação
    file = File.read(Rails.root.join('db', 'classes.json'))
    avaliacoes = JSON.parse(file)

    # Busca a avaliação pelo código fornecido na URL (params[:id])
    @avaliacao = avaliacoes.find { |a| a["code"] == params[:id] }

    # Define perguntas fixas para a avaliação
    @perguntas = [
      { id: 1, texto: "Como você avalia o professor?", tipo: "opcoes" },
      { id: 2, texto: "O que poderia ser melhorado?", tipo: "texto" },
      { id: 3, texto: "Como você avalia a estrutura da disciplina?", tipo: "opcoes" }
    ]

    # Caso a avaliação não seja encontrada, redireciona o usuário para a lista de avaliações
    unless @avaliacao
      flash[:alert] = "Avaliação não encontrada!"
      redirect_to avaliacoes_path
    end
  end

  # Processa as respostas enviadas pelo usuário
  def submit
    # Debug para verificar os parâmetros recebidos no console
    puts "========== RECEBENDO PARÂMETROS =========="
    puts params.inspect

    # Busca a avaliação no banco de dados usando o código recebido na URL
    @avaliacao = Avaliacao.find_by(codigo: params[:id])
    puts "Avaliação encontrada? #{@avaliacao.inspect}"

    # Se a avaliação não existir no banco de dados, redireciona o usuário
    if @avaliacao.nil?
      flash[:alert] = "Avaliação não encontrada."
      redirect_to avaliacoes_path and return
    end

    # Mapeia as perguntas fixas para associar o ID ao texto correspondente
    perguntas_fixas = {
      "1" => "Como você avalia o professor?",
      "2" => "O que poderia ser melhorado?",
      "3" => "Como você avalia a estrutura da disciplina?"
    }

    # Itera sobre as respostas recebidas no formulário
    params[:respostas].each do |pergunta_id, resposta|
      # Obtém o texto correto da pergunta baseado no ID
      pergunta_texto = perguntas_fixas[pergunta_id]

      # Debug para verificar se os dados estão sendo salvos corretamente
      puts "Salvando resposta: #{pergunta_texto} - #{resposta}"

      # Cria um novo registro na tabela respostas associando à avaliação
      resposta_obj = Resposta.create(
        avaliacao: @avaliacao,
        pergunta: pergunta_texto,
        resposta: resposta,
        usuario: "Usuário Teste" # Aqui pode ser substituído pelo usuário autenticado
      )

      # Verifica se a resposta foi salva com sucesso
      if resposta_obj.persisted?
        puts "Resposta salva com sucesso: #{resposta_obj.inspect}"
      else
        puts "Erro ao salvar resposta: #{resposta_obj.errors.full_messages}"
      end
    end

    # Exibe uma mensagem de sucesso e redireciona para a página de avaliações
    flash[:notice] = "Avaliação enviada com sucesso!"
    redirect_to avaliacoes_path
  end
end


```

---

## 7. Complexidade ciclomática

Não foi possível usar o saikuro devido a versão da nossa aplicação e então optamos pelo flog que também avalia a complexidade ciclomática: aqui temos a complexidade da maioria dos nossos métodos.
 
Por algum motivo User#none aparecendo flog e não foi possível descobrir o motivo.

Após o refatoramento foi possível deixar todos abaixo de 10 ApprovalsController#approve_user que tinha por volta de 30.

```ruby

281.1: flog total
4.5: flog/method average

14.2: User#none 

9.5: ApprovalsController#authorized_to_approve?          app/controllers/approvals_controller.rb:56-58
9.0: ApprovalsController#approve_user                    app/controllers/approvals_controller.rb:18-24
8.1: EditUsersController#set_error_flash                 app/controllers/edit_users_controller.rb:36-39
7.9: PasswordResetsController#search_user                app/controllers/password_resets_controller.rb:24-26
7.8: PasswordResetsController#redirect_with_errors       app/controllers/password_resets_controller.rb:46-49
7.7: ApprovalsController#authorize_admin_or_docente      app/controllers/approvals_controller.rb:60-64
7.6: ApprovalsController#reject_user                     app/controllers/approvals_controller.rb:11-16
7.6: HomeController#current_user                         app/controllers/home_controller.rb:67-69
7.4: EditUsersController#destroy                         app/controllers/edit_users_controller.rb:9-15
5.9: UsersController#set_flash_errors                    app/controllers/users_controller.rb:34-36
5.9: PasswordResetsController#authorize_admin_or_docente app/controllers/password_resets_controller.rb:51-54
5.8: EditUsersController#handle_failed_update            app/controllers/edit_users_controller.rb:31-34
5.8: PasswordResetsController#index                      app/controllers/password_resets_controller.rb:7-10
5.6: HomeController#create_login                         app/controllers/home_controller.rb:8-16
5.6: UsersController#create                              app/controllers/users_controller.rb:8-16
5.5: AvaliacoesController#index                          app/controllers/avaliacoes_controller.rb:4-7
5.0: PasswordResetsController#none
4.7: ApprovalsController#validate_role                   app/controllers/approvals_controller.rb:32-36
4.7: ApprovalsController#authorize_approval              app/controllers/approvals_controller.rb:38-42
4.7: HomeController#redirect_if_logged_in                app/controllers/home_controller.rb:71-75
4.7: EditUsersController#authorize_user!                 app/controllers/edit_users_controller.rb:45-49
4.5: EditUsersController#update                          app/controllers/edit_users_controller.rb:17-23

```

---

## Resumo Geral

ApplicationController: Garante que o usuário esteja autenticado e fornece o método current_user.

HomeController: Gerencia o fluxo de login, logout e redirecionamento para a página de links.

UsersController: Gerencia o cadastro de novos usuários, sem login automático.

EditUsersController: Permite que o usuário autenticado edite ou exclua sua conta.

PasswordResetsController: Permite que administradores e docentes resetem a senha dos usuários, com funcionalidade de busca e geração de nova senha.

ApprovalsController: Gerencia a aprovação ou rejeição de cadastros de usuários, com verificação de permissões e validação do cargo.

AvaliacoesController: Gerencia o fluxo de avaliações, permitindo que usuários respondam a questionários.

Documentação com RDoc: Utilizamos RDoc para documentar os métodos com uma breve descrição, parâmetros, retornos e efeitos colaterais.