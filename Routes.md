<p> Bem-vindo à Wiki de Rotas, aqui é descrito informações detalhadas sobre o sistema de rotas deste projeto no GitHub. Esta Wiki foi criada para fornecer uma documentação clara e abrangente sobre como a navegação e o roteamento são implementados e gerenciados em nosso código.

# Predict.js

Essa rota recebe uma requisição POST com a latitude/longitude do usuário, encontra a estação de monitoramento climático mais próxima e chama o modelo de previsão (predict_oc.py) para ela. Após isso, é devolvido o resultado da previsão.