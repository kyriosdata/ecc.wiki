# Uso de Travis-CI
Para fazer uso da ferramenta Travis-CI basta apenas possuir um repositório no GitHub, seja ele público ou privado. De forma mais específica, é preciso ter pelo menos a conta no GitHub, código em um repositório escolhido e que a build desse código esteja funcionando.

## Repositórios privados vs. Repositórios Públicos
Travis-CI pode ser usado tanto para repositórios privados do GitHub quanto para os públicos. Existem algumas funcionalidades que estão disponíveis apenas aos repositórios privados e o domínio onde as cofigurações e builds serão mostradas também é diferente.

Para repositórios públicos se usa: [Travis-CI org](https://travis-ci.org/auth)

Para repositórios privados se usa: [Travis-CI org](https://travis-ci.com/auth)

# Primeiros Passos
## Permissão de uso
Para permitir que o Travis-CI possa verificar continuamente o estado do repositório e realizar as builds automaticamente, deve-se primeiro entrar em um dos domínios citados acima, de acordo com o tipo do repositório, e permitir o uso de Travis-CI no repositório escolhido.

## Configurando as ações de Travis-CI
Cada novo commit no repositório escolhido é verificado pelo sistema de Travis-CI. Nessa verificação, o sistema busca o arquivo .travis.yml na página principal do projeto.

O arquivo .travis.yml contém os comandos que indicarão ao sistema o que fazer, isto é, que arquivos fonte compilar, como compilar, em que plataforma (SO, configurações, cache, etc.), a linguagem do projeto e etc.

Por default, o ambiente padrão a ser usado é Ubuntu, mas este pode ser especificado. O arquivo .travis.yml pode portanto conter linhas de comando que podem ser utilizadas no Ubuntu. Um exemplo simples em que o arquivo de um repositório é compilado e executado é o seguinte:

       language: C
       compiler:
          - gcc
       script:
          - gcc -c main.c
          - gcc main.o -o exec
          - ./exec

Isso é o suficiente para que Travis-CI faça a compilação e execução do fonte 'main.c'; quando este se encontra na página principal. 

Para fazer isso, travis clona o repositório em uma máquina virtual e executa os comandos. Assim que a execução termina a máquina virtual utilizada volta ao seu estado anterior.

**Importante:** Não é desejável que qualquer alteração no repositório ative uma build no Travis-CI. Dessa forma, quando não se deseja que a alteração ative a build, adicione [ci skip] ou [skip ci] na mensagem do commit para que esse não seja levado em conta.