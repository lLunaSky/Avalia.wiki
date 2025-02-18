# Projeto Rails - Documentação

## Índice
- [Introdução](#introdução)
- [Autenticação e Controle de Acesso](#autenticação-e-controle-de-acesso)
  - [ApplicationController](#applicationcontroller)
- [Gerenciamento de Aprovações](#gerenciamento-de-aprovações)
  - [ApprovalsController](#approvalscontroller)
- [Edição de Usuários](#edição-de-usuários)
  - [EditUsersController](#edituserscontroller)
- [Home e Login](#home-e-login)
  - [HomeController](#homecontroller)
- [Reset de Senha](#reset-de-senha)
  - [PasswordResetsController](#passwordresetscontroller)
- [Gerenciamento de Usuários](#gerenciamento-de-usuários)
  - [UsersController](#userscontroller)
- [Stimulus e Importmap](#stimulus-e-importmap)

---

## Introdução
Este repositório contém um projeto Rails com autenticação de usuários, gerenciamento de templates e controle de acesso. Abaixo está a documentação dos controllers e suas funcionalidades.

---

## Autenticação e Controle de Acesso
### `ApplicationController`
```ruby
class ApplicationController < ActionController::Base
  before_action :authenticate_user!
  helper_method :current_user

  private

  # Garante que o usuário esteja autenticado
  def authenticate_user!
    unless current_user
      redirect_to root_path, alert: "Você precisa estar logado."
    end
  end

  # Retorna o usuário atualmente autenticado
  def current_user
    @current_user ||= User.find_by(email: session[:user_email])
  end
end
```

---

## Gerenciamento de Aprovações
### `ApprovalsController`
```ruby
class ApprovalsController < ApplicationController
  before_action :authenticate_user!
  before_action :authorize_admin_or_docente, only: [:index, :approve_user, :reject_user]
  before_action :set_user, only: [:approve_user, :reject_user]

  # Lista usuários pendentes de aprovação
  def index
    @pending_users = User.where(role: nil)
    render 'pending_approvals'
  end

  # Rejeita um usuário pendente
  def reject_user
    @user.destroy!
    redirect_to pending_approvals_path, notice: "Cadastro recusado com sucesso!"
  rescue ActiveRecord::RecordNotDestroyed => e
    redirect_to pending_approvals_path, alert: "Erro ao recusar cadastro: #{e.message}"
  end

  # Aprova um usuário e define um cargo
  def approve_user
    if @user.update(user_params)
      redirect_pending_approvals(notice: "Cadastro aprovado com sucesso!")
    else
      redirect_pending_approvals(alert: "Erro ao aprovar cadastro: #{@user.errors.full_messages.join(', ')}")
    end
  end

  private

  def set_user
    @user = User.find(params[:id])
  end

  def user_params
    params.permit(:role)
  end

  def authorize_admin_or_docente
    unless current_user&.role.in?(%w[administrador docente])
      redirect_to root_path, alert: "Acesso negado."
    end
  end
end
```

---

## Edição de Usuários
### `EditUsersController`
```ruby
class EditUsersController < ApplicationController
  before_action :authenticate_user!
  before_action :set_user, only: [:edit, :update, :destroy]
  before_action :authorize_user!, only: [:edit, :update, :destroy]

  def edit; end

  def destroy
    if @user.destroy
      redirect_to root_path, notice: 'Conta excluída com sucesso.'
    else
      redirect_to edit_edit_user_path(current_user), alert: 'Erro ao excluir a conta. Tente novamente.'
    end
  end

  private

  def set_user
    @user = User.find(params[:id])
  end

  def authorize_user!
    redirect_to links_path, alert: 'Você não tem permissão para editar este perfil.' unless current_user == @user
  end
end
```

---

## Home e Login
### `HomeController`
```ruby
class HomeController < ApplicationController
  skip_before_action :authenticate_user!, only: [:index, :create_login]
  before_action :redirect_if_logged_in, only: [:index]

  def index; end

  def create_login
    user = find_user_by_login_param(login_param)
    
    if authenticated_user?(user)
      handle_authentication_result(user)
    else
      handle_failed_authentication
    end
  end

  def logout
    session[:user_email] = nil
    redirect_to root_path, notice: "Logout realizado com sucesso!"
  end

  private

  def authenticated_user?(user)
    user&.authenticate(password_param)
  end
end
```

---

## Reset de Senha
### `PasswordResetsController`
```ruby
class PasswordResetsController < ApplicationController
  before_action :authenticate_user!
  before_action :authorize_admin_or_docente, only: [:index, :reset_password]
  before_action :find_user, only: [:reset_password]

  def reset_password
    new_password = generate_random_password
    if @user.update(password: new_password, password_confirmation: new_password)
      redirect_with_password(new_password)
    else
      redirect_with_errors
    end
  end

  private

  def generate_random_password
    rand(100_000..999_999).to_s
  end
end
```

---

## Gerenciamento de Usuários
### `UsersController`
```ruby
class UsersController < ApplicationController
  skip_before_action :authenticate_user!, only: [:new, :create]

  def new
    @user = User.new
  end

  def create
    @user = User.new(user_params)
    if @user.save
      redirect_to login_path, notice: "Cadastro realizado com sucesso! Faça login."
    else
      render :new
    end
  end

  private

  def user_params
    params.require(:user).permit(:name, :email, :password, :password_confirmation)
  end
end
```