# Estrutura do Projeto pub2427-2023

Este projeto é uma aplicação web destinada a apoiar o processo de avaliação de cursos e disciplinas em instituições de ensino superior. Abaixo está a estrutura de pastas e arquivos do projeto:

- `config.php`: Arquivo de configuração do projeto, contendo definições importantes para a execução da aplicação.

- `controllers/`: Pasta contendo os controladores da aplicação, responsáveis pela lógica de negócio.
  - `criar_instancia.php`: Controlador para criar instâncias.
  - `download_tabela.php`: Controlador para realizar o download de tabelas.
  - `editar_classe.php`: Controlador para editar classes.
  - `encerrar_instancia.php`: Controlador para encerrar instâncias.
  - `envia_questionario.php`: Controlador para enviar questionários.
  - `excluir_arquivo.php`: Controlador para excluir arquivos.
  - `gerar_nova_senha.php`: Controlador para gerar novas senhas.
  - `import.php`: Controlador para importar dados.
  - `iniciar_instancia.php`: Controlador para iniciar instâncias.
  - `login.php`: Controlador para realizar login.
  - `logout.php`: Controlador para realizar logout.
  - `mudar_instancia.php`: Controlador para mudar instâncias.
  - `questionario_padrao.php`: Controlador para gerenciar questionários padrão.
  - `redireciona_questionario.php`: Controlador para redirecionar questionários.
  - `salvar_plano.php`: Controlador para salvar planos.

- `css/`: Pasta contendo os arquivos de estilo da aplicação.
  - `styles.css`: Arquivo de estilo principal.

- `files/`: Pasta destinada a armazenar arquivos utilizados ou gerados pela aplicação.
  - `Questionário_laboratório.csv`: Exemplo de arquivo de questionário.

- `images/`: Pasta destinada a armazenar imagens utilizadas na aplicação.

- `index.php`: Página inicial da aplicação.

- `phpmailer/`: Pasta contendo a biblioteca PHPMailer, utilizada para o envio de e-mails.
  - `.editorconfig`, `COMMITMENT`, `composer.json`, ...: Arquivos de configuração e documentação da biblioteca.

- `pub2427.sql`: Arquivo contendo o dump do banco de dados utilizado pela aplicação.

- `README.md`: Arquivo de documentação do projeto, contendo informações gerais sobre a aplicação.

- `tinymce/`: Pasta contendo a biblioteca TinyMCE, utilizada para edição de texto rico.
  - `langs/README.md`: Documentação específica para traduções.
  - `plugins/help/js/i18n/keynav/pt_BR.js`: Arquivo de internacionalização para navegação por teclado em português do Brasil.
  - `plugins/help/js/i18n/keynav/pt_PT.js`: Arquivo de internacionalização para navegação por teclado em português de Portugal.

- `views/`: Pasta contendo as visões da aplicação, responsáveis pela apresentação da interface ao usuário.
  - `nova_senha.php`: Visão para criação de nova senha.

Este projeto é totalmente open source e está disponível no GitHub para acesso ao código-fonte, relatar problemas ou contribuir com melhorias.