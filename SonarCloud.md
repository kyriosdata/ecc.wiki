# Descrição
SonarCloud é um serviço na nuvem oferecido por SonarSource e baseado no SonarQube. SonarQube é uma ferramenta de inspeção de qualidade de software. Essa ferramenta é open-source e amplamente usada.

## Uso de SonarCloud
Para fazer uso dessa ferramenta são necessárias duas coisas: um arquivo sonar-project.properties e um addon no script .travis.yml que ative o uso da ferramenta. Pelo uso da ferramenta Travis-CI, incluem-se aos requisitos de uso do SonarCloud os requisitos de Travis-CI.

## Repositórios privados vs. Repositórios Públicos
SonarCloud trabalha diretamente com repositórios do GitHub e possui uma política de gratuidade no seu uso em projetos com repositório público; guardadas as devidas limitações no serviço. Para repositórios privados no entanto, há certa precificação de acordo com os requisitos do cliente. 

# Primeiros Passos
1. Antes de mais nada, é preciso criar um token de autentificação de usuário para a conta em SonarCloud. Isso pode ser feito na página de [login](https://sonarcloud.io/account/security) do SonarCloud.
2. Depois do token ter sido gerado, devemos criptografá-lo. Isso pode ser feito nas configurações do projeto em [Travis-CI](https://travis-ci.org) clicando em 'more options' depois em settings e em seguida preencher o campo 'Environment Variables' com o novo token da seguinte forma:
![](https://i.imgur.com/Eg4FKhA.png)
3. Crie uma nova organização na homepage de [SonarCloud](https://sonarcloud.io/projects)
![](https://i.imgur.com/3GvfutD.png)

Basta preencher na tela que se abre o nome da nova organização. Todos os outros campos são opcionais. A chave, quando não
informada, é criada automaticamente pelo SonarCloud.

![](https://i.imgur.com/uylb2hX.png)

4. Uma lista das organizações criadas aparece em [SonarCloud](https://sonarcloud.io/account/organizations). Encontre a organização na qual se deseja adicionar o projeto e obtenha a chave dela. Por exemplo:
![](https://i.imgur.com/Q6COCRe.png)

A chave é a parte destacada em amarelo

5. Crie um arquivo sonar-project.properties para o repositório. O arquivo deve ser colocado na raiz do repositório, para que a ferramenta o encontre. O modelo desse arquivo pode ser encontrado na [documentação](https://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner) do SonarCloud.
6. Adicione o seguinte ao arquivo .travis.yml

Em addons:

        addons:
            sonarcloud:
               organization: "chave_da_organização" # A chave que foi obtida na etapa #3
               token: $SONAR_TOKEN                  # Variável token para a ferramenta SonarCloud criptografada.


Em script:
        
        script:
           # Outros scripts devem vir antes da ativação da análise
           - sonar-scanner

# Escolhendo regras de análise
Dentro de organização, podemos encontrar uma aba chamada 'Quality Profiles', onde se podem encontrar múltiplos perfis de análise que podem ser copiados para o projeto. Também nessa aba podemos criar um perfil de análise particular. Para isso, basta clicar em 'create', dar um nome ao perfil e selecionar a linguagem desejada.
![](https://i.imgur.com/aJ4TAZa.png)


Depois de ter criado ou copiado um perfil de análise, podemos selecionar qual desejamos usar no projeto. Para isso, basta acessar o projeto, clicar em 'Administration' e em seguida em 'Quality Profiles'
![](https://i.imgur.com/75UsV7l.png)


E, logo após, selecionar o perfil desejado de acordo com a linguagem


![](https://i.imgur.com/qlx0OKk.png)

Na próxima vez em que o script sonar-scanner for invocado através do Travis, essas novas regras serão usadas para analisar o código.