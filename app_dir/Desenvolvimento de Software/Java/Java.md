Em programação, existem duas maneiras de realizara passagem de parâmetros para uma função qualquer. Sobre o tema, analise as afirmativas a seguir. A passagem de parâmetro pode ser feita por valor ou por referência.
?
Sim. só tem essas duas maneiras mesmo
<!--SR:!2025-09-05,17,305-->

Qual a diferença entre passar valores por referência ou por valor?
?
![[valor-referencia.PNG]]
<!--SR:!2025-09-01,15,290-->


O que são pacotes em Java?
?
Um pacote é um conjunto de arquivos e diretórios necessários para um produto de software. Um pacote é geralmente criado e construído por um desenvolvedor de aplicativos depois de terminar de desenvolver o código do aplicativo. Um produto de software precisa ser construído em um ou mais pacotes para que possa ser facilmente transferido para um meio de distribuição.
<!--SR:!2025-08-28,10,285-->

Quais são os campos obrigatórios de um pacote?
?
![[package.PNG]]
<!--SR:!2025-08-23,3,252-->



Quais são os parâmetros de criação do componente _pkginfo_ dentro de um pacote?
?
O _pkginfo_ é um arquivo de informação do pacote necessário que define os valores de parâmetro. Os valores de parâmetro são a **abreviação, o nome completo e a arquitetura do pacote.**
<!--SR:!2025-09-05,17,305-->


Todo Objeto de uma classe em Java é filho de alguma classe pai.
?
Verdadeiro.
![[herança.PNG]]
<!--SR:!2025-09-04,16,305-->



# O que é um applet, em Java?
?
Uma applet é uma pequena aplicação executada em uma janela de uma aplicação (browser/appletviewer).Tem por finalidade estender as funcionalidades de browsers, adicionando som, animação, etc., provenientes de fontes (URLs) locais ou remotas, sendo que cada página web(arquivo .html) pode conter uma ou mais applets.
<!--SR:!2025-09-02,16,292-->




Quais são os 5 métodos que definem um ciclo de vida de um applet?
?
![[applet.PNG]]
<!--SR:!2025-09-04,16,305-->




Qual o modificador padrão de uma classe em Java?
?
![[java-classes.png]]
<!--SR:!2025-09-01,15,292-->



Qual a diferença entre um método protegido e um privado?
?
O método privado impede que uma subclasse criada a partir dele utilize seus métodos. Estejam no mesmo pacote ou não. O método protected permite que uma subclasse utilize os métodos definidos no pai, **desde que estejam no mesmo pacote!**. **"Seus membros herdados não são acessíveis a outras classes fora do pacote em que foram declarados."**
<!--SR:!2025-08-28,10,285-->




Por *default*, uma subclasse em Java tem acesso aos métodos e atributos do seu pai?
?
Depende! Como uma classe em java é por *default* um pacote, então para que seu filho tenha acesso aos seus métodos eles **precisam** estar no mesmo pacote.
![[java-classes.png]]
<!--SR:!2025-08-24,7,252-->


Uma classe A tem métodos privados. Se em **outro pacote** eu instanciar a classe A, eu posso usar os métodos da classe A?
?
Não
![[java-classes.png]]
<!--SR:!2025-09-05,17,305-->


Uma classe A tem métodos protegidos. Se em **outro pacote** eu instanciar a classe B que herda de A, eu posso usar os métodos da classe A?
?
Não. Mesmo através de herança, eles têm que estar no mesmo pacote.
![[java-classes.png]]
<!--SR:!2025-08-26,7,272-->



Uma classe A tem métodos públicos. Se em **outro pacote** eu instanciar a classe B que herda de A, eu posso usar os métodos da classe A?
?
Sim.
![[java-classes.png]]
<!--SR:!2025-09-03,15,305-->


Java é uma linguagem fortemente tipada?
 ?
 Uma liguagem fortemente tipada significa uma linguagem em que todas as variáveis **precisam** ser de um tipo. Nesse sentido, java é fortemente tipada.
