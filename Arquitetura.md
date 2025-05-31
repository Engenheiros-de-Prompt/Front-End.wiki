# 🏗️ Arquitetura do Projeto

O projeto **FeedBadger** segue uma arquitetura baseada no padrão **MVC (Model-View-Controller)**, organizada em **camadas bem definidas**. Essa abordagem foi escolhida por ser amplamente adotada no desenvolvimento web e, principalmente, por oferecer uma estrutura clara, escalável e de fácil manutenção — especialmente importante para times em formação ou projetos colaborativos.

---

## 📐 Padrão MVC

A arquitetura MVC (Model-View-Controller) separa a lógica do sistema em três responsabilidades principais:

- **Model (Modelo):** Representa os dados da aplicação e a lógica de negócio. No caso do FeedBadger, é onde ficam os modelos de usuários, feedbacks, e outras entidades relacionadas ao domínio do sistema.
- **View (Visualização):** Responsável pela interface com o usuário. Embora este projeto foque mais no backend e na extensão, a separação da view é mantida para a renderização de respostas (ex: JSON).
- **Controller (Controlador):** Camada intermediária que recebe as requisições, processa dados com a ajuda dos models e retorna as respostas apropriadas às views. Também é onde ocorre a validação e o roteamento principal.

---

## 🧱 Camadas da Aplicação

Além da separação lógica do MVC, organizamos o projeto em **camadas** para promover **coerência**, **isolamento de responsabilidades** e **facilidade de testes e manutenção**.

### 🔸 1. Camada de Roteamento
Define os endpoints da API e direciona as requisições para os controladores apropriados.

### 🔸 2. Camada de Controle (Controllers)
Contém a lógica de controle que trata as requisições, valida dados de entrada e coordena a resposta usando os services e os models.

### 🔸 3. Camada de Serviço (Services)
Centraliza a lógica de negócio. Os services podem ser reutilizados por múltiplos controladores, facilitando testes e organização.

### 🔸 4. Camada de Dados (Models/Repositories)
Responsável pela comunicação com o banco de dados. Utilizamos modelos para representar as entidades e, em alguns casos, repositórios para abstrair as operações de leitura/escrita.

---

## 📁 Estrutura de Pastas (Exemplo Simplificado)

```plaintext
src/
├── controllers/
│   └── feedbackController.js
├── models/
│   └── feedbackModel.js
├── services/
│   └── feedbackService.js
├── routes/
│   └── feedbackRoutes.js
├── database/
│   └── connection.js
└── app.js

```

---

✅ Por que escolhemos essa arquitetura?

Adotamos o modelo MVC em camadas porque:

    Facilita a colaboração entre membros do time, já que cada camada tem responsabilidades bem definidas.

    Torna o código mais organizado, separando regras de negócio, regras de interface e lógica de persistência.

    Simplifica a manutenção e testes, permitindo modificar ou estender funcionalidades com baixo acoplamento.

    É uma arquitetura bastante comum no mercado, o que ajuda no aprendizado e preparação para projetos reais.

---

📌 Conclusão

A arquitetura em camadas com padrão MVC foi essencial para mantermos o projeto escalável, compreensível e acessível, especialmente durante o desenvolvimento colaborativo. Essa estrutura oferece uma base sólida para evolução do sistema e facilita a integração de novos colaboradores no time.
