## Instalando Angular CLI

* Para instalarmos Angular em nosso Computador devemos ter o _NPM_ instalado no Computador.

Utilizamos o Angular CLI para criar Projetos,Gerar Aplicações e Bibliotecas e várias tarefas de desenvolvimento

Para instalar utilizamos o seguinte comando para instalar o Angular CLI no Computador:

```shell
> sudo npm install -g @angular/cli@7.1.4
```

Devemos sempre verificar a versão do Angular CLI que queremos instalar, vai fazer toda a diferença

Instalei a versão do Angular CLI `7.1.4` mas quero atualizar para uma versão mais atual, para isso entro no Projeto Angular Criado e uso o seguinte comando:

```shell
> ng update --all
```

Dessa forma você vai ter o Projeto e suas Dependencias na ultima versão disponível


### Iniciando um Workspace

Um Workspace é onde iremos trabalhar, onde construimos um Workspace a partir de um Template Básico, que muda dependendo da Versão do Angular

Para criarmos um Template do Angular para Trabalhar primeiro devemos definir qual será o Diretório que iremos trabalhar, é aconselhado que seja criado um Repositório GIT antes, onde iremos acessar esse Repositório pelo terminal e dentro dele usar o seguinte comando:

```shell
> ng new nome-projeto
```

**nome_projeto** é o nome do projeto que você deseja construir

Esse comando vai perguntar o que vc deseja que seu Projeto seja construido em duas perguntas, que tipo de rotas e o estilo de arquivo 


### Entendendo um Workspace

Um Workspace possui uma estrutura esqueleto para desenvolvimento no Angular, onde:
 * O primeiro Diretório é o nome do Projeto
 * Dentro do Diretório do Projeto existe um Diretório chamado `src/` onde ficam todos os arquivos fontes do Projeto

Dentro do Workspace existem Arquivos de Configuração que já vem com uma estrutura base para uso, mas podem se ampliados:

Nome do Arquivo|Propósito
|---|---|
_.editorconfig_| Configurações para o Editor de Texto ou IDE que estiver sendo usada
_.gitignore_| Arquivo onde podemos dizer quais arquivos podem ser ignorados pelo git
_README.md_| Documentação Introdutoria para o root do Aplicativo
_.angular-cli.json_|É o arquivo com as configurações do Projeto, onde podemos configurar como vai ser construido, iniciado e colocar ferramentas de Testes
_package.json_| Onde ficam todas as Dependências do Projeto, ou seja, todos os programas que baixamos com **NPM** ficam configurados aqui
_package-lock.json_| Apresenta as informações e versões dos Programas instalados pelo **NPM**
_tsconfig.json_| Arquivo para editores de código e servidores Typescript onde esse arquivo auxiliar na experiência de desenvolvimento usando essa Linguagem
_tsconfig.base.json_|Configuração Básica da Linguagem Typescript no Projeto, todas as outras configurações da Linguagem são herdados desse Arquivo
_tslint.json_|Configuração do TSLint para os Projetos no Workspace, TSLint é para poder instalar programas para melhorar o Typescript
_karma.conf.js_| Arquivo de Configuração do Karma, que é o Programa de Teste do Angular


Agora existem dois Diretório dentro do Workspace, que são:

Nome do Diretório|Propósito
|---|---|
_src/_| Diretório onde se encontra todos os Códigos Fontes do Projeto
*node_modules/*| Onde ficam guardados todos os pacotes baixados via NPM para o Projeto, sendo um Diretório bem extenso com tudo que precisa dos Pacotes

### Arquivos e Diretórios no Código Fonte

Dentro do Diretório `src/` quando criamos um Projeto pelo Template, ele coloca uma Estrutura de Diretórios para organizar e auxiliar o Desenvolvedor na hora de Trabalhar:

Nome do Diretório|Propósito
|---|---|
_app/_ | Contém os Arquivos de Todos os Componentes da sua Aplicação e além disso ficam os dados da Aplicação
_assets/_| Contém as Imagens e Arquivos que serão utilizados pela Aplicação
_enviroments_| Contém a configuração das Builds para o que chamamos de `enviroments` onde podemos dizer para onde o nosso Programa vai ser construido e depois lançado para as pessoas

Além dos Diretórios, existem os arquivos dentro do `src/` que são:

Nome do Arquivo|Propósito
_favicon.ico_| Este será o ícone da Aplicação
_index.html_| Este é o Principal arquivo HTML do Projeto, que será a Primeira Página que as Pessoas irão ver do Projeto
_main.ts_| Este é o Arquivo que conecta os arquivos e vai iniciar o Projeto para rodar na Web
_polyfills.ts_| Auxilia com funcionalidades para rodar em Navegadores como Chrome(Auxilio para o Browser)
_styles.css_| É o Arquivo onde podemos colocar códigos em CSS para o Aplicativo todo, chamado de Estilos Globais
_test.ts_| É o arquivo que criamos os Testes Unitários, com algumas especificações do Angular para os Testes, normalmente não precisa editar esse Arquivo
_tsconfig.app.json_| É um arquivo com uma configuração específica do Typescript, inclui também um Template do Typescript e do Angular
_tsconfig.spec.json_| São as Configurações do Typescript para os Testes

### Arquivos de Testes

Existe alguns arquivos e dretórios que sevem para Teste, como:
* _e2e/app.e2e-spec.ts_ 
* _e2e/app.po.ts_
* _e2e/tsconfig.e2e.json_
* _protactor.conf.js_

Esses Arquivos são para fazer Testes para o Projeto

### Estrutura Inicial do app/

O Diretório onde vão os nossos Componentes(que são as Telas do Projeto) pode ser dividido em vários Diretórios Internos, onde cada Diretório pode ser uma página

No inicio, o app do exemplo somente possui um Componente e todas as suas informações, onde esses arquivos são:

Nome do Arquivo|Tipo de Arquivo|Propósito
|---|---|---|
_app/app.component.css_|CSS|Se coloca todas as Estruturas CSS desse Componente em específico
_app/app.component.html_|HTML|Se coloca as tags HTML desse componente em específico
_app/app.component.spec.ts_|Teste Unitário| Definimos o Teste Unitário da Página nesse Arquivo
_app/app.component.ts_|Typescript| Esse é o arquivo onde definimos toda a Lógica que o nosso Programa deve fazer, como Funções e Variáveis
_app/app.module.ts_| Módulo de Inicialização|Este é o arquivo onde iremos chamar os Componentes, onde iremos importar eles para serem iniciados junto com o Projeto, este é o arquivo que diz para o Angular como conectar a aplicação, onde todos os componentes devem ser declarados aqui

### Visão Estrutural dos Arquivos Importantes

<img src="images/angular/Estrutura%20Basica%20angular.png">
    
