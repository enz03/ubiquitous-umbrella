

Como se chama a implementação do modelo conceitual de Banco de dados?
?
Modelo Entidade-Relacionamento.
<!--SR:!2025-08-24,3,230-->


Como se chama a implementação do modelo lógico de Banco de dados?
?
Modelo Relacional.
<!--SR:!2025-08-23,4,270-->


O modelo Entidade-Relacionamento implementa as relações sintáticas entre os dados?
?
Errado. Por ser a implementação do modelo conceitual, o software (linguagem) não importa.
<!--SR:!2025-08-23,4,270-->



O modelo Entidade-Relacionamento implementa as relações semânticas entre os dados?
?
Certo.
<!--SR:!2025-08-23,4,270-->


Um Modelo Entidade-Relacionamento (MER) é um conjunto de ferramentas aplicadas no projeto do banco de dados
?
Errado, não é um conjunto de ferramentas, mas de conceitos;
<!--SR:!2025-08-23,4,270-->


Um Modelo Entidade-Relacionamento (MER) é um diagrama do conjunto de ferramentas utilizadas na modelagem.
?
Errado. não tem a ver com as **ferramentas** mas sim com as relações entre os dados
<!--SR:!2025-08-23,4,270-->

Um Modelo Entidade-Relacionamento (MER) representa graficamente detalhes do projeto do banco de dados.
?
Ele **pode ser representado graficamente** (através do DER), mas o modelo em si não é o diagrama, e sim os **conceitos** (entidade, atributo, relacionamento) — portanto a c está incompleta.
<!--SR:!2025-08-23,3,250-->

Um Modelo Entidade-Relacionamento (MER) é um conjunto de conceitos aplicados na modelagem dos dados.
?
Sim. Trata dos *conceitos* ou seja, da semântica dos dados
<!--SR:!2025-08-23,4,270-->

Um Modelo Entidade-Relacionamento (MER) é um conjunto de regras dos dados de um modelo.
?
Regras dos dados tem mais a ver com ACID e transaçãoes (lembra de [[Conceitos Básicos de Banco de Dados]] ?) do que com a modelagem dos dados.
<!--SR:!2025-08-23,4,270-->



O que é uma Entidade?
?
**Informalmente, uma entidade é qualquer objeto que exista e que pode ser distinguido de outros objetos.** *“An entity is an object that exists and is distinguishable from other objects. Entities are classified into entity types.”* Pode representar uma pessoa, lugar, evento, objeto ou conceito no mundo real que planejamos modelar no banco de dados. Pode ser um objeto concreto/físico ou lógico/abstrato. O primeiro é tangível e visível no mundo real como Pessoa, Carro, etc; e o segundo decorre da interação entre ou com entidades físicas como Venda, Cargo, etc.
<!--SR:!2025-08-23,4,270-->



Em um diagrama MER, a entidade representa uma coisa concreta do mundo real, enquanto as coisas abstratas são representadas pelo relacionamento entre as entidades.
?
Errado. Coisas abstratas podem também, não? ex. Fada, Unicórnio. **ponto que quase não prestei atenção: Não existe _diagrama MER_, existe DER (diagrama entidade-relacionamento)**
<!--SR:!2025-08-23,3,250-->


O modelo entidade-relacionamento tem por base a percepção de que o mundo real é formado por um conjunto de objetos chamados entidades e pelo conjunto dos relacionamentos entre esses objetos
?
Perfeito. *conjunto de objetos* é uma boa definição para uma entidade.
<!--SR:!2025-08-23,4,270-->


No modelo de entidade e relacionamento, a representação de um objeto do mundo real é feita por meio de entidade, e cada uma dessas tem propriedades particulares que são representadas por seus atributos.
?
Sim. lembra da definição: **uma entidade é qualquer objeto que exista e que pode ser distinguido de outros objetos.**
<!--SR:!2025-08-23,4,270-->

