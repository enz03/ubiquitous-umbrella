
# Quais são os três principais componentes em uma Arquitetura Java EE?
?
![[javaee-arquitetura.png]]

# O que significa EJB container?
?
*Enterprise Java Business* container. é o container da camada de negócios






# Quais são as camadas dentro de um aplicação em Java EE?
- **Camada do Cliente**: componentes rodam na Máquina Cliente;
- **Camada Web**: componentes rodam no Servidor Java EE;
- **Camada de Negócio**: componentes rodam no Servidor Java EE;
- **Camada EIS**: software roda no Servidor EIS.


# Em Java EE, qual o conceito de perfil?
?
Cada usuário tem requisitos diferentes, logo, faz sentido alocar recursos de maneira diferente pra cada um deles.
Isso é o 'perfil'. Cada 'perfil' recebe recursos de maneira diferente, de acordo com sua função no projeto




# O que é o Web Profile?
?
é um perfil subconjunto do Full profile ([[Java-2#O que é o Full Profile?]]) que tem menos recursos, com o intuito de criar páginas web leves.
Ele usa a plataforma **EJB 3.1 lite**, que não tem várias coisas que o full tem.




# O que é o Full Profile?
?
é um perfil com todas as funcionalidades de java. feito para uso mais geral. é mais pesado que o Web profile ([[Java-2#O que é o Web Profile?]]). 
usa EJB 3.1.




# Para que serve um arquivo .EAR file em Java?
?
**EAR-> Enteprise Application Archives**
Para implantar uma aplicação.


# Quais são os módulos dentro de um EAR file em Java?
Tem três módulos:
1. web module
2. *EJB* (Enterprise Java beans) module
3. Connector module


# Para que serve um arquivo .war, em Java?
?
**.war->Web Application Archives**
contém a página web inteira


# Para que serve um arquivo .jar, em Java?
?
**.jar->Java Application Archives**
contém a EJB aplicação e applets3 ([[Java#O que é um applet, em Java?]])



# Para que serve um arquivo .rar, em Java?
?
Cuidado para não confundir com .rar de zip no wi
Também chamado **Resource Adapter**, contém interfaces, classes, bibliotecas, etc.



# O que são common anotations?
?
Cada epecifiação Java tem anotações específicas do seu lançamento. Para evitar duplicações desnecessárias, existem algumas anotações comuns como javax.annotation.Generated: ou javax.annotation.Resource ou javax.annotation.Resources que servem para o praticamente o mesmo propósito em cada versão. 



# O que é um Servlet em Java?
?
Um **Servlet** é uma **classe Java** que estende as capacidades de servidores, permitindo responder a requisições usando o modelo **requisição-resposta**. Embora possa lidar com diversos tipos de requisição, é mais comumente utilizado para **aplicações web via HTTP**.
- **Ciclo de vida típico**:
    1. `init()` – inicialização do Servlet.
    2. `service()` – trata cada requisição, normalmente através de métodos como `doGet()` ou `doPost()`.
    3. `destroy()` – execução de tarefas de limpeza quando o Servlet é descarregado.[Wikipedia](https://en.wikipedia.org/wiki/Jakarta_Servlet?utm_source=chatgpt.com)[Baeldung on Kotlin](https://www.baeldung.com/intro-to-servlets?utm_source=chatgpt.com)[Wikipedia](https://pt.wikipedia.org/wiki/Servlet?utm_source=chatgpt.com)
- **Uso prático**: Servlets são frequentemente usados para processar formulários HTML, gerar conteúdo dinâmico (HTML, XML, JSON), lidar com sessões e integrar com bancos de dados.[Wikipedia](https://pt.wikipedia.org/wiki/Servlet?utm_source=chatgpt.com)[TutorialsPoint](https://www.tutorialspoint.com/servlets/index.htm?utm_source=chatgpt.com)

# O que são _JavaBeans_?
?
**JavaBeans** são componentes de software reutilizáveis escritos em Java, definidos por convenções claras para permitir manipulação automática por ferramentas e frameworks — como IDEs (desenvolvimento visual), JSP, entre outros


# O que é JSP, em Java?
?
**JSP - > JAVA SERVER PAGES (JSP)**
é uma tecnologia em java que permite que paginas web utilizem java nelas por meio de arquivos estáticos de texto (igual Servlets [[Java-2#O que é um Servlet em Java?]]).
essa tecnologia (obviamente) usa linguagem java para tratamento de exceções, modificadores de acesso e blablabla.

# Porque alguém utilizaria um JSP
?
é uma boa pergunta.
Com vc sabe, o intuito dessa tecnologia é separar o conteúdo que pode ser dinâmico (assim como servelets [[Java-2#O que é um Servlet em Java?]] fazem) da sua apresentação. a ideia de usar essa tecnologia é que é bem mais simples que usar do que usar beans ([[Java-2#O que são _JavaBeans_?]]) 



# O que um objeto do tipo _request_ faz?

?  
Objeto do tipo `HttpServletRequest` que contém a informação do pedido HTTP.
`String nome = request.getParameter("nome");`


# O que um objeto do tipo _response_ faz?
?  
Objeto do tipo `HttpServletResponse` que contém a resposta HTTP que vai ser enviada ao cliente. Não é usado com frequência.
`response.setContentType("text/html"); response.getWriter().println("Olá, mundo!");`


# O que um objeto do tipo _pageContext_ faz?
?  
Objeto do tipo `PageContext` que contém informações de contexto para execução da página.
`pageContext.setAttribute("mensagem", "Bem-vindo!");`


# O que um objeto do tipo _application_ faz?
?  
Objeto do tipo `ServletContext` que permite compartilhar informações entre todos os componentes web da aplicação.
`application.setAttribute("contador", 1);`


# O que um objeto do tipo _out_ faz?
?  
Objeto da classe `JspWriter` que permite imprimir para o response através do método `println`.
`<% out.println("Exibindo texto na página JSP"); %>`

# O que um objeto do tipo _config_ faz?
?  
Objeto do tipo `ServletConfig` da página JSP.
`String valor = config.getInitParameter("parametroExemplo");`

# O que um objeto do tipo _page_ faz?
?  
Sinônimo do operador `this` do objeto `HttpJspPage`. Não é usado com frequência.
`<% page.toString(); %>`

# O que um objeto do tipo _session_ faz?
?  
Objeto do tipo `HttpSession` que guarda informações da sessão de um usuário específico entre múltiplas requisições.
`session.setAttribute("usuario", "Enzo");`



# O que um objeto do tipo _exception_ faz?
?  
Objeto do tipo `Throwable` que é resultante de uma situação de erro numa página JSP.
`<% exception.printStackTrace(out); %>`




# O que uma declaração em JSP faz? como é escrita?
?
**declara** variáveis. 
**Como identificar?**
tem um sinal de '!' depois do '%'
`<%! public final static String[] estacoes = {"Primavera", "Verão", "Outono", "Inverno"} %>`


# Expressões em JSP terminam em ;
?
Incorreto, não se termina a expressão com ponto-e-vírgula!

# O que uma expressão JSP faz? qual sua sintaxe?
?
Expressões JSP retornam valores dinamicamente na página, no lugar da expressão.
**Como identificar?**
tem um sinal de '=' depois do '%'
`<%= idade = idade + 1 %>`
`<%= "Esse é seu aniversário de " + idade + "anos" %>`


# É uma boa prática de programação utilizar scriptlets?
?
Não. Veja que o código JAVA fica completamente embaralhado em apresentação e conteúdo.
Isso prejudica a reutilização de código e a legibidade.
📌 Exemplo ruim (scriptlet):
`<% if (session.getAttribute("usuario") != null) { %>    <p>Bem-vindo, <%= session.getAttribute("usuario") %>!</p> <% } %>`
📌 Exemplo recomendado (EL + JSTL):
`<c:if test="${not empty usuario}">    <p>Bem-vindo, ${usuario}!</p> </c:if>`


# O que Scriptlet em JSP?
?
Scriptlets são quase a mesma coisa que Expressões JSP. 
A diferença é que eles lançam direto na tela o conteúdo dentro do parenteses
**Como identificar?**
não tem nada depois do '%':
//Scriptlets JSP 
`<%! String mensagem = "Bem vindo!"; %> <% out.println(mensagem); %>`

# Como são escrito comentários em JSP?
?
Engualizinho HTML e MARKDOWN
Assim:
`<%-- Comentário JSP --%> // Em HTML, seria: <!-- oi -->`


# O que são ações em JSP?
?
Ações permitem acessar e alterar regras de negócio por meio das propriedades de JavaBeans.
**a sintaxe é assim:**
`<jsp: useBean id="user" scope="session" type="org.apache.struts"/>`
Alguns exemplos:
▪ jsp:include: usada para inserir conteúdo dinâmico em tempo de solicitação;
▪ jsp:forward: usada para redirecionar requisições para outra Página JSP;
▪ jsp:param: usada para passar parâmetros para outra Ação JSP;
▪ jsp:useBean: usada quando se deseja invocar/instanciar um JavaBean5 
▪ jsp:plugin: usada para executar e mostrar um objeto (Ex: Applet) no browser.
▪ jsp:setProperty: usada para setar o valor da propriedade de um JavaBean;
▪ jsp:getProperty: usada para recuperar o valor da propriedade de um JavaBean.




# O que são diretivas em JSP?
?
Definem procedimento para  a compilação do programa. são as instruções que o servlet roda quando a página é compilada.


# O que a diretiva 'page' faz em JSP?
?
define **atributos** de configuração da Página JSP.
`<%@ page import = "java.swing.*" %>`



# O que a diretiva 'taglib' faz em JSP?
?
`<%@ taglib uri = "http://serlets.com/testes" prefix = "ops" %>`




# O que a diretiva 'include' faz em JSP?
?
`<%@ include file = "teste.jsp" %>`




# Quais são as três diretivas principais em uma Servlet em JSP?
?
1. page [[Java-2#O que a diretiva 'page' faz em JSP?]]
2. include[[Java-2#O que a diretiva 'include' faz em JSP?]]
3. taglib[[Java-2#O que a diretiva 'taglib' faz em JSP?]]


# Qual a sintaxe para diretivas em JSP?
?
essa:
`<%@ oi seu pai tem boi? %>`

# O que o atributo _buffer_ faz em uma página JSP?
?  
Especifica o modelo de buffering da saída padrão. 
se tiver buffer ele enche e aí só quando tiver o flush ele manda para o navegador. sem buffer ele só manda direto
`<%@ page buffer="16kb" %>`



# O que o atributo _autoFlush_ faz em uma página JSP?
? 
Controla o comportamento da saída padrão da servlet (se o buffer enche, ele limpa ou lança exceção).  
`<%@ page autoFlush="true" %>`



# O que o atributo _contentType_ faz em uma página JSP?
?  
Define a codificação de caracteres e o media type (MIME).  
`<%@ page contentType="text/html; charset=UTF-8" %>`


# O que o atributo _errorPage_ faz em uma página JSP?
?  
Define a URL de outro JSP para o qual a requisição será redirecionada em caso de exceção. 
é um bool que representa a informção de se url atual é  que recebe os erros de outras páginas
`<%@ page errorPage="erro.jsp" %>`


# O que o atributo _isErrorPage_ faz em uma página JSP?
?  
Indica se a página JSP pode atuar como página de erro.  
`<%@ page isErrorPage="true" %>`


# O que o atributo _extends_ faz em uma página JSP?
?  
Especifica uma superclasse a ser estendida pela servlet gerada.  
`<%@ page extends="com.meuProjeto.MinhaClasseBase" %>`


# O que o atributo _import_ faz em uma página JSP?
?  
Especifica uma lista de pacotes ou classes importadas.  
`<%@ page import="java.util.*,java.text.SimpleDateFormat" %>`


# O que o atributo _info_ faz em uma página JSP?
?  
Define uma string de informação que pode ser acessada pelo método `getServletInfo()`.  
`<%@ page info="Página de Exemplo JSP" %>`


# O que o atributo _isThreadSafe_ faz em uma página JSP?
?  
Define se a servlet é capaz de atender múltiplas solicitações simultâneas.  
`<%@ page isThreadSafe="true" %>`


# O que o atributo _language_ faz em uma página JSP?
?  
Define a linguagem de programação utilizada na página.  
`<%@ page language="java" %>`


# O que o atributo _session_ faz em uma página JSP?
?  
Especifica se a página JSP participa de sessões HTTP.  
`<%@ page session="true" %>`


# O que o atributo _isELIgnored_ faz em uma página JSP?
?  
Especifica se expressões EL (Expression Language) serão ignoradas. 
`<%@ page isELIgnored="false" %>`


# O que o atributo _isScriptingEnabled_ faz em uma página JSP?
?  
Determina se elementos de script (como `<% %>`) são permitidos.  
`<%@ page isScriptingEnabled="true" %>`



# O que é JSPEL em java?
?
**JSPEL -> Java Expression Language**
Ain... é que código java é tãããããããããão difícil sabe....
😔👉👈
aí os webdev's precisam de alguma coisinh mais simpleszinha sabe
Então ao invés de escrever código raiz alfa em java:
`<jsp:setProperty name="cubo" property="perimetro" value="120"/>`
Eles escrevem assim, de um jeito betinha:
`<jsp:setProperty name="cubo" property="aresta" value="10"/>`
`<jsp:setProperty name="cubo" property="perimetro" value="${12*cubo.aresta}"/>`
**tl;dr** Jspel aceita lógica dentro dele e facilita os BETINHAS escreverem código para páginas web



# O que é o arquivo TLD em JSP?
?
O **TLD (Tag Library Descriptor)** é o **arquivo XML** que descreve uma biblioteca de tags/funções para o JSP.  
Ele é o que o `taglib` ([[Java-2#O que a diretiva 'taglib' faz em JSP?]]) vai **apontar/importar**.
🔹 **O que o TLD faz?**
- Diz quais **tags personalizadas** e **funções EL** estão disponíveis.
- Define o **prefixo** que você vai usar no JSP.
- Mapeia funções Java (`public static`) para serem chamadas dentro do EL.
🔹 **Exemplo de TLD (`funcoes.tld`):**
`<?xml version="1.0" encoding="UTF-8"?> <taglib xmlns="http://java.sun.com/xml/ns/javaee"         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"         ...`
🔹 **No JSP:**
`<%@ taglib prefix="util" uri="http://meus-funcs" %> ${util:maiusculo("olá mundo")}`
👉 Ou seja:
- O **TLD** descreve e registra a função.
- O **taglib** importa essa biblioteca pro JSP.


# JSPEL permite funções e métodos dentro dele?
?
Sim! 
Você pode chamar **funções Java** dentro de expressões EL, mas:
- O método precisa ser **`public static`**;
- Ele deve estar **mapeado em um Tag Library Descriptor (TLD)**; ([[Java-2#O que é o arquivo TLD em JSP?]])
- Depois, é usado com a diretiva `taglib`.
🔹 Exemplo de uso em JSP:
`<%@ taglib prefix="util" uri="http://meus-funcs" %> ${util:maiusculo("olá mundo")}`
🔹 Exemplo da função em Java:
`public class Funcoes {    public static String maiusculo(String txt) {       return txt.toUpperCase();    } }`
👉 Assim o JSPEL fica mais poderoso, mas sem perder a simplicidade.