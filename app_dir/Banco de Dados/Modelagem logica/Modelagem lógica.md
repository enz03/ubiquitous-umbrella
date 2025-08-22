<!-- MODELAGEM LÓGICA -->

# O que é o modelo de dados plano?
?
![[principais-modelos.PNG]]
<!--SR:!2025-08-25,4,270-->




# O que é o modelo de dados em redes?
?
![[principais-modelos.PNG]]
<!--SR:!2025-08-22,1,230-->




# O que é o modelo de dados hierárquico?
?
![[principais-modelos.PNG]]
<!--SR:!2025-08-22,1,230-->



# O que é o modelo de dados orientado a objetos?
?
![[principais-modelos.PNG]]
<!--SR:!2025-08-22,1,230-->





# O que é o modelo de dados relacional?
?
![[principais-modelos.PNG]]
<!--SR:!2025-08-22,1,230-->




# O que é o modelo de dados hierárquico-relacional?
?
![[principais-modelos.PNG]]
<!--SR:!2025-08-25,4,270-->


<!-- MODELAGEM relacional -->

# O que é modelo de dados?
?
O Modelo de Dados trata da representação conceitual dos dados fisicamente armazenados.
Isso foi abordado também em [[Conceitos Básicos de Banco de Dados#Quais são os tipos de BD existentes? são 7]]
<!--SR:!2025-08-22,1,230-->


# Qual a diferença entre modelo de dados e um modelo relacional?
?
Modelo relacional é um tipo de modelo de dados, entre outros que existem. ex: modelo hierárquico, modelo em redes, modelo orientado a objetos etc.
<!--SR:!2025-08-22,1,230-->  



# De maneira bem geral, como o modelo relacional guarda os dados?
?
O Modelo Relacional é capaz de representar dados por meio de uma linguagem matemática, utilizando teoria de conjuntos e lógica de predicado de primeira ordem
A **lógica de predicados de primeira ordem** (também chamada **lógica de primeira ordem** ou **lógica de predicados**) é um sistema formal usado em matemática, filosofia e ciência da computação para **representar e raciocinar sobre fatos, objetos e relações**.
🔎 O que significa “primeira ordem”?
- Significa que os **quantificadores** (como ∀ "para todo" e ∃ "existe") **só se aplicam a variáveis que representam elementos (objetos) de um domínio**, e **não a predicados ou funções**.
- Ou seja, você fala sobre **indivíduos** do domínio, mas não sobre "propriedades de propriedades".
- Exemplo:
    - Primeira ordem: "∀x (Humano(x) → Mortal(x))"
        (“Todo humano é mortal”).
    - Ordem superior: "∀P ∀x (P(x) → ...)"
        (quantifica sobre **predicados** P).
<!--SR:!2025-08-22,1,230-->


<!--  tabelas -->
# Dentro do modelo relacional, o que é uma relação?
?
Informalmente, cada relação é semelhante a uma tabela de valores em que cada linha na tabela representa uma coleção de valores de dados relacionados. Uma linha representa um fato que normalmente corresponde a uma entidade ou relacionamento do mundo real. Entendido?



# Considerando uma metodologia formal dentro de um modelo relacional, qual é outro nome para relação?
?
Uma tabela :). ela representa os dados e os relacionamentos entre elas.
**Modelo Conceitual (MER):**
- Entidade: `Aluno` (atributos: `RA`, `Nome`)
- Entidade: `Curso` (atributos: `CodCurso`, `NomeCurso`)
- Relacionamento: `Aluno` — _matriculado em_ — `Curso` (N:N)
**Modelo Lógico (Relacional):**
- Tabela `Aluno(RA PK, Nome)`
- Tabela `Curso(CodCurso PK, NomeCurso)`
- Tabela `Matricula(RA FK, CodCurso FK, DataMatricula)`
<!--SR:!2025-08-25,4,270-->

# Considerando uma metodologia formal dentro de um modelo relacional, qual é outro nome para uma tupla?
?
Uma linha.
**Relação (tabela):**
`Aluno(RA, Nome, Curso)`
**Tuplas (linhas):**
- (101, 'Maria', 'Engenharia')
- (102, 'João', 'Direito')
- (103, 'Ana', 'Medicina')
<!--SR:!2025-08-25,4,270-->



# Considerando uma metodologia formal dentro de um modelo relacional, qual é outro nome para uma coluna?
?
Os atributos de sua relação.
**Modelo Conceitual (MER):**
- Entidade: `Aluno` (atributos: `RA`, `Nome`)
- Entidade: `Curso` (atributos: `CodCurso`, `NomeCurso`)
- Relacionamento: `Aluno` — _matriculado em_ — `Curso` (N:N)
**Modelo Lógico (Relacional):**
- Tabela `Aluno(RA PK, Nome)`
- Tabela `Curso(CodCurso PK, NomeCurso)`
- Tabela `Matricula(RA FK, CodCurso FK, DataMatricula)`
<!--SR:!2025-08-25,4,270-->




# Considerando uma metodologia formal dentro de um modelo relacional, qual é outro nome para um tipo de dado?
?
Tipo de dado é o **domínio** do dado, txt? strng? bool? etc
<!--SR:!2025-08-25,4,270-->



# Considerando uma metodologia formal dentro de um modelo relacional, qual é outro nome para aridade?
?
é a quantidade do número de colunas em uma tabela (ou grau)
<!--SR:!2025-08-22,1,230-->



# Uma entidade forte no modelo conceitual sempre vira uma Tabela no modelo lógico?
?
Via de regra sim. Entidades fracas podem virar ou não, a depender do caso.
<!--SR:!2025-08-25,4,270-->



# A ordenação de tuplas em uma relação é relevante
?
Falso. A ordenação de linhas dentro de uma tabela é 100% irrelevante e não aplicada nos modelo lógico. O que faz todo sentido, porque quem deve atribuir **sentido** aos dados é o usuário, quando usa a tabela. nao a tabela por si só
<!--SR:!2025-08-25,4,270-->


# Podem existir duas tuplas exatamente iguais em uma relação
?
Errado.
<!--SR:!2025-08-25,4,270-->

# A ordem dos atributos em uma relação é relevante?
?
Existem controvérsias. Mas, de maneira geral, **pode ser** relevante. Edgar Codd, no artigo original que estabeleceu cos conceitos do modelo relacional, afirma que a ordem das colunas é significativa. Navathe segue nessa mesma linha, afirmando que uma tupla é uma lista ordenada de valores, de modo que a ordem dos valores em uma tupla — e, portanto, dos atributos em um esquema de relação — é importante. Entretanto, o mesmo Navathe complementa seu texto com a seguinte frase: “... em um nível mais abstrato, a ordem dos atributos e seus valores não é tão importante, desde que a correspondência entre atributos e valores seja mantida”
<!--SR:!2025-08-25,4,270-->



# Algum dos valores dentro de uma tupla podem ser compostos
?
Não. Sempre devem ser monovalorados (**o valor dentro de um tupla tá, em cada índice**, a tupla -linha é multivalorada) e simples!
<!--SR:!2025-08-22,1,230-->




# Qual o valor especial que deve ser usado dentro de uma tupla, quando não há informações sobre aquele atributo?
?
null :p.
<!--SR:!2025-08-25,4,270-->


# O esquema de relação pode ser interpretado como uma declaração ou um tipo de afirmação (ou asserção).
?
Sim. O que essa afirmação quer dizer é só que cada campo dentro de uma tupla pode ser interpretado como uma afirmação sobre a entidade/relacionamento. O que faz todo sentido!
<!--SR:!2025-08-25,4,270-->


<!-- Álgebra relacional -->



# O que é álgebra relacional?
?
Definimos – assim – a álgebra relacional como uma linguagem de consulta formal, isto é, uma coleção de operações de alto nível sobre relações ou conjuntos cujo resultado seja uma nova relação ou conjunto.
<!--SR:!2025-08-25,4,270-->


# O que são operações primitivas e derivadas?
?
Operações primitivas são as que não podem ser derivadas de outras: SELECÃO, PROJEÇÃO, Produto Cartesiano...
Operações derivadas são DERIVADAS (dããããr) de primitivas
<!--SR:!2025-08-25,4,270-->


# A operação de seleção seleciona atributos de uma relação de acordo com uma condição específica
?
Errado! Trata-se de uma operação unária que filtra as **linhas** (tuplas) de uma tabela que satisfazem um conjunto de condições ou predicados
<!--SR:!2025-08-25,4,270-->



# A operação de projeção seleciona atributos de uma relação de acordo com uma condição específica
?
perfeito. isso mesmo.
<!--SR:!2025-08-25,4,270-->


# O que é o produto cartesiano entre duas relações?
?
Se A = {1, 2} e B = {3, 4}, então:
- A x B = {(1, 3), (1, 4), (2, 3), (2, 4)}
Pense nisso só que para tabelas. Considere um tabela A(m,n) e B(i,j).
O resultado é que vc terá uma tabela final C(m * i, j + n).
Faz sentido pq emula o produto cartesiano mesmo
<!--SR:!2025-08-25,4,270-->

# Qual o resultado do produto cartesiano entre uma relação A(m,n) e B(i,j)?
?
O resultado é que vc terá uma tabela final C(m * i, j + n).
[[Modelagem lógica#O que é o produto cartesiano entre duas relações?]]
<!--SR:!2025-08-25,4,270-->

# O que é a operação de junção entre duas relações?
?
Trata-se de uma operação binária que produz um resultado que combina as linhas de uma tabela com as linhas de outra tabela.  Ela junta as tabelas de acordo com uma condição. **Ela apaga as colunas repetidas**.
exemplo: PROFESSOR ⋈ CÓDIGO = CÓDIGO DISCIPLINA.
A tabela resultante terá os professores cujo o código é igual o da disciplina.
<!--SR:!2025-08-22,1,230-->


# Sejam duas relações A e B relações estruturadas para possuírem a mesma quantidade de atributos e tuplas com mesmo domínio. Dessa forma, a operação de União sempre é possível.
?
Perfeito. foda-se se os campos representam a mesma coisa. só tem que bater um com o outro
<!--SR:!2025-08-25,4,270-->



# O que é a operação de União entre relações?
?
Bem tranquila, só coloca a tabela 2 "embaixo" da primeira.
<!--SR:!2025-08-25,4,270-->





# O que é a operação de intersecção entre relações?
?
Trata-se de uma operação binária que produz como resultado uma tabela que contém, **sem repetições**, **todas as tuplas** que são comuns às duas tabelas fornecidas como operandos.
Note que as duplas devem ser **exatamente iguais**.
<!--SR:!2025-08-25,4,270-->


# O que é a operação de Diferença entre Relações?
?
Ela retira as tuplas em comum entre A e B.
Pensa no diagrama de Weinn.
<!--SR:!2025-08-25,4,270-->



# O que é aridade de uma relação?
?
A quatidade de atributos que ela tem.
Quantas colunas sua tabela tem.
<!--SR:!2025-08-25,4,270-->

# Quais são as duas operações não comutativas entre tabelas?
?
Diferença e Projeção
Projeção faz sentido se vc pensar em operações de projeção em sequência
<!--SR:!2025-08-22,1,230-->



<!-- views -->



# O que é uma view de uma relação?
?
A definição formal afirma que uma view é basicamente uma única tabela que é derivada de outras tabelas (reais ou virtuais).
<!--SR:!2025-08-25,4,270-->



# Uma view pode ser atualizada?
?
Pode
<!--SR:!2025-08-25,4,270-->

# Em geral ,os dados de uma view são armazenados fisicamente
?
Errado. Ela copia de outro lugar e mostra uma parta da tabela real.
<!--SR:!2025-08-25,4,270-->

# Os dados de uma view nunca podem ser armazenados fisicamente
?
Errado. Existe um tipo específico de view que permite que ela seja armazenada – trata-se da View Materializada. Esse tipo de view é armazenado de forma não volátil, isto é, ela é de fato armazenada fisicamente, em constraste com as views tradicionais.
<!--SR:!2025-08-25,4,270-->

# Uma view pode envolver mais de uma tabela
?
Correto.
<!--SR:!2025-08-22,1,230-->

<!-- indices -->


# O que é o índice de uma relação?
?
Os índices são uma estrutura de acesso utilizados para otimizar o desempenho de consultas a registros em uma base de dados relacional
<!--SR:!2025-08-22,1,230-->


# Qual é a diferença entre um índice primário e secundário?
?
A principal diferença entre um índice primário e um índice secundário está na maneira como os dados são organizados:
índices primários determinam a ordem física dos dados na tabela e
índices secundários não alteram a ordem física dos dados, mas mantém uma estrutura separada que mapeia os valores da coluna indexada para as posições correspondentes nas páginas de dados da tabela.
**tl;dr**
índice primario-> primary key
índice secundário-> foreign key
<!--SR:!2025-08-22,1,230-->


<!-- chaves -->


# O que é uma superchave?
?
Uma superchave é um conjunto de uma ou mais colunas que, tomadas coletivamente, permitem identificar de maneira unívoca uma linha de uma tabela.
<!--SR:!2025-08-25,4,270-->

# Duas tuplas podem ter o mesmo valor de superchave
?
Errado. Não podem existir duas ou mais linhas de uma tabela com o mesmo valor de uma superchave. Dizemos, portanto, que uma superchave especifica uma restrição de chave, isto é, duas linhas não podem ter os mesmos valores de superchave.
<!--SR:!2025-08-25,4,270-->


# Uma superchave pode possuir atributos iguais a outras superchaves
?
Sim! O conjunto de uma superchave que tem ser diferente de outra superchave.
<!--SR:!2025-08-25,4,270-->


# Toda tabela sempre possui pelo menos uma superchave
?
Correto. O conjunto de todas as colunas de uma tabela sempre será uma superchave.
faz todo sentido!!!! principalmente por que não podem exister duas tuplas iguais:
[[Modelagem lógica#Podem existir duas tuplas exatamente iguais em uma relação]]
<!--SR:!2025-08-25,4,270-->



# O que é uma chave?
?
Em um modelo relacional, uma chave é uma superchave **mínima**.
[[Modelagem lógica#O que é uma superchave?]]
Significa que não existe nenhum atributo redundante na chave a remoção de qualquer uma de suas colunas a faz deixar de identificar unicamente uma linha da tabela!!!
<!--SR:!2025-08-25,4,270-->


# O que é uma chave candidata; secundária; alternativa?
?
Em geral, uma tabela pode ter mais de uma chave. Nesse caso, cada uma das chaves é chamada de Chave Candidata ou secundária
<!--SR:!2025-08-22,1,230-->

# O que é uma chave primária?
?
É comum designar uma das chaves candidatas como chave primária de uma relação. Essa é a chave candidata cujos valores são utilizados para identificar linhas em uma tabela. então na prática não existe diferença entre uma chave primária ou candidata.
<!--SR:!2025-08-25,4,270-->


# O que são restrições implícitas?
?
São as de qualquer BD relacional.
Também chamadas de restrições inerentes ao modelo, são restrições inerentes ao modelo de dados (Ex: não são permitidas tuplas duplicadas em uma relação – trata-se de uma restrição implícita ao próprio modelo de dados relacional).
<!--SR:!2025-08-25,4,270-->

# O que é uma restrição de chave?
?
É uma restrição implícita. Restringe que uma chave primária se repita – uma chave primária diferencia de forma única os registros de uma relação.
<!--SR:!2025-08-22,1,230-->


# O que é a restrição de integridade de domínio?
?
![[restrições-explicitas.PNG]]
<!--SR:!2025-08-25,4,270-->


# O que é a restrição de integridade de entidade?
?
![[restrições-explicitas.PNG]]
<!--SR:!2025-08-22,1,230-->

# O que é a restrição de integridade de referencial?
?
![[restrições-explicitas.PNG]]
<!--SR:!2025-08-22,1,230-->


# O que é a restrição de integridade de chave?
?
![[restrições-explicitas.PNG]]
<!--SR:!2025-08-25,4,270-->


# O que é a restrição de integridade de semântica?
?
![[restricoes-semanticas.PNG]]
<!--SR:!2025-08-25,4,270-->

# O que são restrições explicitas?
?
Restrições baseadas no domínio de cada tupla.
Também chamadas de restrições baseadas no esquema, são restrições que podem ser expressas diretamente nos esquemas do modelo de dados. Em geral, especificando-as via DDL (Ex: o campo NOME não pode conter números).
<!--SR:!2025-08-25,4,270-->


# O que são restrições semânticas?
?
Também chamadas de restrições baseadas na aplicação, **não podem ser expressas diretamente nos esquemas do modelo de dados**, e, portanto, **devem ser expressas e impostas pela aplicação** (Ex: o número de telefone não pode ter mais de 10 dígitos).
<!--SR:!2025-08-25,4,270-->

# Uma chave estrangeira pode referenciar uma coluna da própria tabela de origem
?
Correto.
CREATE TABLE Funcionario (
    idFuncionario INT PRIMARY KEY,
    nome VARCHAR(100),
    idChefe INT,  -- chave estrangeira que aponta para outro funcionário
    FOREIGN KEY (idChefe) REFERENCES Funcionario(idFuncionario)
);
<!--SR:!2025-08-25,4,270-->


# Uma chave estrangeira ter valor null
?
Correto. pq não? pense em entidades fracas (relações fracas)
<!--SR:!2025-08-25,4,270-->

# Uma chave estrangeira referencia qualquer chave candidata de outra relação
?
Errado.
CESPE TEM O ENTENDIMENTO DE QUE A CHAVE ESTRANGEIRA REFERENCIA A CHAVE PRIMÁRIA (E, NÃO, CANDIDATA) DE OUTRA TABELA (OU DA MESMA TABELA).
<!--SR:!2025-08-22,1,230-->


# O que é uma chave substituta?
?
Chaves primárias artificiais criadas para identificar de maneira unívoca uma linha.
<!--SR:!2025-08-24,3,250-->



<!-- Relacionamentos -->


# O que são relacionamentos?
?
São **associações** entre relações (tabelas)
<!--SR:!2025-08-25,4,270-->


# Quais são os tipos de relacionamento, em um modelo lógico?
?
Relacionamento Um-Para-Um (1:1)
Trata-se de um relacionamento em que uma linha de uma tabela está associada com uma e apenas uma linha de outra tabela
Relacionamento Um-Para-Muitos (1:N)
Trata-se de um relacionamento em que uma linha de uma tabela está associada a uma ou mais linhas de outra tabela.
Relacionamento Muitos-Para-Muitos (N:M)
Trata-se de um relacionamento em que várias linhas de uma tabela se associam a várias linhas de outra tabela.
Esse conceito é IGUAL ao [[Modelagem Conceitual de dados#Quais são os tipos de cardinalidade dentro de um Relacionamento?]].
<!--SR:!2025-08-25,4,270-->



<!--  Regras de Codd -->

<!--  Cara, só coloquei umas coisas bem gerais pq sinceramente acho que decorar essas 13 regras um pouco demais?  -->



  
# Um banco de dados só pode ser considerado relacional se o próprio SGBD for totalmente relacional (controle de permissão, catálogo de metadados, controle de concorrência – tudo gerenciado como tabelas).
?
**Certo** (Regra 0)
<!--SR:!2025-08-25,4,270-->



# Todos os dados, incluindo metadados, devem ser representados apenas como valores em tabelas.
?
**Certo** (Regra 1)
<!--SR:!2025-08-25,4,270-->



# Alguns valores do banco de dados só podem ser acessado através de seu endereço físico em disco.
?
**Errado** (o acesso é sempre lógico: tabela + chave + coluna) (Regra 2)
<!--SR:!2025-08-25,4,270-->


  
# O modelo relacional deve tratar valores nulos de forma consistente, independentemente do tipo de dado.
?
**Certo**
<!--SR:!2025-08-25,4,270-->




# Apenas o catálogo (metadados) deve estar armazenado apenas fora do banco, em arquivos do sistema operacional.
?
**Errado** (deve estar em tabelas relacionais, consultáveis por SQL)
<!--SR:!2025-08-25,4,270-->




# Deve existir uma única linguagem completa para definição, manipulação, integridade, transações e segurança.
?
**Certo**.
Aqui basta lembrar da Linguagem SQL (Structured Query Language). A SQL possui diversas sublinguagens:
(1) DDL, para definição de dados;
(2) VDL, para definição de views;
(3) DML, para manipulação de dados;
(4) DDL, para restrições de integridade;
(5) DCL, para autorização;
(6) TCL, para controle de transação.
Por que ela é uma linguagem declarativa? Porque não há uma preocupação em fazer um passo a passo para executar uma rotina – faz-se apenas uma ou mais declarações. O sistema é responsável por executar a rotina da maneira que bem entender.
<!--SR:!2025-08-25,4,270-->





# Uma view teoricamente atualizável deve ser atualizável no SGBD.
?
**Certo**. Se uma determinada view for teoricamente atualizável, deverá ser possível atualizá-la via sistema.
<!--SR:!2025-08-25,4,270-->




# Inserções, exclusões e atualizações só podem ser feitas tupla a tupla, e não em conjuntos.
?
**Errado** (devem ser feitas em alto nível, sobre conjuntos)
<!--SR:!2025-08-25,4,270-->




# Mudanças no armazenamento físico não podem afetar as aplicações.
?
**Certo** (independência física)
<!--SR:!2025-08-25,4,270-->




# Mudanças no esquema lógico (como ordem das colunas) não podem afetar as aplicações.
?
**Certo** (independência lógica)
<!--SR:!2025-08-25,4,270-->



# As regras de integridade devem estar embutidas nas aplicações, e não no catálogo do SGBD.
?
**Errado** (devem estar no catálogo relacional)
<!--SR:!2025-08-22,1,230-->



# A localização física dos dados (distribuídos ou não) deve ser transparente para o usuário.
?
**Certo** (independência de distribuição)
<!--SR:!2025-08-25,4,270-->



# É permitido que linguagens de baixo nível contornem algumas restrições de integridade do modelo.
?
**Errado** (não pode haver subversão)
<!--SR:!2025-08-22,1,230-->


<!-- Notação IDEF1X -->

# Na notação IDEF1X, entidades independentes são desenhadas com retângulos de arestas arredondadas.
?
**Errado** (arestas retas = independentes; arredondadas = dependentes/fracas).
<!--SR:!2025-08-22,1,230-->


# Na notação IDEF1X, as chaves primárias ficam acima da linha horizontal dentro do retângulo da entidade.
?
**Certo**
<!--SR:!2025-08-25,4,270-->




# Na notação IDEF1X, os relacionamentos identificadores são demarcadas por tracejado.
?
Errado. São por uma linha contínua
![[idef1x.PNG]]
<!--SR:!2025-08-22,1,230-->

# O que significa P, Z e N na notação IDEF1x?
?
Positivo, Zero, exatamente N
![[idefx2.PNG]]
<!--SR:!2025-08-22,1,230-->