Quais são os tipos de Entidades?
?
Entidades podem ser:
- **Fortes (ou Independente)**
- **Fracas (ou Dependente)**
- **Associativa**
<!--SR:!2025-08-23,4,270-->


O que é uma Entidade Forte?
?
Entidade Forte é uma Entidade que não depende de outras para existir. ex. Num sistema de zoológico, a Entidade Animal não precisa de outra Entidade para existir.
<!--SR:!2025-08-23,4,270-->



O que é uma Entidade Fraca?
?
Entidade Fraca é uma entidade que depende de outras para existir e não podem ser unicamente identificadas pelos seus atributos. ex. Entidade Nota-Fiscal necessita Entidade Compra para existir. Imaginem um sistema de recursos humanos que guarda dados sobre os funcionários e também sobre os dependentes desses funcionários (Ex: filhos). A entidade DEPENDENTE depende da entidade FUNCIONÁRIO porque não é possível identificar um dependente sem a identificação de um funcionário.
<!--SR:!2025-08-23,4,270-->



Quais são os requisitos que uma Entidade Fraca **precisa** cumprir para ser uma Entidade Fraca?
?
**(1) a entidade fraca deve depender da entidade forte para existir;
(2) a entidade fraca não pode ser identificada unicamente apenas por seus atributos. Infelizmente, nem sempre as questões se atentam à segunda condição!**
Ex.:
Ora, percebam que a existência de uma instância da entidade apartamento necessariamente precisa da existência de um prédio, visto que não existe um apartamento sem um prédio. Se, entre os atributos da entidade apartamento, houver um atributo capaz de identificá-lo unicamente (Ex: matrícula do imóvel), então não se trata de uma entidade fraca. Caso não haja um atributo capaz de identificá-lo unicamente, então se trata de uma entidade fraca.
<!--SR:!2025-08-23,4,270-->



Como são representadas Entidades em DER's? (qual figura)
?
Retângulo
![[der1.PNG]]
<!--SR:!2025-08-23,4,270-->

Como são representadas Relacionamentos em DER's? (qual figura)
?
Losângulo
![[der1.PNG]]
<!--SR:!2025-08-23,4,270-->


Para um relacionamento de qualquer Entidade acontecer, ao menos 2 Entidades devem existir?
?
Errado! é possível haver um auto-relacionamento ou relacionamento recursivo. Nesse caso, temos uma entidade referenciando a si mesma com diferentes papeis. Vejam abaixo: Funcionário supervisiona outros Funcionários (Papel de Supervisor) e Funcionários são supervisionados por um Funcionário (Papel de Supervisionado). Logo, temos um auto-relacionamento em que uma entidade tem diferentes papeis.
![[der2.PNG]]
<!--SR:!2025-08-23,4,270-->


O que são relacionamentos fracos?
?
São aqueles que ocorrem entre uma Entidade Fraca e uma Entidade Forte.
<!--SR:!2025-08-22,3,250-->



O que são relacionamentos fortes?
?
São relacionamentos entre entidades fortes.
<!--SR:!2025-08-23,4,270-->



No DER abaixo:
Qual das Entidades Fortes indentifica a Entidade Fraca?
![[der3.PNG]]
?
Funcionária. O relacionamento que identica o ID da Entidade dependnte no caso em que ela se conecta a duas Entidades Fortes é o que tem duas linhas! **Sempre.**
<!--SR:!2025-08-23,4,270-->




Quais são os tipos de Classificações permitidas para relacionamentos?
?
Relacionamentos podem ser classificados em:
- Grau
- Cardinalidade
<!--SR:!2025-08-23,4,270-->



O que significa o Grau de um Relacionamento?
?
Representa o número de tipos de entidades que participam de um relacionamento, podendo ser binário, ternário, quaternário, entre outros.
![[grau.PNG]]
<!--SR:!2025-08-23,4,270-->


