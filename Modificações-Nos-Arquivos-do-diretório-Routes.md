# Mudanças e Correções
Foi adicionado ao diretório routes do backend um arquivo de configuração chamado config.json onde estão definido as urls que serão usadas pelos modelos Inmet.js e Soundings.js
Ambos os modelos agora acessam a URL através do config.json 

Na versão anterior o arquivo Inmet.js que faz a requisição para a URL onde ficam todos os dados e formata esses dados no modelo ideal pro projeto estava bugado, quando a variável date era armazenada no banco todas as entradas estavam com a hora travadas em 02:00, este problema foi resolvido e agora os valores de hora são armazenado no banco corretamente.

Ao final do período de 2023.2 os 3 modelos - Cor, Inmet e Soundings estão sendo armazenados no banco de dados corretamente como foi testado no servidor local

Todos essas modificações ao projeto foram adicionadas ao servidor SSH disponibilizado

# Problemas encontrados a ser resolvidos
A aplicação App.js que faz uso dos arquivos mencionados acima foi testado e funciona localmente mas na tentativa de rodar a aplicação no servidor SSH um erro ocorre dizendo que o endereço 3000 que deve ser utilizada já está rodando uma aplicação, segue a imagem do erro: 

![Captura de tela 2023-12-21 093455](https://github.com/MLRG-CEFET-RJ/atmoseer-app/assets/54868278/0c399e7b-93fc-4fd0-8ea3-0e1f4331f128)

Devido a esse erro não foi possível rodar a aplicação no servidor SSH 
