# SISTEMA PARA GESTÃO DE FLORICULTURA (ETAPA 4) 

Integrantes: Aline Rodrigues Guimarães de Oliveira, Leonardo Amorim de Sena, Luiz Otávio Andrade Soares, Mateus Carvalho Gonçalves. 
 
Link para o GitHub: https://github.com/leoamsena/floriculturaPLP
(I) O que foi feito 

A implementação foi feita a partir do diagrama de classe presente no relatório da etapa dois, que possuía seis classes principais: Flor, Compra, Fornecedor, Funcionário, Cliente e Pessoa. Por motivos de requerimento do professor, foram inseridos os atributos “Cidade” em Fornecedor e “Estado Civil” em Cliente. Além disso, foi criada uma nova classe, chamada Estoque. É importante lembrar que foi utilizado o padrão de arquitetura MVC (Model-View-Controller). Cada uma das classes anteriormente citadas possuem um controller, além do controller principal. 

Para o desenvolvimento do sistema de interface gráfica, foi utilizada a biblioteca Java Swing. Com a usabilidade, essas telas possibilitam que o usuário, ao entrar no sistema, faça os cadastros, alterações (em alguns atributos de algumas classes) e remoção de informações previamente cadastradas no sistema. 

A classe Flor possui um código identificador, o nome da espécie, sua cor e seu valor individual. Cada flor poderá ser cadastrada e deletada pela interface do sistema. A classe Estoque possui um objeto flor e a quantidade que existe no estoque. 

A classe Compra contém o valor total dessa, que pode ser calculado automaticamente ou não, dependendo da vontade do cliente no momento de registrar uma compra. Assim, se ele optar por calcular automático, o sistema calcula o valor total a partir do valor individual de cada produto e da quantidade comprada, senão o valor será inserido em um campo de texto. Além disso, a classe é composta por uma tabela hash (que relaciona Flor(es) – objeto(s) comprado(s) – com suas respectivas quantidades) e duas outras classes: Funcionário, quem mediou a compra, e Cliente, quem está comprando. Cada compra pode ser cadastrada no sistema. Quando a compra é realizada, é diminuído o valor total do estoque do item em questão. Além disso, o sistema possui um mecanismo de busca, que apresenta as compras e suas especificações (qual o valor da compra, quem comprou e o qual flor essa pessoa comprou). 

A classe Fornecedor, por sua vez, possui cnpj e nome como atributos e, além disso, tem como classe agregada Flor, uma vez que ela é o objeto do fornecimento. Cada fornecedor pode ser cadastrado, deletado e alterado. 

A classe Pessoa – que é uma classe abstrata, contém os atributos cpf, nome e telefone, e uma generalização que será especializada em duas outras classes: Cliente e Funcionário. A classe Cliente, no diagrama antigo, possuía apenas os atributos da generalização. Porém, foi percebido pelo grupo essa falha, já que se não existissem atributos além dos generalizados, não era necessária uma nova classe. Por isso, foi incrementado um atributo profissão na classe cliente. Já a classe Funcionário possui os atributos cargo, email e senha, já que serão esses os usuários do sistema em desenvolvimento. Por isso, será possível que esses efetuem o login. Ambos clientes ou funcionários podem ser cadastrados, deletados e alterados. 

Por fim, todas as classes supracitadas implementam a interface Serializable, necessária para salvamento em arquivo. Essa interface permite o salvamento do objeto diretamente, em um arquivo binário, sem necessidade de transformar para string. Sobre o uso de arquivos, é importante citar também que, quando o usuário faz um salvamento, o programa cria uma pasta chamada “arqs” onde são salvas cada uma das listas de objetos. 

(II) Limitações e bugs atuais 

O grupo não detectou limitações e/ou bugs. 

(III) Manual de Instalação 
Sistema para Gestão de Floricultura (SGF)
Sistema desenvolvido em Java para obtenção de créditos na disciplina de Paradigmas de Linguagens de Programação da Universidade Federal de Lavras (UFLA) 2019/1.
Compilação
O projeto usa interface gráfica, portanto faz uso de algumas bibliotecas e necessita de alguns parâmetros específicos para compilação. Para facilitar todo o processo, recomenda-se o uso de Apache Ant (ferramenta utilizada para automação de compilação na construção de software).
Pré-requisitos
Java JDK
Apache Ant
Processo de compilação
Para compilar o projeto (após instalação do JDK e Apache Ant), deve-se:
Alterar o arquivo sgf.properties, definindo a variável 'jdk.home.1.8' para o diretório onde encontra-se instalado o JDK. Exemplo para Ubuntu:
jdk.home.1.8=/usr/lib/jvm/java-1.8.0-openjdk-amd64

Abrir o terminal no diretório raiz deste projeto (SGF) e executar o seguinte comando:
ant

Pronto! O projeto foi compilado e os arquivos .class encontram-se na pasta:
out\production\SGF
o arquivo .jar encontra-se na pasta:
out\artifacts\SGF_jar
Executando após compilação
Para executar o projeto após a compilação pode-se usar o .jar ( out\artifacts\SGF_jar\ ) ou executar o seguinte comando na pasta raiz:
java -cp out/production/SGF Controller/MainController