O que significa a cardinalidade de um Relacionamento?
?
Representa a quantidade de ocorrências ou instâncias de cada entidade presente no relacionamento – pode receber os seguintes valores: 1:1, 1:N, N:1 e M:N.
<!--SR:!2025-08-23,4,270-->



# Quais são os tipos de cardinalidade dentro de um Relacionamento?
?
- RELACIONAMENTO 1:1 (UM-PARA-UM)
uma Pessoa possui, no mínimo, 0 CPF e, no máximo, 1 CPF; já um CPF pertence a, no mínimo, 1 Pessoa e, no máximo, também 1 Pessoa.
- RELACIONAMENTO 1:N (UM-PARA-MUITOS)
um Time de Futebol possui, no mínimo, 11 Jogadores e, no máximo, N Jogadores; já um Jogador pertence a, no mínimo, 0 Times de Futebol e, no máximo, 1 Time de Futebol.
- RELACIONAMENTO N:M (MUITOS-PARA-MUITOS)
um Autor escreve, no mínimo, 1 Livro e, no máximo, M Livros; já um Livro é escrito por, no mínimo, 1 Autor e, no máximo, N Autores.
<!--SR:!2025-08-23,4,270-->





O que quer dizer cardinalidade mínima num relacionamento?
?
É importante destacar que, para fins de banco de dados, consideram-se geralmente apenas duas cardinalidades mínimas – 0 ou 1. A cardinalidade mínima 1 é considerada uma associação obrigatória, já que ela indica que o relacionamento deve obrigatoriamente associar uma ocorrência de entidade a cada ocorrência da entidade em questão. Baseado na mesma linha de raciocínio, a cardinalidade mínima 0 recebe o nome de associação opcional.
<!--SR:!2025-08-23,4,270-->



O que quer dizer cardinalidade máxima num relacionamento?
?
Em geral, não é necessário distinguir entre diferentes cardinalidades máximas maiores que 1. Por este motivo, apenas duas cardinalidades máximas são relevantes: a cardinalidade máxima 1 e a cardinalidade máxima N (que significa “muitos”).
<!--SR:!2025-08-23,4,270-->




O quer quer dizer Restrição de Participação Total, dentro de um relacionamento?
?
Toda instância de uma Entidade A deve possuir uma ou mais instâncias de uma Entidade B associada a ela. Pode possuir zero? Não, a cardinalidade mínima é 1, isto é, trata-se de uma cardinalidade 1:1 ou 1:N. **As restrições de participação total são representadas por linhas duplas**
<!--SR:!2025-08-23,3,250-->




O quer quer dizer Restrição de Participação Parcial, dentro de um relacionamento?
?
Nem toda instância de uma Entidade A deve possuir uma instância de uma Entidade B associada a ela. Pode possuir zero? Sim, a cardinalidade mínima é zero, isto é, trata-se de uma cardinalidade 0:1 ou 0:N. **as restrições de participação parcial são representadas por linhas simples**
<!--SR:!2025-08-23,4,270-->




Qual a restrição de E1 e E2, nesse relacionamento?
![[rel.PNG]]
?
E1 tem restrição de participação parcial e E2 tem restrição de participação total
<!--SR:!2025-08-23,3,250-->


O que é uma Entidade Associativa?
?
É a **redefinição de um relacionamento**, passando a ser considerado também como uma entidade.
Suponha que seja necessário modificar um modelo da seguinte forma: é necessário saber que medicamentos foram prescritos em uma consulta. Para tal, seria interessante criar uma Entidade MEDICAMENTO. No entanto, essa nova entidade estaria relacionada com qual das duas entidades (MEDICO, PACIENTE) existentes?
Se fosse relacionado à médico, teríamos a informação de que o médico prescreveu medicamentos, mas faltaria a informação do paciente que teve os medicamentos prescritos.
Por outro lado, se medicamento fosse relacionado à paciente, teríamos a informação sobre que paciente foi prescrito o medicamento, mas faltaria a informação de que médico o prescreveu
Dessa forma, o ideal seria relacionar o medicamento à consulta, isto é, deseja-se relacionar uma entidade (MEDICAMENTO) a um relacionamento (CONSULTA).
![[associativa.PNG]]
<!--SR:!2025-08-23,4,270-->






