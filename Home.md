# 📘 FeedBadger API — Documentação do Front-end

Bem-vindo à documentação da **FeedBadger API**.

FeedBadger permite que usuários forneçam **feedbacks rápidos e intuitivos**, em poucos cliques, selecionando se o feedback é **positivo ou negativo** e ajustando **sliders de características** (como empatia, proatividade, comunicação, etc.) para, de forma prática, apontar o que pesou na avaliação (como empatia, proatividade, comunicação, etc.).

---

## ⚙️ Visão Geral da API

A API foi construída com foco em simplicidade, segurança e desempenho. Ela é responsável por:

- 📨 Receber, armazenar e categorizar feedbacks
- 📊 Fornecer dados para visualizações no front-end
- 🧩 Lidar com usuários, times e características avaliáveis

---

## 🚦 Fluxo de Feedback

1. **Selecionar usuário para avaliar**
2. **Escolher tipo de feedback**: `positivo` 👍 ou `negativo` 👎
3. **Ajustar sliders** de características para os valores observados
4. **Enviar feedback**

---

## 🛠️ Tecnologias Utilizadas

- **Nest.js**
- **PostgreSQL** com **Prisma**
- **Docker** para ambiente isolado

---