<!--SR:!2025-09-03,16,301-->



String é um tipo primitivo em Java?
Não.


O que é um vetor em Java?
?
Vetor é uma coleção (**de tamanho fixo!**) de valores do mesmo tipo.
<!--SR:!2025-09-01,15,292-->


O que é ampliação de transmissão em Java?
?
Sim. para tipos maiores!
public class Main
{ public static void main(String[] args)
	{
		int myInt = 9;
		Double myDouble = myInt; //  Automatic casting: int to double System.out.println(myDouble); // Outputs 9.0 System.out.println(myInt); // Outputs 9
	}
}
<!--SR:!2025-09-04,17,301-->



O que é Estreitando Casting em java?
?
É quando você reduz (manualmente, SEMPRE) a precisão do seu tipo:
public class Main
{ public static void main(String[] args)
	{
		double myDouble = 9.78d;
		int myInt = (int) myDouble; // **Manual casting: double to int** System.out.println(**myDouble**); // Outputs 9.78
		System.out.println(**myInt**); // Outputs 9
	}
}
<!--SR:!2025-08-30,11,285-->






Qual o output do programa a seguir?
int x = 2;
switch (x) {
    case 1:
        System.out.println("Caso 1");
    case 2:
        System.out.println("Caso 2");
    case 3:
        System.out.println("Caso 3");
}
?
Não esquece do 'fall through' do switch!!!.
Output:
Caso 2
Caso 3
<!--SR:!2025-09-02,16,292-->



Qual o output do programa a seguir?
int x = 2;
switch (x) {
    case 1:
        System.out.println("Caso 1");
        break;
    case 2:
        System.out.println("Caso 2");
        break;
    case 3:
        System.out.println("Caso 3");
		break;
}
?
Não esquece do 'fall through' do switch!!!.
Output:
Caso 2
<!--SR:!2025-09-02,15,301-->



O programa a seguir gera erros?
public class Main {
final int x = 10;
public static void main(String[] args)
	{
		Main myObj = new Main();
		myObj.x = 25;
		variable System.out.println(myObj.x);
	}
}
?
Sim kkkkkk. Por algum motivo o tipo 'final' tem a mesma lógica de 'const'.
<!--SR:!2025-09-01,15,292-->



O que é uma classe abstrata?
?
A classe não pode ser usada para criar objetos. Para acessar uma classe abstrata, ela deve ser herdada de outra classe.
<!--SR:!2025-09-01,15,292-->


O que é uma classe final?
?
A classe não pode ser herdada por outras classes
<!--SR:!2025-08-26,7,272-->



O que é um método static, dentro uma classe? Qual a diferença dele para um método normal?
?
Atributos e métodos estáticos pertencem à classe, em vez de um objeto. Pensa num contador de objetos de uma classe.
<!--SR:!2025-09-03,16,301--> 



O que é um método abstrato? Qual a diferença de um abstrato para um normal?
?
Um método abstrato não tem definição na sua classe de criação. Só pode ser usado em uma classe abstrata e só pode ser usado em métodos. O método não tem um corpo, por exemplo abstract void run();. O corpo é fornecido pela subclasse (herdado da subclasse).
<!--SR:!2025-09-03,15,305-->

O que é um método transiente(que não permanece; passageiro, transitório.)?
?
Atributos e métodos são ignorados ao serializar o objeto que os contém. É um jeito de manter um atributo como naõ persistente em memória, para fins de segurança ou performance.
import java.io.Serializable;
public class Usuario implements Serializable {
    private String nomeUsuario;
    private String nomeCompleto;
    private transient String senha; // A senha não será serializada
    public Usuario(String nomeUsuario, String nomeCompleto, String senha) {
        this.nomeUsuario = nomeUsuario;
        this.nomeCompleto = nomeCompleto;
        this.senha = senha;
    }
    // Getters e setters
}
<!--SR:!2025-08-26,7,272-->


