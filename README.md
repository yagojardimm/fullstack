<img width="512" height="122" alt="image" src="https://github.com/user-attachments/assets/501c7a12-66df-4103-b0e9-705825cd0276" />


**Curso:** Engenharia de Software<br>
**Disciplina:** Laboratório de FullStack<br>
**Professor:** Fabricio Dias<br>
**Aluno:** Yago da Costa Jardim Alves Braga
---
# 🚀 Evolução do Projeto: CRUD Cars & Infraestrutura Docker

Este repositório documenta a evolução das atividades práticas da disciplina de Laboratório de Fullstack, partindo da implementação de lógica de persistência até a orquestração de infraestrutura com Docker.

---

## 📅 Etapa 1: Desenvolvimento de CRUD Relacional (Março 2026)
**Período:** 23/03/2026 a 29/03/2026

### 📋 Enunciado
Desenvolver os métodos **POST, PUT e DELETE** para o CRUD de uma entidade `cars` utilizando o banco de dados relacional **MySQL**. Esta etapa utilizou como base o código estruturado em 23/02/2026.

### 🛠️ Implementações Realizadas:
* Criação de endpoints para inserção, atualização e remoção de veículos.
* Integração com MySQL para persistência de dados relacionais.
* Validação de campos obrigatórios do objeto `cars`.

---

## 📅 Etapa 2: Orquestração e Múltiplos Serviços (Abril 2026)
**Período:** 30/03/2026 a 05/04/2026

### 📋 Enunciado
Criação de um ambiente robusto utilizando **Docker Compose** para gerenciar múltiplos serviços de banco de dados e garantir a persistência e comunicação entre eles.

### 🛠️ Requisitos Atendidos:
* **Docker Compose:** Orquestração centralizada dos serviços.
* **Múltiplos Bancos:** Subida simultânea de containers **MongoDB** (NoSQL) e **MySQL** (Relacional).
* **Network Personalizada:** Criação de uma rede isolada para comunicação segura entre os containers.
* **Volumes de Dados:** Configuração de volumes para garantir que as informações não sejam perdidas ao reiniciar os containers.

---

## 🏗️ Como o projeto está organizado atualmente

Agora, a aplicação une as duas etapas. Você pode subir todo o ambiente de bancos e a API com um único comando:

\`\`\`bash
docker-compose up -d
\`\`\`

### Detalhes da Infraestrutura:
* **Rede:** `backend-network` (Personalizada)
* **Persistência:** Pastas locais mapeadas para os containers de DB.
