# 📝 Projeto Blog

Um blog simples feito com **Ruby on Rails** para fins de estudo e prática de desenvolvimento web.  
Este projeto permite criar, editar e excluir posts, além de visualizar conteúdo dinâmico via web.

---

## 🚀 Funcionalidades

- 💬 Criar postagens de blog
- ✏️ Editar publicações existentes
- ❌ Excluir posts
- 📄 Listar posts publicados
- 🧠 Estrutura básica de um blog com CRUD completo

---

## 🛠 Tecnologias Utilizadas

O projeto foi desenvolvido com as seguintes tecnologias:

| Tecnologia | Versão |
|------------|--------|
| Ruby       | (definida no arquivo `ruby-version`) |
| Rails      | (definida no `Gemfile`) |
| Postgresql | Banco de dados padrão |

---

## 📥 Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- ✔ Git
- ✔ Ruby
- ✔ Rails
- ✔ Postgresql ou outro banco de dados compatível

---

## 🧰 Instalação

Siga os passos abaixo para rodar o projeto localmente:

```bash
# Clone este repositório
git clone https://github.com/LindomarCabral/projeto_blog.git

# Entre na pasta do projeto
cd projeto_blog

# Instale as dependências do Rails
bundle install

# Crie o banco de dados e rode as migrations
rails db:create
rails db:migrate

# Inicie o servidor Rails
rails server