O que é um atributo synchronized?
?
Métodos synchronized só podem ser acessados por um thread por vez.
<!--SR:!2025-09-04,17,301-->



O que é um atributo volatile?
?
Garante que **todas as threads vejam o valor mais recente** da variável. Sem `volatile`, uma thread pode **guardar a variável em cache** e não perceber mudanças feitas por outra thread imediatamente.
<!--SR:!2025-08-23,7,252-->



Na programação orientada a objetos, a herança é uma técnica de abstração que permite categorizar as classes de objetos sob certos critérios, especificando-se as características dessas classes. As classes que são vinculadas pormeiode relacionamentos de herança formam uma hierarquia de herança. Na linguagem de programação Java, o relacionamento de herança é definido pela palavra-chave
a)static.
b)extends.
c)public.
d)new.
e)this.
?
b).
<!--SR:!2025-09-05,17,305-->



Por *default* as interfaces Java são protegidas?
?
Todas as interfaces por default são **abstratas públicas**.
<!--SR:!2025-09-05,17,305-->




Por *default* os métodos Java são públicos?
?
Todas as interfaces por default são **default**, sim, tem um nível de proteção só pro default.
![[java-classes.png]]
<!--SR:!2025-09-05,17,305-->


O que significa *polimorfismo* em programação?
?
É a alteração do comportamento de um mesmo método dentro da própria classe, ou em alguém que herda da classe.
<!--SR:!2025-09-01,15,292-->



Quais são os dois tipos de polimorfismo?
?
Polimorfismo de **sobrecarga** (overloading, Polimorfismo Estático)
class A {
    void imprime(int x) {
        System.out.println(x);
    }
    void imprime(String s) {
        System.out.println(s);
    }
}
ou
Polimorfismo de **sobrescrita** (overriding, Polimorfismo Dinâmico)
class A {
    void fala() {
        System.out.println("A fala");
    }
}
class B extends A {
    @Override
    void fala() {
        System.out.println("B fala");
    }
}
<!--SR:!2025-08-28,9,261-->






O polimorfismo ocorre quando a mesma operação é construída em uma mesma classe ou quando o método da subclasse sobrepõe-se ao métododasuperclasse.
?
Quando alguém diz **“o polimorfismo ocorre quando a mesma operação é construída em uma mesma classe”**, o que na verdade quer dizer é **polimorfismo por sobrecarga (overloading)**. Quando ele diz "**a mesma operação**" presume-se que existe mais de uma definição para o mesmo método dentro da classe.
<!--SR:!2025-09-01,15,292-->





Qualquer objeto pode ser utilizado para tratar exceções?
?
Somente as classes que estendem Throwable (pacote java.lang) direta ou indiretamente podem ser utilizadas com o tratamento de exceção.
class MinhaClasse {}
try {
    // código
} catch (MinhaClasse e) {  // ❌ Não compila,
e.g. MinhaClasse não estende Throwable
}
<!--SR:!2025-09-01,15,292-->





Quais são os 5 tipos de estados possíveis para uma thread em Java (Estou desconsiderando o estado 'novo')?
?
1. Executável
2. Espera
3. Espera sincronizada
4. Bloqueado
5. Terminado
<!--SR:!2025-08-28,11,272-->



O que uma thread em 'executável' está fazendo em Java?
?
Uma nova thread inicia seu ciclo de vida no estado novo.Ela permanece nesse estado até que o programa inicie a thread, oqueacolocanoestadoexecutável. Considera-se que uma thread no estado executável está executando sua tarefa.
<!--SR:!2025-09-01,15,292-->

O que uma thread em 'espera' está fazendo em Java?
?
Uma thread entra no estado **espera** quando precisa aguardar outra thread concluir uma tarefa. Ela só retorna ao estado executável quando é **notificada** pela outra thread para continuar a execução.
<!--SR:!2025-08-28,12,272-->