O que são atributos?
?
“Um atributo é uma função que associa a cada instância de uma entidade (ou relacionamento) um valor de um domínio específico. O conjunto de todos os valores possíveis de um atributo forma o seu domínio.”
(Elmásri & Navathe, _Sistemas de Banco de Dados_, 7ª ed., Pearson, 2019)
**Atributos são usados para descrever as propriedades ou características de uma entidade ou relacionamento**
<!--SR:!2025-08-23,4,270-->




Como são representados atributos dentro de um DER?
?
Atributos são representados graficamente através de círculos ou elipses conectadas por meio de uma linha sólida.
![[atributos.PNG]]
<!--SR:!2025-08-23,4,270-->


O que são atributos multivalorados ou monovalorados?
?
multivalorado-> pode possuir mais de um valor.
monovalorado-> pode ter só um valor
<!--SR:!2025-08-23,4,270-->


Um atributo pode possuir cardinalidade?
?
Sim.
<!--SR:!2025-08-23,4,270--> 


Apenas Entidades possuem atributos.
?
Errado. Relacionamentos pordem ter também
<!--SR:!2025-08-23,3,250-->




Considere:
![[atributos.PNG]]
Qual o atributo de ID único em Cliente?
?
Código
<!--SR:!2025-08-23,4,270-->


Considere:
![[atributos.PNG]]
Qual o valor mínimo;máximo de Telefones por Cliente
?
0-3
<!--SR:!2025-08-23,4,270-->



O que são atributos compostos?
?
O atributo composto é aquele que pode ser subdividido em outros atributos **simples** (Ex: Endereço ou Nome). Endereço pode ser subdividido em: Rua, Número, CEP, Bairro, Cidade, Estado, País, Continente; já o Nome pode ser subdividido em: Primeiro Nome, Nome do Meio e Último Nome.
<!--SR:!2025-08-23,4,270-->


O que são atirbutos simples?
?
São aqules que nao podem ser subdivididos, tipo sexo, CPF etc
<!--SR:!2025-08-23,4,270-->


O que é um atributo derivado?
?
É aquele que pode ser derivado ou obtido a partir de outros atributos ou relacionamentos, logo ele não precisa ser armazenado no banco de dados (Ex: Idade).
<!--SR:!2025-08-23,4,270-->


Qual o relacionamento de cada uma dessas Entidades?
![[crowfoot.PNG]]
?
repsecitvamente:
1:1
1:N
N;N
<!--SR:!2025-08-23,4,270-->



Quando se indica que há um conjunto de relacionamentos do tipo muitos para muitos entre 2 conjuntos de entidades A e B, significa que uma entidade do conjunto A está sempre associada a mais de uma entidade de conjunto B e vice-versa?
?
Errado. Não necessariamente SEMPRE associada.
<!--SR:!2025-08-23,4,270-->

  
  

Quando se indica que há um conjunto de relacionamentos do tipo muitos para muitos entre 2 conjuntos de entidades A e B, significa que  uma entidade do conjunto A pode estar associada a várias entidades do conjunto B e vice-versa.
?
Certo.
<!--SR:!2025-08-23,4,270-->

  
  
  

O relacionamento no modelo entidade-relacionamento é uma associação intuitiva entre entidades, cujo número de entidades envolvidas é conhecido como hierarquia.
?
Não. isto seria o GRAU.
Já o termo **hierarquia** no MER normalmente se refere a outro conceito:
- A **especialização/generalização**, quando uma entidade “pai” dá origem a entidades “filhas” (ex.: _Pessoa_ pode ser especializada em _Aluno_ e _Professor_).
<!--SR:!2025-08-23,4,270-->


O que é uma Entidade normal?
?
Entidade Forte.
<!--SR:!2025-08-23,4,270-->


