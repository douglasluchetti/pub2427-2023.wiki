Desenvolvimento de uma aplicação web para apoio ao processo de avaliação de curso e disciplinas em instituições de ensino superior

## Resumo

A avaliação dos processos de ensino e aprendizagem, que normalmente incluem o levantamento de opinião dos estudantes e professores sobre as atividades pedagógicas, constitui um insumo importante para a coordenação promover a melhoria contínua dos cursos. Normalmente, essas opiniões são levantadas com questionários auto aplicados, cujos resultados são posteriormente analisados e utilizados para discussão e sugestões de melhoria nos cursos. A aplicação dos questionários entre os professores e, principalmente, entre os estudantes impõe algumas dificuldades práticas, que podem ser superadas com a utilização de questionários eletrônicos. Além das pesquisas com estudantes e professores, a coordenação precisa de um ambiente para registro das discussões havidas em cada semestre, que serão traduzidas em planos de melhoria do curso e suas disciplinas. O objetivo deste projeto consiste em desenvolver uma aplicação web para: i) administrar a aplicação de questionários eletrônicos de avaliação de curso e disciplinas, ii) registrar planos de ação e seus desdobramentos. O projeto requer do bolsista competências para o desenvolvimento de aplicações acessíveis pela internet (aplicação web), gerenciamento de bancos de dados em servidor, autenticação de usuários, entre outras funcionalidades. O resultado esperado é uma aplicação e sua documentação, em nível de maturidade que permita sua implantação em um ambiente real de uma instituição de ensino superior com múltiplos cursos, cada curso com sua coordenação, e alunos matriculados nos diferentes períodos e disciplinas.

## Objetivos

O objetivo deste projeto consiste em desenvolver uma aplicação para:

i) administrar a aplicação de questionários eletrônicos de avaliação de cursos e disciplinas, 

ii) registrar planos de ação e seus desdobramentos.

## Organização e disposição de arquivos:

A estrutura de pastas e arquivos do projeto:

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

- `views/`: Pasta contendo as visões da aplicação, responsáveis pela apresentação da interface ao usuário.
  - `index_aluno.php`: Visão para a página inicial ou dashboard dos alunos, exibindo informações relevantes após o login, como questionários disponíveis ou resultados de avaliações anteriores.
  - `index_master.php`: Visão para administradores ou professores, oferecendo uma visão geral da aplicação com funcionalidades adicionais, como a criação de novas instâncias de avaliação ou a visualização de respostas agregadas.
  - `nova_instancia_2.php` e `nova_instancia_3.php`: Visões para um processo passo a passo de criação de nova instância de avaliação, com formulários para inserir informações específicas sobre a avaliação, como turma, código da disciplina e nome da disciplina.
  - `nova_senha.php`: Visão para redefinição de senha, contendo um formulário para os usuários inserirem seu número de matrícula ou e-mail para receber instruções de redefinição de senha.
  - `plano_de_acao.php`: Visão para criação ou edição de planos de ação baseados nas respostas dos questionários, incluindo um editor de texto rico para entrada formatada de texto.
  - `questionario.php`: Visão para apresentação de questionários aos usuários, contendo a lógica para exibir perguntas e coletar respostas.
  - `visualizar_questionario.php`: Visão para visualização de questionários preenchidos, usada por administradores ou professores para revisar as respostas dos alunos.
  - `volume_respostas.php`: Visão para visualização do volume ou distribuição das respostas dos questionários, oferecendo insights sobre as opiniões dos alunos em relação a diferentes aspectos dos cursos ou disciplinas avaliadas.

- `css/`: Pasta contendo os arquivos de estilo da aplicação.
  - `styles.css`: Arquivo de estilo principal.

- `files/`: Pasta destinada a armazenar arquivos utilizados ou gerados pela aplicação.
  - `Questionário_laboratório.csv`: Exemplo de arquivo de questionário.

- `images/`: Pasta destinada a armazenar imagens utilizadas na aplicação.

- `index.php`: Página inicial da aplicação.

- `phpmailer/`: Pasta contendo a biblioteca PHPMailer, utilizada para o envio de e-mails.

- `tinymce/`: Pasta contendo a biblioteca TinyMCE, utilizada para edição de texto.

- `pub2427.sql`: Arquivo contendo o dump do banco de dados utilizado pela aplicação.

- `README.md`: Arquivo de documentação do projeto, contendo informações gerais sobre a aplicação.

