# ❓ FAQ — Perguntas Frequentes

Bem-vindo à seção de Perguntas Frequentes do **FeedBadger**! Aqui listamos dúvidas comuns e soluções para problemas que você pode encontrar ao usar ou desenvolver o sistema.

---

## 1. A extensão do Chrome não abre o frontend. O que fazer?

    Verifique se o frontend está rodando em http://localhost:3000.

    Confirme que a extensão está carregada em modo desenvolvedor no Chrome.

    Caso tenha alterado a porta do frontend, atualize o código da extensão para apontar para a nova URL.

## 2. Recebo erros ao rodar o backend. Como depurar?

    Confira se as dependências estão instaladas (npm install).

    Verifique o arquivo .env para configurações corretas.

    Veja os logs no terminal para mensagens de erro detalhadas.

    Reinicie o servidor após mudanças na configuração.

## 3. Posso usar outro banco de dados que não seja PostgreSQL?

Atualmente, o projeto é configurado para PostgreSQL. Usar outro banco pode demandar adaptações no ORM e nas configurações do backend.
## 4. Como contribuir com o projeto?

    Abra uma issue para discutir novas funcionalidades ou bugs.

    Fork o repositório, faça suas alterações e envie um pull request.

    Siga as boas práticas de código e mantenha a documentação atualizada.

## 5. Onde encontro a documentação da API?

A documentação dos endpoints está disponível na página Endpoints da API desta wiki.
## 6. Como reseto os dados do banco?

Você pode apagar as tabelas diretamente no banco ou executar comandos específicos do ORM para resetar o schema. Lembre-se de fazer backup se necessário.
## 7. O que fazer se o frontend não conectar ao backend?

    Verifique se ambos estão rodando nas portas corretas.

    Cheque se não há bloqueio de CORS configurado no backend.

    Confirme as URLs e endpoints configurados no frontend.