O que uma thread em 'espera sincronizada' está fazendo em Java?
?
- Uma thread entra em **espera sincronizada** quando espera por um **intervalo de tempo específico** ou por uma notificação de outra thread, o que ocorrer primeiro.
- É útil para tarefas periódicas, como backups, evitando consumo desnecessário de processador.
<!--SR:!2025-09-05,17,305-->


O que uma thread em 'bloqueado' está fazendo em Java?
?
- Uma thread vai para o estado **bloqueado** quando tenta executar uma tarefa que **não pode ser concluída imediatamente**, como uma operação de E/S.
- Ela só volta para executável quando a tarefa termina. Enquanto está bloqueada, **não consome processador**, mesmo se houver CPU disponível.
<!--SR:!2025-09-05,17,305-->



O que é uma Coleção em Java?
?
Uma API do java com objetos um pouco mais complexos para um programador usar. Por exemplo, vc quer usar um vetor, mas n quer implementar td? Ora bolas, utilize um **ArrayList**!
<!--SR:!2025-08-25,7,265-->





Um programador Java precisa utilizar um **array unidimensional dinâmico** para armazenar números inteiros e decide importar a classe `java.util.ArrayList`.
A declaração da referência ao array que ele deverá utilizar é:
a) `ArrayList<int> arr;`
b) `ArrayList<int>[] arr;`
c) `ArrayList<int> arr[];`
d) `ArrayList<Integer> arr[];`
e) `ArrayList<Integer> arr;`
?
Resposta é a e). Meio zuado vc n poder usar <int> né? Mas assim, a classe se chama Integer, entao acho que ate que faz sentido?
<!--SR:!2025-09-05,17,305-->



O que é a Streams API do Java?
?
A **Streams API** do Java é um recurso introduzido no **Java 8** que permite **processar coleções de forma declarativa e funcional**, facilitando operações como filtragem, transformação, agregação e paralelização de dados.
ex:
List<Integer> numeros = List.of(1, 2, 3, 4, 5);
int soma = numeros.stream()
                  .filter(n -> n % 2 == 0) // pega apenas os pares
                  .mapToInt(n -> n)
                  .sum(); // soma dos pares
System.out.println(soma); // saída: 6
<!--SR:!2025-08-28,11,272-->






Quando a mensageria é utilizada com linguagem Java, as requisições são processadas exclusivamente de forma síncrona.
?
Os sistemas de mensageria permitem que você acople livremente sistemas heterogêneos, enquanto fornece também confiabilidade, transações e muitos outros recursos. Ao contrário dos sistemas baseados em um padrão de Chamada de Procedimento Remoto (RPC), o sistema de mensageria usa principalmente um padrão de passagem de mensagem assíncrona sem relação entre pedidos e respostas. Ou seja, o serviço é realizado de forma assíncrona, o que torna a questão incorreta.
<!--SR:!2025-09-03,15,305-->




Java é uma linguagem construída a partir de um legado das linguagens C e C++. No entanto, ela apresenta características únicas que a diferem das demais, como: a saída de seu compilador não gera um código executável e, sim, um bytecode.
?
![[java-pipeline.png]]
<!--SR:!2025-09-04,16,305-->






Uma expressão lambda é usada principalmente para definir a implementação procedural de uma interface associativa.
?
ERRADO. essa merda desse CESPE fica inventando merda de nomezinho pra te confundir. mas se vc souber que interface associativa significa interface ABSTRATA, (pq é assim que chama de verdade) fica de boa. n tem sentido ter uma interface procedural (com corpo) na merda de um interface "associativa". vai se fuder cespe
<!--SR:!2025-08-28,7,285-->




![[q1.png]]
?
![[ans1.png]]
<!--SR:!2025-08-28,10,285-->





Considere a compilação de um ou mais programas por meio da linha de comando, num ambiente Java. Nesse caso, o comando que está corretamente formado para esse fim é:
a) compile teste.java –type java
b) java teste.java
c) javac *.java
d) jvm Teste1.java teste2.java
e) parse java teste.java
?
c). nao confunde com a b PORRA. é JAVA COMPILER mermao
<!--SR:!2025-09-05,17,305-->



