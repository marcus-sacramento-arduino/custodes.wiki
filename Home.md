# Parecer Técnico - Normalização de compilação da aplicação SS Vida


<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Parecer Técnico - Normalização de compilação da aplicação SS Vida](#parecer-tcnico-normalizao-de-compilao-da-aplicao-ss-vida)
	- [Contextualização](#contextualizao)
	- [Cenário Atual de Construção da aplicação](#cenrio-atual-de-construo-da-aplicao)
	- [Proposta de Normalização](#proposta-de-normalizao)
	- [Falhas Encontradas](#falhas-encontradas)
		- [Falhas de construção](#falhas-de-construo)
		- [Falhas de Segurança](#falhas-de-segurana)
	- [Propostas de Solução](#propostas-de-soluo)
	- [Atividades do refactoring](#atividades-do-refactoring)
- [Avaliação inicial para Melhoria](#avaliao-inicial-para-melhoria)
	- [Substituição dos Pacotes JavaScript](#substituio-dos-pacotes-javascript)
		- [Análise de artefatos de código](#anlise-de-artefatos-de-cdigo)
		- [Levantamento de incompatibilidade](#levantamento-de-incompatibilidade)
		- [Alteração do Build para construção](#alterao-do-build-para-construo)
		- [Substituição dos pacotes JavaScript](#substituio-dos-pacotes-javascript)
		- [Resultado da Substituição](#resultado-da-substituio)

<!-- /TOC -->

<h2>Históricos de Versão</h2>

|    Data    | Descrição                                                                                |             Autor             |          Revisor           |
|:----------:| ---------------------------------------------------------------------------------------- |:-----------------------------:|:--------------------------:|
| 31/08/2017 | Definição de Escopo, Visão Geral de Aquitetura e Montagem do Ambiente de Desenvolvimento | Marcus Sacramento, Ryan Thuin | Ryan Thuin, Marcito Campos |
| 19/09/2017 | Análise de Testes de intrusão na aplicação                                               |       Marcus Sacramento       | Ryan Thuin, Marcito Campos |

<div class="page-break" />

## Contextualização

Diante do cenário da retomada do projeto SS VIDA, bem como das definições da equipe de Arquitetura corportativa e ALM que definem que a aplicação deve ser adequar a construção automatizada, se fez necessário uma avaliação aprofundada da aplicação para avaliar a saúde do sistema e a viabilidade de atendimento aos requisitos de ALM bem como analisar o esforço necessário para evolução do legado.

## Cenário Atual de Construção da aplicação

A aplicação **rss-vida** possui arquitetura server-side baseada em serviços **Java**(1.7) e client-side baseada em **Angular**(1.6.2), sendo que sua construção utiliza **Maven Profiles** para o back-end **Java** e **Gulp** para o front-end **Angular**.

O método de construção atual do front-end é realizado através do profile maven onde é construído juntamente do back-end em formato **_.ear_** para deploy em servidores **WebSphere**. Para essa construção, no subprojeto **rss-web** são acionados dois plugins maven, um para instalação da aplicação **NodeJS** e outro para execução das tarefas de construção do front-end.
Com esse método e configuração a cada construção se realiza o download da aplicação **NodeJS**(.exe) e instalação dos pacotes **NPM**. Os diretórios de pacotes de dependência da aplicação estão definidos pelo arquivo **.bowerrc** apontando para o diretório `src/main/webapp/vendor/`. A partir da execução do comando `mvn clean package` a aplicação é construída, tendo seu **_.ear_** gerado com o back-end e front-end no mesmo arquivo.

> Plugin lifecycle-mapping de Instalação do Node & NPM(bower+gulp):

``` xml
<plugin>
   <groupId>org.eclipse.m2e</groupId>
   <artifactId>lifecycle-mapping</artifactId>
   <version>1.0.0</version>
   <configuration>
      <lifecycleMappingMetadata>
         <pluginExecutions>
            <pluginExecution>
               <pluginExecutionFilter>
                  <groupId>com.github.eirslett</groupId>
                  <artifactId>front-end-maven-plugin</artifactId>
                  <versionRange>[0.0.26,)</versionRange>
                  <goals>
                     <goal>install-node-and-npm</goal>
                     <goal>npm</goal>
                     <goal>bower</goal>
                     <goal>gulp</goal>
                  </goals>
               </pluginExecutionFilter>
               <action>
                  <execute>
                     <runOnIncremental>false</runOnIncremental>
                  </execute>
               </action>
            </pluginExecution>
         </pluginExecutions>
      </lifecycleMappingMetadata>
   </configuration>
</plugin>

```

> Plugin front-end-maven-plugin para execução de tarefas NPM(bower install & gulp deploy)

``` xml
<plugin>
   <groupId>com.github.eirslett</groupId>
   <artifactId>front-end-maven-plugin</artifactId>
   <version>1.3</version>
   <configuration>
      <npmVersion>2.14.15</npmVersion>
      <nodeVersion>v4.2.2</nodeVersion>
      <npmDownloadRoot>http://nexus.caixaseguros.intranet/nexus/content/groups/npm-all/npm/-/</npmDownloadRoot>
      <nodeDownloadRoot>http://nexus.caixaseguros.intranet/node/dist/</nodeDownloadRoot>
      <!-- <npmDownloadRoot>https://registry.npmjs.org/npm/-/</npmDownloadRoot> -->
      <!-- <nodeDownloadRoot>https://nodejs.org/dist/</nodeDownloadRoot> -->
      <npmInheritsProxyConfigFromMaven>true</npmInheritsProxyConfigFromMaven>
      <environmentVariables>
         <RSS_INCLUDE_DOCS>${rss.include.docs}</RSS_INCLUDE_DOCS>
      </environmentVariables>
   </configuration>
   <executions>
      <execution>
         <id>node install</id>
         <goals>
            <goal>install-node-and-npm</goal>
         </goals>
         <phase>process-resources</phase>
      </execution>
      <execution>
         <id>npm install node-gyp</id>
         <goals>
            <goal>npm</goal>
         </goals>
         <phase>process-resources</phase>
         <configuration>
            <arguments>install node-gyp</arguments>
         </configuration>
      </execution>
      <execution>
         <id>npm install npm</id>
         <goals>
            <goal>npm</goal>
         </goals>
         <phase>process-resources</phase>
         <configuration>
            <arguments>install</arguments>
         </configuration>
      </execution>
      <execution>
         <id>gulp build</id>
         <goals>
            <goal>gulp</goal>
         </goals>
         <phase>process-resources</phase>
         <configuration>
            <arguments>deploy</arguments>
         </configuration>
      </execution>
   </executions>
</plugin>

```


> Arquivo .bowerrc definindo onde se encontram as bibliotecas utilizadas pelo bower

``` json
{
  "directory": "src/main/webapp/vendor/"
}
```

<div class="page-break" />

## Proposta de Normalização

Com a diretriz para construção e publicação da aplicação via ferramenta de Integração Contínua **UrbanCode**, se faz necessário alterar a construção da aplicação para que não hajam conflitos de dependências e instalação de aplicações externas, mantendo a padronização definida pela equipe de Arquitetura e ALM e realizando a construção de maneira padronizada e automatiza em qualquer ambiente ou IDE.
Assim a forma de construção da aplicação deve eliminar o download e instalação da aplicação NodeJS a cada nova construção e passar a utilizar a aplicação NodeJS já existente no ambiente do UrbanCode, bem como deve realizar a atualização dos pacotes NPM e bower, automaticamente conforme padrão de mercado.


## Falhas Encontradas

Ao realizar a construção da aplicação, utilizando comandos e parâmetros que aderem as diretrizes da equipe de Arquitetura e ALM foram encontrados conflitos devido as alterações realizadas para permitir a construção sem a atualização de dependências.

### Falhas de construção

- A aplicação back-end possui gestão de dependências Java sendo executada de maneira inadequada, pois está sobreeescrevendo a cada publicação a versão anterior no repositório de binários.

> O subprojeto rss-rs possui em suas depedências a dependência a outro subprojeto que não possui versão release publicada:

``` xml
<!-- Dependências Caixa Seguradora -->
<dependency>
   <groupId>br.com.caixaseguros</groupId>
   <artifactId>rss-servico</artifactId>
   <version>1.0.0-SNAPSHOT</version>
</dependency>
```

- A aplicação front-end possui conflitos de dependências com a tercnologia definida para o projeto.
	- Existem dependências que precisam da versão _~1.3.0, =1.3.20_ do **angular**, sendo que a versão definida para o angular no projeto(arquivo bower.json) é a **_1.6.2_**, além de outros conflitos. Exemplo: _ngFx, angular, angular-animate, gsap angular-animate, gsap_
		- Foi encontrado na documentação do projeto que a versão do angular utilizada seria a **_1.5.0_**. conforme verificado no arquivo da plicação compilada `src/main/webapp/vendor/.bowerrc` a versão utilizada na compilação corresponde a do documento, ou seja **_1.5.0_**;
	- A compilação realizada pelo plugin **_front-end-maven-plugin_** não realiza o comando `bower install`, que atualiza as dependências do projeto. Com isso a cada nova construção as dependências utilizadas na aplicação não são atualizadas e, caso o desenvolvimento da aplicação necessite de novos componentes, existirá a necessidade de execução desse comando que falhará ao tentar instalar as dependências conflitantes, como por exemplo, o angular **_1.6.2, 1.5.0, 1.3.0_** e outros conflitos conforme listado abaixo, impedindo a cosntrução a da aplicação.

> Listagem das dependências onde é possível observar subdependências que geram conflitos com as versões requiridas para a aplicação. Atenção aos pacotes ngFx, angular, angular-animate, gsap angular-animate e gsap que que conflituam desde a versão 1.3.0 do Angular.

``` bash

+-- rss-web#0.0.0
    |-- (dependencies)
        +-- angular#1.6.6 (^1.6.2) (truncated) (conflicts with ~1.3.0, =1.3.20)
        +-- angular-animate#1.6.6 (^1.6.2) (truncated) (conflicts with ~1.3.0)
        +-- angular-auto-validate#1.19.6 (~1.19.6)
            |-- (dependencies)
                +-- angular#1.6.6 (>=1.2.12) (truncated) (conflicts with ~1.3.0, =1.3.20)
            |-- (devDependencies)
                +-- angular-mocks#1.6.6 (>=1.2.12) (truncated)
                +-- bootstrap#3.3.7 (>=3.1.1)
                    |-- (dependencies)
                        +-- jquery#3.2.1 (=1.9.1 - =3) (truncated)
                +-- jQuery#3.2.1 (>=1.11.1)
        +-- angular-block-ui#0.2.2 (~0.2.2)
            |-- (dependencies)
                +-- angular#1.6.6 (~1) (truncated) (conflicts with ~1.3.0, =1.3.20)
            |-- (devDependencies)
                +-- angular-animate#1.6.6 (~1)
                    |-- (dependencies)
                        +-- angular#1.6.6 (=1.6.6) (truncated)
                +-- angular-inform#0.0.18 (~0.0.8)
                    |-- (dependencies)
                        +-- angular#1.2.32 (~1.2.16) (truncated)
                    |-- (devDependencies)
                        +-- angular-animate#1.2.32 (~1.2.26)
                            |-- (dependencies)
                                +-- angular#1.2.32 (=1.2.32) (truncated)
                        +-- angular-mocks#1.2.32 (~1.2.26)
                            |-- (dependencies)
                                +-- angular#1.2.32 (=1.2.32) (truncated)
                        +-- angular-route#1.2.32 (~1.2.26)
                            |-- (dependencies)
                                +-- angular#1.2.32 (=1.2.32) (truncated)
                        +-- bootstrap-css#3.1.1 (~3.1.1)
                        +-- jquery#1.12.4 (=1.*) (truncated)
                        +-- modernizr#2.8.3 (~2.8.3)
                        +-- respond#1.4.2 (~1.4.2) (truncated)
                        +-- showdown#0.3.4 (~0.3.1) (truncated)
                +-- angular-markdown-text#0.0.2 (~0.0.2)
                    |-- (dependencies)
                        +-- angular#1.2.32 (~1.2.26) (truncated)
                        +-- showdown#0.3.4 (~0.3.1) (truncated)
                    |-- (devDependencies)
                        +-- angular-mocks#1.2.32 (~1.2.26) (truncated)
                        +-- angular-route#1.2.32 (~1.2.26) (truncated)
                        +-- angular-sanitize#1.2.32 (~1.2.26)
                            |-- (dependencies)
                                +-- angular#1.2.32 (=1.2.32) (truncated)
                        +-- bootstrap#3.2.0 (~3.2.0) (truncated)
                        +-- html5shiv#3.7.3 (~3.7.2) (truncated)
                        +-- jquery#1.12.4 (=1.*) (truncated)
                        +-- marked#0.3.6 (~0.3.2)
                        +-- respond#1.4.2 (~1.4.2) (truncated)
                +-- angular-mocks#1.6.6 (~1) (truncated)
                +-- angular-resource#1.6.6 (~1)
                    |-- (dependencies)
                        +-- angular#1.6.6 (=1.6.6) (truncated)
                +-- angular-response-lag#0.0.1 (~0.0.1)
                    |-- (dependencies)
                        +-- angular#1.2.32 (~1.2.23)
                +-- angular-route#1.6.6 (~1)
                    |-- (dependencies)
                        +-- angular#1.6.6 (=1.6.6) (truncated)
                +-- angular-sanitize#1.6.6 (~1)
                    |-- (dependencies)
                        +-- angular#1.6.6 (=1.6.6) (truncated)
                +-- animate.css#3.2.6 (~3.2.0)
                +-- bootstrap#3.2.0 (~3.2.0)
                    |-- (dependencies)
                        +-- jquery#3.2.1 (>= =1.9.0) (truncated)
                +-- html5shiv#3.7.3 (~3.7.2)
                +-- jquery#1.12.4 (=1.*)
                +-- respond#1.4.2 (~1.4.2)
                +-- showdown#0.3.4 (~0.3.1)
        +-- angular-bootstrap#2.5.0 (^2.5.0)
            |-- (dependencies)
                +-- angular#1.6.6 (>=1.4.0) (truncated) (conflicts with ~1.3.0, =1.3.20)
        +-- angular-cookies#1.6.6 (^1.6.2) (truncated)
        +-- angular-i18n#1.6.6 (^1.6.2)
        +-- angular-input-masks#2.6.0 (^2.5.0)
            |-- (dependencies)
                +-- angular#1.6.6 (^1.3.16) (truncated) (conflicts with ~1.3.0, =1.3.20)
        +-- angular-jwt#0.1.9 (^0.1.9)
            |-- (dependencies)
                +-- angular#1.6.6 (*) (conflicts with ~1.3.0, =1.3.20)
            |-- (devDependencies)
                +-- angular-mocks#1.6.6 (^1.6)
                    |-- (dependencies)
                        +-- angular#1.6.6 (=1.6.6) (truncated)
                +-- angular-scenario#1.6.6 (~1.6)
                    |-- (dependencies)
                        +-- angular#1.6.6 (=1.6.6) (truncated)
        +-- angular-mocks#1.6.6 (^1.6.2) (truncated)
        +-- angular-resource#1.6.6 (^1.6.2) (truncated)
        +-- angular-route#1.6.6 (^1.6.2) (truncated)
        +-- angular-translate#2.15.2 (^2.15.1)
            |-- (dependencies)
                +-- angular#1.6.6 (>=1.2.26 <1.7) (truncated) (conflicts with ~1.3.0, =1.3.20)
        +-- angular-translate-loader-partial#2.15.2 (^2.15.1)
            |-- (dependencies)
                +-- angular-translate#2.15.2 (~2.15.2) (truncated)
        +-- angular-translate-storage-cookie#2.15.2 (^2.15.1)
            |-- (dependencies)
                +-- angular-cookies#1.6.6 (>=1.2.26 <1.7)
                    |-- (dependencies)
                        +-- angular#1.6.6 (=1.6.6) (truncated) (conflicts with ~1.3.0, =1.3.20)
                +-- angular-translate#2.15.2 (~2.15.2) (truncated)
        +-- angular-ui-mask#1.8.7 (^1.8.7)
            |-- (dependencies)
                +-- angular#1.6.6 (>= =1.3.6) (truncated) (conflicts with ~1.3.0, =1.3.20)
            |-- (devDependencies)
                +-- angular-mocks#1.6.6 (>=1.3.6) (truncated)
        +-- angular-ui-router#0.4.2 (^0.4.2)
            |-- (dependencies)
                +-- angular#1.6.6 (^1.0.8) (truncated) (conflicts with ~1.3.0, =1.3.20)
        +-- bootstrap#3.3.7 (^3.3.7) (truncated)
        +-- font-awesome#4.7.0 (^4.7.0)
        +-- gsap#1.20.2 (^1.19.1) (conflicts with ~1.11.6)
        +-- html5shiv#3.7.3 (^3.7.3) (truncated)
        +-- jquery#3.2.1 (^3.1.1)
        +-- moment#2.17.1 (~2.17.1)
        +-- moment-timezone#0.5.13 (~0.5.11)
            |-- (dependencies)
                +-- moment#2.17.1 (>= =2.9.0)
        +-- ngFx#1.1.0 (^1.1.0)
            |-- (dependencies)
                +-- angular#1.3.20 (~1.3.0) (conflicts with >=1.4.0, ^1.6.2, =1.6.6)
                +-- angular-animate#1.3.20 (~1.3.0) (conflicts with ^1.6.2)
                    |-- (dependencies)
                        +-- angular#1.3.20 (=1.3.20) (truncated) (conflicts with >=1.4.0, ^1.6.2, =1.6.6)
                +-- gsap#1.11.8 (~1.11.6) (conflicts with ^1.19.1)
            |-- (devDependencies)
                +-- angular-bootstrap#0.11.2 (~0.11.0)
                    |-- (dependencies)
                        +-- angular#1.6.6 (>=1) (truncated)
                +-- angular-mocks#1.3.20 (~1.3.0)
                    |-- (dependencies)
                        +-- angular#1.3.20 (=1.3.20) (truncated)
                +-- angular-route#1.3.20 (~1.3.14)
                    |-- (dependencies)
                        +-- angular#1.3.20 (=1.3.20) (truncated)
                +-- angular-ui-router#0.2.18 (~0.2.10)
                    |-- (dependencies)
                        +-- angular#1.6.6 (^1.0.8) (truncated)
        +-- picklist#latest
        +-- remarkable-bootstrap-notify#3.1.3 (~3.1.3)
            |-- (dependencies)
                +-- bootstrap#3.3.7 (>=2.0.0) (truncated)
                +-- jquery#3.2.1 (>=1.10.2) (truncated)
        +-- respond#1.4.2 (^1.4.2) (truncated)
        +-- smartmenus#1.0.1 (~1.0.1)
            |-- (dependencies)
                +-- jquery#3.2.1 (>=1.4.4) (truncated)
        +-- underscore#1.8.3 (~1.8.3)

info: Packages with circular dependencies: []
info: Conflicting packages: [angular, angular-animate, gsap]

```

<div class="page-break" />

### Falhas de Segurança

- A aplicação passou por testes de intrusão realizados pela **iBLISS – Business Logic & Information Security Specialists** onde foram levantadas as seguintes vulnerabilidades:

| Categoria     | Criticidade | Vulnerabilidade                                                          | Risco                                                                                                                                                                                                                                                                                                                                                                                                                                | Solução                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------- | ----------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Autenticação  | Crítico     | A aplicação não utiliza um protocolo seguro para autenticação do usuário | A aplicação trafega informações sensíveis sem a utilização de um canal de comunicação seguro. Sem a utilização do HTTPS para esse tipo de comunicação, informações sensíveis trafegam em texto puro, possibilitando que as mesmas sejam capturadas e visualizadas no meio do caminho entre o cliente e o servidor.                                                                                                                   | Adotar um mecanismo de criptografia do canal de comunicação, utilizando o protocolo TLS v1.1 ou superior. Importante notar que os protocolos anteriores ao TLS v1.1 possuem falhas de segurança que impactam na efetiva proteção dos dados trafegados                                                                                                                                                       |
| Autenticação  | Alto        | Aplicação acessível via HTTP                                             | A aplicação está com o HTTPS habilitado, porém ainda permite o uso do HTTP quando o cliente faz uma requisição explícita usando esse protocolo. Essa situação torna a comunicação entre o cliente e o servidor insegura forçando o tráfego das informações em texto claro                                                                                                                                                           | Em páginas e aplicações em que trafeguem informações sensíveis deve-se desabilitar o uso do HTTP sem criptografia. Mesmo que o cliente force uma comunicação desse tipo a aplicação deve redirecionar para um canal de comunicação seguro com HTTPS.                                                                                                                                                       |
| Configurações | Alto        | HTML5 (CORS) compartilhamento de recursos                                | Controles de políticas de compartilhamento de saber se e como o conteúdo em execução em outros domínios podem realizar interação bidirecional com o domínio que publica a política. A política pode aplicar controles de acesso por pedido com base na URL e outras características do pedido. Se outro domínio é permitido pela política, então esse domínio pode potencialmente atacar os usuários do aplicativo.                  | Deve-se permitir apenas domínios confiáveis e que serão utilizados para que possam ser especificados no cabeçalho Access-Control-Allow-Origin. Não é recomendável a,utilização do caractere * que indica a permissão de um domínio sem checagem                                                                                                                                                           |
| Sessão        | Médio       | Conexões simultâneas                                                     | Foi notado que a aplicação permite a abertura de duas ou mais sessões utilizando a mesma credencial partindo de computadores distintos simultaneamente. Essa situação fere o princípio do não-repúdio e dificulta a rastreabilidade das ações maliciosas no sistema, na situação de dois usuários autenticarem na aplicação com a mesma credencial e um deles realizar alguma ação maliciosa no sistema                            | Deve-se inserir uma,tabela de controle de sessão que impeça a abertura de uma segunda sessão com a mesma credencial. Em adição, devem-se registrar as informações da conexão como IP origem e User-agent  de forma que essas informações possam ser utilizadas para rastrear o usuário que venha a realizar alguma ação maliciosa. Esta recomendação deve estar em conformidade com o item  Roubo de Sessão |
| Sessão        | Médio       | Cookie - Ausência do atributo HTTP Only                                  | Faz com que os,cookies sejam enviados apenas para requisições HTML                                                                                                                                                                                                                                                                                                                                                                   | Adicionar o,atributo HTTP Only durante a atribuição do cookie de sessão                                                                                                                                                                                                                                                                                                                                      |
| Informações   | Médio       | Mensagem de erro inadequada                                              | Na tentativa da aplicação processar uma requisição não esperada, a mesma apresentou uma tela,com a depuração da exceção ocorrida, devido à falha no processo. Com efeito as informações exibidas ajudam o usuário malicioso a identificar detalhes da aplicação, trechos de código, bibliotecas utilizadas entre outras falhas na aplicação | Devem-se tratar,todas as exceções, de modo a exibir uma mensagem de erro padrão ou,redirecionar o usuário para a tela de autenticação. Tratamento de erro usando,web. config mode = "On" irá habilitar erros personalizados para,todo o escopo da aplicação. mode = "RemoteOn" irá mostrar erros,personalizados apenas para os usuários remotos da aplicação da Web.                                         |
| Configurações | Baixo       | Informações sensíveis abertas na Web.    | Através do banner é possível obter informações sobre o sistema operacional e o servidor web instalado no servidor.                                                                                                                                                 |                                                                                                                                                                                                                                                                                                                                                                                                              |
| Sessão        | Baixo       | A aplicação suscetível a Clickjacking                               | A aplicação está,vulnerável a ataques de Clickjacking permitindo a um atacante criar múltiplas,camadas em um botão, link ou página fazendo com que os usuários sejam redirecionados para uma página maliciosa                                                                                                                                                                                                                        | Ativar o cabeçalho,X-Frame-Options no servidor web                                                                                                                                                                                                                                                                                                                                                           |

<div class="page-break" />

## Propostas de Solução

A partir das falhas encontradas chega-se a conclusão de que a estrutura de construção do front-end não permite que a automação via ferramenta de integração contínua **UrbanCode** seja possível, pois atualmente houveram alterações e criação de mecanismos que realizam a construção da aplicação em desacordo com os processos definidos pela equipe de Arquitetura e ALM, como por exemplo, <u>cópia de diretórios com dependências defasadas e conflitante para dentro do projeto, falhas na compilação padrão e impossibilidade de evolução e manutenção de funcionalidades da aplicação</u>.

Outro ponto a ser considerado é que para as manutenções necessárias na aplicação, tanto para evolução e coreção de erros não será possível alterar os componentes existentes, congelando as tecnologias utilizadas no projeto e trazendo risccos quanto a performance e usabilidade da aplciação, tornando honeroso qualquer pequeno ajuste em desenvolvimento.

Como resposta aos problemas encontrados seguem proposições:

| Proposta | Descrição                                                                                                                                                                                                                                                                                                                                          | Esforço                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Riscos                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|:--------:| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|    A     | Realizar o refactoring do front-end para permitir que o build seja automatizado conforme padrões de mercado. <ul> <li> **Ganho**: Produtividade nas novas entregas a partir do refactoring com garantia de qualidade da entrega. Automação de entrega.</li><li> **Ponto de atenção**: Esforço para realização de ajustes na aplicação </li>  </ul> | <ul><li>Refatoração das funcionalidades a partir da adequação das bibliotecas em conflito;</li><li>Reestruturação da compilação para construção e publicação automatizado;</li><li>Execução de testes exploratórios e testes regressivos para garantir a estabilidade das funcionalidades já entregues;</li><li>Correções dos bugs referentes aos testes realizados, já existentes ou gerados a partir do refactoring das bibliotecas devido ao conflito de versões;</li></ul>                  | <ul><li>Demora no desenvolvimento devido ao entendimento do front-end para atualização das bibliotecas e desenvolvimento de novas funcionalidades e componentes para adequação as bibliotecas já existentes;</li><li>Falha em funcionalidades já existentes devido a pouca cobertura de testes automatizados;</li></ul>                                                                                                                                                                                                                                                                                    |
|    B     | Alinhar com a equipe de ALM a construção e publicação da aplicação utilizando os padrões já existentes sem alteração no formato atual. <ul> <li> **Ganho**: Automação de entrega. </li><li> **Ponto de atenção**: Gera retrabalho a cada entrega. </li>  </ul>                                                 | <ul><li>Adaptação das ferramentas de ALM para execução da construção conforme o padrão entregue;</li><li>Refatoração das funcionalidades a partir da adequação das bibliotecas em conflito;</li><li>Execução de testes exploratórios e testes regressivos para garantir a estabilidade das funcionalidades já entregues;</li><li>Correções dos bugs referentes aos testes realizados, já existentes ou gerados a partir do refactoring das bibliotecas devido ao conflito de versões;</li></ul> | <ul><li>Demora no desenvolvimento devido ao entendimento do front-end para atualização das bibliotecas e desenvolvimento de novas funcionalidades e componentes para adequação as bibliotecas já existentes;</li><li>Falha em funcionalidades já existentes devido a pouca cobertura de testes automatizados;</li><li>Falha em funcionalidades já existentes devido a pouca cobertura de testes automatizados;</li><li>Dificuldade com os métodos de construção e publicação e proliferação de métodos alternativos de construção por parte dos desenvolvedores;</li></ul>                                 |
|    C     | Não realizar alteração no método de construção da aplicação e manter o método atual.<ul> <li> **Ganho**: Robotização. </li><li>**Ponto de atenção**: Gera retrabalho a cada entrega e replicação de falhas em ambientes. </li>  </ul>                                                                                                                                                  | <ul><li>Execução de testes exploratórios e testes regressivos para garantir a estabilidade das funcionalidades já entregues;</li><li>Correções dos bugs referentes aos testes realizados, já existentes ou gerados a partir do refactoring das bibliotecas devido ao conflito de versões;</li></ul>                                                                                                                                                                                             | <ul><li>Demora no desenvolvimento devido ao entendimento do front-end para atualização das bibliotecas e desenvolvimento de novas funcionalidades e componentes para adequação as bibliotecas já existentes;</li><li>Falha em funcionalidades já existentes devido a pouca cobertura de testes automatizados;</li><li>Dificuldade com os métodos de construção e publicação e proliferação de métodos alternativos de construção por parte dos desenvolvedores;</li><li>Empacotamento manual do projeto pode ocasionar descompasso em versionamento, falha nas entregas e publicação com falhas;</li></ul> |

<div class="page-break" />

Bla bla <sup id="a1">[1](#f1)</sup>

Yadda yadda<a href="#note1" id="note1ref"><sup>1</sup></a>


<!--
 - Documentação: Foram Levantadas as histórias no [repositório oficial do projeto](https://jazz.caixaseguros.intranet:9443/ccm/web/projects/GESIN.RSS) na construção da aplicação:

| Pts de História | Horas estimadas |
|:---------------:|:---------------:|
|    7150 pts     |     834 hrs     |

 - O Levantamento **LOC**(Linhas de código) dos arquivos identificados como sendo codificação do projeto expõe parte do esforço para entendimento da refatoração:

``` bash
Diretório: src/main/webapp/asset/
---------- Result ------------

            Physical :  2117
              Source :  1719
             Comment :  124
 Single-line comment :  57
       Block comment :  67
               Mixed :  6
               Empty :  280
               To Do :  0

Number of files read :  4

------------------------------

Diretório: src/main/webapp/app/
---------- Result ------------

            Physical :  61499
              Source :  51911
             Comment :  2163
 Single-line comment :  719
       Block comment :  1444
               Mixed :  16
               Empty :  7444
               To Do :  33

Number of files read :  1115

------------------------------
```

<div class="page-break" />

## Atividades do refactoring

Conforme pesquisa [Computer Science Department University of Southern California](http://csse.usc.edu/TECHRPTS/2009/usc-csse-2009-515/usc-csse-2009-515.pdf) está sendo considerada a seguinte distribuição de atividades para refactoring:
- **Compreensão das tarefas (_12%_)**: Inclui leitura, compreender os requisitos da tarefa e pedir maior esclarecimento;
- **Isolamento das alterações, Planejamento Técnico (_35%_)**: Envolve localizar e entender os segmentos de código a serem adaptados;
- **Edição de código (_27%_)**: Inclui programação e depuração do código afetado;
- **Testes (_26%_)**: Envolve a realização de testes nos elementos afetados(funcional e não-funcional);

Essas atividades **não incluem modificação de design** que podem ser afetadas pela **substituição das bibliotecas**.

Com base nessa pesquisa e na análise das evidências apresentadas propõe-se:



<!-- Old: ![Planejamento](assets/markdown-img-paste-20170903104636116.png) -->

<!--
![Planejamento](assets/markdown-img-paste-20170904143516974.png)

<span style="color: #d24113; font-family: Babas; font-size: 1em;">ESSES PRAZOS NÃO CONSIDERAM NECESSIDADE DE CORREÇÃO DE BUGS COM REFATORAÇÃO DE CÓDIGO DECORRENTES DAS INTERVENENÇÕES NECESSÁRIA PARA CORREÇÃO DO ATUAL AMBIENTE. CABE RESSALTAR QUE, ESTAS NOVAS INTERVENÇÕES PODEM AUMENTAR O PRAZO EXPONENCIALMENTE.</span>

Caso ocorra o cenário, onde existirá a necessidade de refatoração de código, o seguinte planejamento poderá acontecer, mas sem a determinação de prazos para as iterações de refactoring e ajustes da aplicação, pois não é possível determinar as iterações de desenvolvimento e testes que irão ocorrer para ajuste do front-end:

<!--![Cenário Complexo](assets/markdown-img-paste-20170903105924497.png) -->

<!--
![Cenário Complexo](assets/markdown-img-paste-20170904144336496.png)

<!-- ![Planejamento 2](assets/markdown-img-paste-20170903105002677.png) -->
<!--  ∞
gantt
title Planejamento
dateFormat  YYYY-MM-DD
section Testes
Teste Regressivo(Plan.)         :active, teste1,      2014-01-01, 21d
Teste Regressivo(Exec.)         :teste2,     after teste1, 14d
Teste Regressivo(Exec.)         :        after aut1,              14d
section Infra/ALM
Acessos/ambiente         :active, 2014-01-01,              12d
section Desenvolvimento
Subst. Biblioteca        :crit,   after teste2,            21d
section GCM
Automação de Publicação  :aut1,   2014-02-05 ,             21d

gantt
title Planejamento
dateFormat  YYYY-MM-DD
section Testes
Teste Regressivo     :active, teste1, 2014-01-01, 30d
Teste Regressivo     :after aut1,                 30d
section Infra/ALM
Acessos/ambiente     :active, 2014-01-01,         12d
section Desenvolvimento
Subst. Biblioteca    :crit, after teste1,         21d
Refactoring          :crit, 2014-02-03,           23d
section GCM
Automação de Publicação  :aut1, 2014-02-05,       21d

gantt
title Planejamento - Cenário Complexo
dateFormat  YYYY-MM-DD
section Testes
Teste Regressivo(Plan.)     :active,teste1,2014-01-01  , 21d
Teste Regressivo(Exec.)     :teste3,after teste1  , 14d
Teste Regressivo(Exec.)      :teste2,after aut1 , 14d
Testes :crit,after teste2,60d
section Infra/ALM
Acessos/ambiente  :active,2014-01-01  , 12d
section Desenvolvimento
Subst. Biblioteca     :crit,after teste1  , 21d
1º Refactoring     :crit, 2014-02-03  , 23d
Nº Refactoring     :crit, ref2,after teste2  , 60d
section GCM
Automação de Publicação     :aut1 ,2014-02-05  , 21d
-->

<div class="page-break" />

# Avaliação inicial para Melhoria

Com o intuito de validar algumas das soluções apresentadas, foram realizadas pequenas intervenções para verificar as ações de melhorias necessárias.

## Substituição dos Pacotes JavaScript

### Análise de artefatos de código

De acordo com análise realizada no projeto front-end existem, a nível macro, os seguintes pontos a serem considerados para resolução dos problemas gerados pelas bibliotecas em conflito:

 - **16** Conflitos de bibliotecas **bower/NPM**:
	 - Parte desses conflitos devem considerar que algumas dessas bibliotecas **não permitem serem atualizadas** por não terem sido evoluídas ou descontinuadas;
	 - A **substituição de bibliotecas** deve considerar **refatoração de código e de estilos** na aplicação, bem como da **criação e/ou alteração de componentes**;

### Levantamento de incompatibilidade

A partir da execução do comando `bower list` foi possível verificar os seguintes pacotes instaladas no diretório **vendor** incompatíveis:
- angular-animate
- angular-auto-validate
- angular-bootstrap
- angular-cookies
- angular-i18n
- angular-input-masks
- angular-jwt
- angular-mocks
- angular-resource
- angular-route
- angular-translate
- angular-translate-loader-partial
- angular-translate-storage-cookie
- angular-ui-mask
- angular-ui-router
- bootstrap
- font-awesome
- gsap
- jquery
- moment
- moment-timezone
- smartmenus

Existe o pacote `qunit` que se encontra *injetado*(Copiado manualmente) no diretório **vendor** e não declarado no arquivo bower.json

``` bash
λ bower list
bower check-new     Checking for new versions of the project dependencies...
rss-web#0.0.0 D:\Projeto-SS-VIDA\facelift\rss-old-dev\rss - Copia\rss-web
├── angular#1.5.0 incompatible with ^1.6.2 (1.6.7-build.5460+sha.8f61cf6 available)
├─┬ angular-animate#1.5.0 incompatible with ^1.6.2 (1.6.7-build.5460+sha.8f61cf6 available)
│ └── angular#1.5.0 (latest is 1.6.7-build.5460+sha.8f61cf6)
├─┬ angular-auto-validate#1.19.3 incompatible with ~1.19.6 (1.19.6 available)
│ └── angular#1.5.0 (1.6.7-build.5460+sha.8f61cf6 available)
├─┬ angular-block-ui#0.2.2
│ └── angular#1.5.0 (1.6.7-build.5460+sha.8f61cf6 available)
├─┬ angular-bootstrap#1.1.2 incompatible with ^2.5.0 (2.5.0 available)
│ └── angular#1.5.0 (1.6.7-build.5460+sha.8f61cf6 available)
├─┬ angular-cookies#1.5.0 incompatible with ^1.6.2 (1.6.7-build.5460+sha.8f61cf6 available)
│ └── angular#1.5.0
├── angular-i18n#1.5.0 incompatible with ^1.6.2 (1.6.7-build.5460+sha.8f61cf6 available)
├─┬ angular-input-masks#2.1.1 incompatible with ^2.5.0 (2.6.0 available)
│ ├── angular#1.5.0 incompatible with ~1.3.16 (1.3.21-build.156+sha.63c83ff available, latest is 1.6.7-build.5460+sha.8f61cf6)
│ ├── br-validations#0.2.4 (latest is 0.3.1)
│ └── string-mask#0.2.2 (latest is 0.3.0)
├─┬ angular-jwt#0.0.9 incompatible with ^0.1.9 (0.1.9 available)
│ └── angular#1.5.0 (1.6.7-build.5460+sha.8f61cf6 available)
├─┬ angular-mocks#1.5.0 incompatible with ^1.6.2 (1.6.7-build.5460+sha.8f61cf6 available)
│ └── angular#1.5.0
├─┬ angular-resource#1.5.0 incompatible with ^1.6.2 (1.6.7-build.5460+sha.8f61cf6 available)
│ └── angular#1.5.0
├─┬ angular-route#1.5.0 incompatible with ^1.6.2 (1.6.7-build.5460+sha.8f61cf6 available)
│ └── angular#1.5.0
├─┬ angular-translate#2.9.2 incompatible with ^2.15.1 (2.15.2 available)
│ └── angular#1.5.0 (1.5.11 available, latest is 1.6.7-build.5460+sha.8f61cf6)
├─┬ angular-translate-loader-partial#2.9.2 incompatible with ^2.15.1 (2.15.2 available)
│ └── angular-translate#2.9.2 (latest is 2.15.2)
├─┬ angular-translate-storage-cookie#2.9.2 incompatible with ^2.15.1 (2.15.2 available)
│ ├── angular-cookies#1.5.0 (1.5.11 available, latest is 1.6.7-build.5460+sha.8f61cf6)
│ └── angular-translate#2.9.2
├─┬ angular-ui-mask#1.8.0 incompatible with ^1.8.7 (1.8.7 available)
│ └── angular#1.5.0 (1.6.7-build.5460+sha.8f61cf6 available)
├─┬ angular-ui-router#0.2.18 incompatible with ^0.4.2 (0.4.2 available, latest is 1.0.6)
│ └── angular#1.5.0 (1.6.7-build.5460+sha.8f61cf6 available)
├─┬ bootstrap#3.3.6 incompatible with ^3.3.7 (3.3.7 available, latest is 4.0.0-beta)
│ └── jquery#2.2.1 (2.2.4 available, latest is 3.2.1)
├── font-awesome#4.5.0 incompatible with ^4.7.0 (4.7.0 available)
├── gsap#1.18.2 incompatible with ^1.19.1 (1.20.2 available)
├── html5shiv#3.7.3
├── jquery#2.2.1 incompatible with ^3.1.1 (3.2.1 available)
├── moment#2.13.0 incompatible with ~2.17.1 (2.17.1 available, latest is 2.18.1)
├─┬ moment-timezone#0.5.4 incompatible with ~0.5.11 (0.5.13 available)
│ └── moment#2.13.0 (2.18.1 available)
├─┬ ngFx#1.1.0
│ ├── angular#1.5.0 incompatible with ~1.3.0 (1.3.21-build.156+sha.63c83ff available, latest is 1.6.7-build.5460+sha.8f61cf6)
│ ├── angular-animate#1.5.0 incompatible with ~1.3.0 (1.3.21-build.156+sha.63c83ff available, latest is 1.6.7-build.5460+sha.8f61cf6)
│ └── gsap#1.18.2 incompatible with ~1.11.6 (1.11.8 available, latest is 1.20.2)
├── picklist#c196ad9fba
├── qunit#1.17.1 extraneous (latest is 2.4.0)
├─┬ remarkable-bootstrap-notify#3.1.3
│ ├── bootstrap#3.3.6 (4.0.0-beta available)
│ └── jquery#2.2.1 (3.2.1 available)
├── respond#1.4.2
├─┬ smartmenus#1.0.0 incompatible with ~1.0.1 (1.0.1 available)
│ └── jquery#2.2.1 (3.2.1 available)
└── underscore#1.8.3
```

<div class="page-break" />

### Alteração do Build para construção


Foi alterado o pom para não realizar a instalação de plugins e executáveis, além da inclusão para permitir o comando **gulp** executar sem atualizar os pacotes bower e a aplicação funcionou perfeitamente em ambiente local:

![Aplicação em funcionamento](assets/markdown-img-paste-20170915151808461.png)

Alteração realizada:

``` xml
<plugin>
   <groupId>org.codehaus.mojo</groupId>
   <artifactId>exec-maven-plugin</artifactId>
   <executions>
      <execution>
         <id>exec-npm-install</id>
         <phase>generate-sources</phase>
         <configuration>
            <executable>npm</executable>
            <arguments>
               <argument>install</argument>
            </arguments>
         </configuration>
         <goals>
            <goal>exec</goal>
         </goals>
      </execution>
      <execution>
         <id>exec-bower-install</id>
         <phase>generate-sources</phase>
         <configuration>
            <executable>bower</executable>
            <arguments>
               <argument>install</argument>
            </arguments>
         </configuration>
         <goals>
            <goal>exec</goal>
         </goals>
      </execution>
      <execution>
         <id>exec-gulp</id>
         <phase>process-resources</phase>
         <configuration>
            <executable>gulp</executable>
            <arguments>
               <argument>deploy</argument>
            </arguments>
         </configuration>
         <goals>
            <goal>exec</goal>
         </goals>
      </execution>
   </executions>
</plugin>
```


<div class="page-break" />


### Substituição dos pacotes JavaScript

Com base nessas informações foram reinstalados todos os pacotes utilizando o comando bower, onde foram substituídas as bibliotecas que possuíam incompatibilidade a medida em que iam sendo instaladas.

Foram substituídas as seguintes bibliotecas:
- angular-input-masks#2.1.1 = angular-input-masks#2.6.0
- ngFx#1.1.0 = angular-fx#1.1.0
- picklist = angular-picklist


``` bash
bower install  --save angular-animate#1.5.0
bower install --save angular-auto-validate#1.19.3
bower install --save angular-block-ui#0.2.2
bower install --save angular-bootstrap#1.1.2
bower install --save angular-cookies#1.5.0
bower install --save angular-i18n#1.5.0
bower install --save angular-input-masks#2.6.0
bower install --save angular-jwt#0.0.9
bower install --save angular-mocks#1.5.0
bower install --save angular-resource#1.5.0
bower install --save angular-route#1.5.0
bower install --save angular-translate-loader-partial#2.9.2
bower install --save angular-translate-storage-cookie#2.9.2
bower install --save angular-translate#2.9.2
bower install --save angular-ui-mask#1.8.0
bower install --save angular-ui-router#0.2.18
bower install --save angular#1.5.0
bower install --save bootstrap#3.3.6
bower install --save font-awesome#4.5.0
bower install --save gsap#1.18.2
bower install --save html5shiv#3.7.3
bower install --save jquery#2.2.1
bower install --save moment-timezone#0.5.4
bower install --save moment#2.13.0
bower install --save angular-fx#1.1.0
bower install --save angular-picklist
bower install --save qunit#1.17.1
bower install --save remarkable-bootstrap-notify#3.1.3
bower install --save respond#1.4.2
bower install --save smartmenus#1.0.0
bower install --save underscore#1.8.3
```

<div class="page-break" />

### Resultado da Substituição

Após substituir os pacotes conflitantes foi apresentado o seguinte erro na aplicação, relativo ao código da aplicação que referenciava o pacote, ocorreu erro de referância:

![Pacote ngFx](assets/markdown-img-paste-20170915112216856.png)

Mesmo forçando a instalação do pacote ngFx, ainda ocorre o erro com outros componentes:

![Pacote picklist](assets/markdown-img-paste-20170915134624271.png)

Dessa forma a principal preocupação em relação ao front-end é encontrar as bibliotecas corretas, realizando pouco ajuste em código fonte da aplicação para garantir que a mesma possa ser evoluída. No formato atual qualquer modificação ou adição de componentes pode levar a falha de construção na aplicação, conforme demonstrado acima, estendendo o tempo de desenvolvimento indefinidamente para os acertos necessários, já que, seria preciso realizar as correções havendo até mesmo a possibilidade de se criar bibliotecas de componentes para adequar o desenvolvimento do front-end.

<b id="f1">1</b> Footnote content here. [↩](#a1)




<a id="note1" href="#note1ref"><sup>1</sup></a>Here is the footnote text.