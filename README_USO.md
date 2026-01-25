# 📖 Guia de Uso e Configuração

Este guia contém todas as instruções necessárias para instalar, configurar e executar a aplicação de Gerenciamento de Estoque em seu ambiente local.

---

## 🚀 Como Configurar o Projeto

## ⚙️ Pré-requisitos

Antes de começar, certifique-se de que você tem os seguintes softwares instalados em sua máquina:

-   [Node.js](https://nodejs.org/)
-   [npm](https://www.npmjs.com/)
-   [Docker](https://www.docker.com/get-started)
-   [Docker Compose](https://docs.docker.com/compose/install/)

Agora, siga os passos abaixo na ordem indicada:

### 1. Clone o repositório:

```bash
git clone https://github.com/rinmarys/junior-technical-assessment.git
cd junior-technical-assessment
```

### 2. Instalação de Dependências

Execute o seguinte comando para instalar todas as dependências do projeto listadas no projeto.
```bash
npm install
```

### 3. Inicie o banco de dados

Certifique-se que o Docker Destok esteja aberto no seu computador e rode o seguinte comando:
```bash
docker-compose up -d
```
Este comando irá iniciar um container Docker com o banco de dados PostgreSQL.

### 4. Variáveis de Ambiente

Crie um arquivo `.env` na raiz do projeto contendo:
```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5433/postgres"
```

### 5. Gere o Cliente Prisma

Aguarde alguns segundos para o banco iniciar completamente e execute os comandos para gerar o cliente do ORM e sincronizar o schema:
 ```bash
    npx prisma db push
    npx prisma generate
```

### 6. Execute a Aplicação

Agora você pode iniciar o servidor de desenvolvimento do Next.js, rode o comando:
```bash
npm run dev
```
Abra [http://localhost:3000](http://localhost:3000) em seu navegador para ver o resultado.

---

## Informações do Banco de Dados

O banco de dados PostgreSQL é executado dentro de um container Docker. As configurações de conexão estão definidas no arquivo `docker-compose.yml`:

-   **Host:** `localhost`
-   **Porta:** `5433`
-   **Usuário:** `postgres`
-   **Senha:** `postgres`
-   **Nome do Banco:** `postgres`

---

## 📖 Como Usar o Sistema

Após acessar a aplicação em `http://localhost:3000`, siga este fluxo sugerido para testar todas as funcionalidades:

### 1. Gestão de Categorias
- Vá até a aba **Categorias**.
- Clique em **"Nova Categoria"** para cadastrar categorias como "Eletrônicos" ou "Limpeza".
- Você pode editar os nomes ou excluir categorias (desde que não existam produtos vinculados a elas).

### 2. Cadastro de Produtos
- Acesse a aba **Produtos**.
- Clique em **"Novo Produto"** e preencha o SKU, Nome, Marca e selecione a Categoria criada anteriormente.
- Defina um **Estoque Mínimo**. Isso ativará os alertas visuais quando o saldo estiver baixo.

### 3. Movimentações de Estoque (Entradas e Saídas)
- Vá para a aba **Movimentações**.
- Registre uma **Entrada** para abastecer o saldo inicial de um produto.
- Registre uma **Saída** para simular uma venda ou consumo.
- *Nota:* O sistema impedirá saídas que resultem em saldo negativo, garantindo a integridade do seu estoque físico.

### 4. Monitoramento e Filtros Avançados

O sistema foi projetado para oferecer controle total sobre os dados através de filtros inteligentes em todas as telas principais:

#### 📁 Gestão de Categorias

* **Busca por Nome:** Localiza rapidamente categorias específicas pelo nome.
* **Ordenação Cronológica:** Permite visualizar a ordem de criação das categorias para melhor organização do catálogo.
  
#### 📦 Gestão de Produtos

* **Busca Global:** Busca em tempo real por **Nome**, **SKU** ou **Marca**.
* **Filtro por Categoria:** Seletor dinâmico que filtra produtos vinculados a uma categoria específica.
* **Estado do Estoque:** Filtra apenas itens com saldo **menor ou igual** ao estoque mínimo.
* **Ordenação:** Organiza a lista pelos cadastros **Mais recentes** ou **Mais antigos**.

#### 🔄 Histórico de Movimentações

* **Busca por Produto:** Filtra o histórico de entradas e saídas digitando o nome ou SKU do produto.
* **Filtro por Tipo:** Permite visualizar apenas **Entradas** ou apenas **Saídas**.
* **Histórico Recente:** Ordenação automática que coloca as movimentações mais recentes no topo para auditoria rápida.

#### 📊 Estado de Estoque

* **Busca Global:** Busca em tempo real por **Nome** ou **SKU**.
* **Saldo Atual:** O sistema calcula o saldo em tempo real somando entradas e subtraindo saídas, exibindo o status de cada item diretamente na tabela para evitar consultas manuais.
* **Filtro de Status de Estoque:** Permite focar na saúde do inventário através de estados pré-definidos:
* **Todos os Status:**
* **✅ Estoque OK:** Exibe apenas produtos com saldo confortável (acima do estoque mínimo).
* **⚠️ Nível Crítico:** Filtra itens que atingiram ou estão abaixo do estoque mínimo (alerta de reposição).
* **🚫 Esgotado:** Localiza rapidamente produtos com saldo zero no sistema.