int[ ][ ] multi = new int[ 5 ][ 10 ]; Assinale o código que exibe corretamente um elemento de cada linha desse array.
a) for (int i = 0; i < 5; i++)  System.out.println(multi[i][0]); ;
b) for (int i = 0; i < 10; i++) { System.out.println(multi[i,1]); };
c) for (int i = 0; i <= 5; i++) { System.out.println(multi[i,0]); };
d) for (int i = 0; i <= multi.length; i++) { System.out.println(multi[1,i]); };
e) for (int i = 1; i < multi[0].length; i++) { System.out.println(multi[i,1]); };
?
Letra A.
<!--SR:!2025-09-05,17,305-->



Sobre construtores (constructors), no contexto da linguagem Java, analise as afirmativas a seguir.
I. Os construtores devem ser declarados como private.
II. Uma interface não pode ter um construtor.
III. Uma classe abstrata pode ter um construtor.
Está correto o que se afirma em
a) I, somente.
b) II, somente.
c) III, somente.
d) I e II, somente.
e) II e III, somente.
?
Letra E.
Pessoal, o item II está perfeito! A interface só declara métodos e constantes. Ela não implementa! Uma classe abstrata pode ter um ou mais construtores. O item IIl também está correto: Embora não seja possível criar objetos de uma classe abstrata, em uma hierarquia de classes o construtor de uma subclasse chama (explícita ou implicitamente) o construtor da superclasse. Como uma classe abstrata deve, necessariamente, ter subclasses, a classe abstrata **precisa** ter um construtor. Já, o item I está incorreto: Construtores podem ter qualquer modificador de acesso: private, protected ou public.
<!--SR:!2025-08-31,12,285-->



![[q2.png]]
?
Essa questão é um pouco mais avançada pois trata do do tipo PreparedStatement e conn. Um PreparedStatement é um objeto que representa uma instrução SQL pré-compilada. Uma instrução SQL é pré-compilada e armazenada em um objeto PreparedStatement. Esse objeto pode ser usado para executar com eficiência essa instrução várias vezes. Às vezes, é mais conveniente usar um objeto PreparedStatement para enviar instruções SQL ao banco de dados. Esse tipo especial de instrução é derivado da classe mais geral, Statement, que você já conhece. Se você deseja executar um objeto Statement muitas vezes, geralmente reduz o tempo de execução para usar um objeto PreparedStatement. A principal característica de um objeto PreparedStatement é que, diferentemente de um objeto Statement, ele recebe uma instrução SQL quando é criado. A vantagem disso é que, na maioria dos casos, essa instrução SQL é enviada imediatamente ao DBMS, onde é compilada. Como resultado, o objeto PreparedStatement contém não apenas uma instrução SQL, mas uma instrução SQL que foi pré-compilada. Isso significa que quando o PreparedStatement é executado, o DBMS pode apenas executar a instrução SQL PreparedStatement sem ter que compilá-lo primeiro. A ideia é preparar as querys do SQL para armazenamento no banco de dados. O tutorial da Oracle diz que nós devemos usar a interrogação para inserir na tabela cliente (?,?,?,?,?,?,?). Portanto o gabarito é a letra B.
<!--SR:!2025-09-05,17,305-->





