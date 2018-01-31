# Download e Instalação
## Windows
O download do instalador pode ser feito através do [site](https://cmake.org/download/) do CMake. A instalação é simples, basta seguir as instruções do instalador. 

Para que se possa utilizar CMake através do prompt de comando do Windows um passo a mais é necessário. Para isto, basta digitar na própria linha de comando "set PATH=C:\Arquivos de Programas\CMake\bin\;%PATH%", sem as aspas; altere o caminho até o executável de acordo com o local onde este se encontra.

A GUI de CMake não precisa de configurações adicionais na instalação.

## Unix
A forma mais fácil de se instalar CMake em Unix é através do comando "sudo apt-get install cmake".

CMake não oferece GUI para Unix.

# Construindo o primeiro projeto
Primeiramente, crie uma pasta onde o projeto será feito. O ideal neste momento é que ela siga a seguinte estrutura:

PROJETO

------->build

------->Fonte.c

------->CMakeLists.txt 

Onde build é o subdiretório onde serão armazenados os resultados da execução do CMake, ou seja, seus binários. Um exemplo dessa estrutura pode ser encontrado em [CMake Basic](https://github.com/kyriosdata/ecc/tree/master/Exemplos/CMake%20-%20Basic).

Em CMake, tudo é regido por um arquivo chamado CMakeLists.txt. Esse arquivo contem os comandos que serão passados ao CMake na execução e que coordenarão a configuração da compilação. O mínimo necessário para que CMake possa realizar essa configuração é:

          project(Nome_do_projeto)

          add_executable(nome_do_executável arquivo_fonte)

Insira esses comandos dentro do arquivo CMakeLists.txt do projeto

Os próximos passos variam de acordo com a plataforma e método escolhido.
## Windows prompt de comando
1. Abra o prompt de comando.
2. Encontre o diretório do projeto e acesse a pasta build em seguida.
   
   Exemplo: cd Projetos/CMake - Basic/build

3. Dentro do subdiretório build execute o comando cmake ..
   Isso informa ao CMake o caminho (no caso .., diretório pai) onde procurar por CMakeLists.txt, o arquivo básico descrito acima.
4. Um argumento -G pode ser adicionado ao comando para informar qual gerador utilizar. Quando esse argumento não é especificado em Windows, o gerador padrão será a versão mais recente de Visual Studio instalada na máquina.

   Exemplo: cmake .. -G "Visual Studio"

5. CMake realiza nessa configuração uma busca pelo compilador padrão e armazena o resultado em sua cache, para não precisar realizar esse passo novamente no futuro.
6. Após o fim bem sucedido da etapa anterior, basta acessar a solução criada, <nome_do_projeto>.sln, através do Visual Studio, clicar com o botão direito em cima do executável, <nome_do_executável>.exe, clicar em "Definir como projeto de inicialização", para compilar o projeto.
7. Em seguida, basta digitar ctrl+F5 para executar o programa através do visual studio, ou através do prompt de comando, no local em que o executável foi criado (build no exemplo), digitar <nome_do_executável>.exe.

## Windows CMake GUI
1. Abra a GUI do CMake (cmake-gui).
2. Em seguida, onde se encontra o campo de texto "Where is the source code", digite o caminho até o diretório onde se encontram os fontes (PROJETO, no exemplo).
3. Em seguida, onde se encontra o campo de texto "Where to build the binaries", digite o caminho até o subdiretório onde devem ser armazenados os resultados da execução do CMake (build, no exemplo).
4. Clique em "Configure" e escolha o "generator" do projeto (Visual Studio, no exemplo).
5. Ainda em configure, escolha entre.
   * Usar os compiladores nativos padrões.
   * Especificar o caminho para os compiladores.
   * Especificar uma ferramenta para cross-compiling.
   * Especificar opções para cross-compiling.
6. Clique em "Finish" para gravar na cache suas escolhas.
7. Em seguida clique em "Generate" para criar os arquivos para compilação na plataforma.
8. Por fim, repita os passos descritos anteriormente para através do Visual Studio, ou os passos para a plataforma escolhida, compilar e executar o projeto.

## Unix
1. Abra o terminal do Unix (ctrl + alt + t).
2. Encontre o diretório do projeto e acesse o subdiretório build.
3. Dentro do subdiretório build digite o comando cmake .. para construir um Makefile.
   Da mesma forma que em Windows, isto informa ao CMake o caminho (no caso .., diretório pai) onde procurar por CMakeLists.txt, o mesmo arquivo básico descrito acima.
4. Um argumento -G pode ser adicionado ao comando para informar qual gerador utilizar. Quando esse argumento não é especificado em Unix, o gerador padrão será "Unix Makefiles".
5. Digite o comando "make" para compilar os arquivos.
6. Digite o comando "./<nome_do_executável>" para finalmente executar o projeto 