No método do Post de uma servlet Java, deseja-se receber um parâmetro de um campo de nome renda contido em um formulário HTML, converter o valor recebido deste campo para número real e armazená-lo em uma variável chamada renda. A instrução correta para realizar esta tarefa é
a) long renda = Long.parseLong(request.getParameter("renda"));
b) double renda = parseDouble(request.getParameter("renda"));
c) double renda = request.getParameter("renda").toDouble();
d) double renda = Double.parseDouble(request.getParameter("renda"));
e) number renda = parseNumber(request.getParameter("renda"));
?
O método parseDouble() da classe Java Double é um método embutido em Java que retorna um novo double inicializado com o valor representado pela String especificada, como feito pelo método valueOf da classe Double. A sintaxe é: public static double parseDouble(String s). Parâmetros: Aceita um único parâmetro obrigatório que especifica a string a ser analisada. Tipo de retorno: Retorna um valor double representado pelo argumento string. A questão, entre parênteses, usaremos request.getParameter("renda"), de forma a pegar o valor recebido no método post. A resposta da questão é a letra D: double renda = Double.parseDouble(request.getParameter("renda"))
<!--SR:!2025-08-29,10,285-->









Na orientação a objetos uma classe abstrata é construída para ser um
modelo para classes derivadas e na sua construção há algumas restrições. Assim, considere a
classe abstrata abaixo, criada na Linguagem Java.
     public abstract class Calcula {
            private static final double VALOR=10;
            public abstract double soma(double n1, double n2);
            public abstract void exibeResultado( );
            protected abstract double soma(double n1, double n2, double n3);
            private abstract int multiplica(double n1, int n2);
            private double multiplica(double n1, double n2){return n1*n2;}
            public Calcula( ) { }
     }
A instrução que NÃO é permitida nessa classe é
a) private abstract int multiplica(double n1, int n2);
b) public abstract void exibeResultado( );
c) public Calcula( ) { }
d) private static final double VALOR=10;
e) private double multiplica(double n1, double n2){return n1*n2;}
?
Vai se fuder nessa porra de classe aba: 😂 Eu entendo sua frustração — muita gente sai da primeira aula de orientação a objetos com a impressão errada de que “classe abstrata = tudo abstrato”.por isso eu tinha marcado a E. Mas se vc pensar na real nao tem o MIINMO de sentido a letra A (que é o gabarito). porra, se eu tenho um METODO ABSTRATO porque CARALHOS ele pode ser privado???? sendo que só a merda da classe pode usar??? o intuito inteiro da porra do abstrato é outra classe bebê utilizar.
<!--SR:!2025-09-05,17,305-->





System.Out.Println(null, n[1]); ou System.out.println(n[1])?
?
A segunda.
<!--SR:!2025-09-04,16,305-->




No método conectar podem ser lançadas duas exceções que o Analista de Informática deseja que sejam tratadas não no interior do método, mas sim por quem o chamar. Para que isso seja permitido, deve-se inserir o comando
a) try na linha abaixo da declaração do método e catch (DataBaseException, SQLQueryException) abaixo do comando return 1.
b) throws ClassNotFoundException, SQLException na linha de declaração do método.
c) Exception ClassNotFoundException, SQLException na linha de declaração do método.
d) try na linha abaixo da declaração do método e catch (ClassNotFoundException, SQLException) abaixo do comando return 1.
e) throws DataBaseException, SQLQueryException na linha de declaração do método.
?
Para realizar um tratamento de exceção da forma que é solicitado, ou seja, não no interior do método, mas sim por quem o chamar, podemos usar o throws na assinatura do método com a exceção. O correto é utilizar a sintaxe: **tipo_retorno nome_metodo() throws tipo_exceção_1, ..., tipo_exceção_n**. Assim, é possível utilizar a alternativa B: throws ClassNotFoundException, SQLException. Por que devemos usar o ClassNotFoundException? Porque há na classe um Class.forName que é um dos métodos básicos em que essa exceção pode ocorrer. As outras são: findSystemClass da classe ClassLoader e loadClass também da classe ClassLoader. Ademais, devemos usar o SQLException porque há uma conexão ao banco de dados na classe.
**Gabarito: Letra B**
<!--SR:!2025-09-04,16,305-->



Em java, os métodos não podem ter os modificadores protected ou private.
?
Pessoal, aqui vamos analisar cada alternativa! A alternativa ‘a’ diz que os métodos não podem ter os modificadores protected ou private, o que está completamente correto! Vimos em aula que em geral, as interfaces são compostas basicamente de um conjunto de assinaturas de métodos públicos e abstratos. Ou seja, os métodos das interfaces são públicos!
Ate que essa porra faz um sentido. mano imagina se essa MERDA pudesse ser privada? tu n ia conseguir chamar nenhum metodo de uma classe privada na main, na verdade a main teria q ser da classe privada, oq n faz nenhjum sentido.
<!--SR:!2025-08-29,10,285-->



Em java, uma interface pode herdar de mais de uma interface.
?
Em Java, **interfaces podem estender várias outras interfaces** (herança múltipla de interfaces).
interface A {}
interface B {}
interface C extends A, B {}
<!--SR:!2025-09-02,15,301-->


Em java, uma interface pode ser instanciada diretamente por meio de uma instrução
?
Interfaces **não podem ser instanciadas diretamente**; só classes concretas (ou classes anônimas) que as implementam podem ser instanciadas.
interface Animal {
    void makeSound();
}
// Not allowed: Main.java:21: error: Animal is abstract; cannot be instantiated
// Animal a = new Animal(); // ❌
Animal a = new Animal() {  // ✅ anonymous class
    public void makeSound() {
        System.out.println("Meow");
    }
};
a.makeSound();
<!--SR:!2025-08-28,7,265-->


Em java, uma interface pode possuir apenas assinaturas de métodos públicos e protegidos
?
- Métodos abstratos de interface **são implicitamente `public abstract`**.
- Não pode ter `protected` abstrato numa interface.
<!--SR:!2025-08-31,12,285-->





Um programador foi instruído pelo seu gerente a implementar, em Java, uma classe MemoriaCalculoVenda que implementasse a interface MemoriaCalculo, já criada pela organização e que representa as exigências da organização para classes que implementam memórias de cálculo. Nesse cenário, com que fragmento de código o programador deve começar, de forma correta, a implementação da classe?
a) class MemoriaCalculoVenda extends MemoriaCalculo
b) class MemoriaCalculoVenda implements MemoriaCalculo
c) class MemoriaCalculoVenda imports MemoriaCalculo
d) class MemoriaCalculoVenda inherits MemoriaCalculo
e) class MemoriaCalculoVenda uses MemoriaCalculo
?
Pessoal, a palavra-chave implements indica que a classe MemoriaCalculoVenda está se comprometendo a implementar todos os métodos da interface MemoriaCalculo. A interface define um "contrato" que especifica os métodos que a classe deve implementar, mas não fornece as implementações reais desses métodos. A classe MemoriaCalculoVenda deve fornecer as implementações reais para todos os métodos da interface MemoriaCalculo. Caso tenha restado alguma dúvida a respeito das demais alternativas, vamos juntos comigo entender por que elas estão erradas. A: A palavra-chave extends é usada para herança, não para implementação de interfaces.
**Gabarito: Letra B**
<!--SR:!2025-09-04,16,305-->





Admita que as duas classes Java a seguir pertençam ao pacote default e ocupem arquivos separados
public class Va
{
	private int a=0,b=2,c=4;
	private static int sb;
	public Va() { a*=2; b*=3; c*=4; }
	public Va(int x) { this(); sb+=x; }
	{
		sb*=2; a+=1; static
	}{
		sb+=8;
	}
	public void print() { System.out.print(a+b+c+sb); }
}
public class Main { public static void main(String[] args) { new Va(1).print(); } }
Qual a ordem de cada operação?
?
public class Va
{
	private int a=0,b=2,c=4; (primeiro a exectuar)
	private static int sb;
	public Va() { a*=2; b*=3; c*=4; } (quarto)
	public Va(int x) { this(); sb+=x; } (quinto e final)
	{
		sb*=2; a+=1; static (terceiro)
	}{
		sb+=8; (segundo a executar)
	}
	public void print() { System.out.print(a+b+c+sb); }
}
Letra E.
<!--SR:!2025-09-05,17,305-->