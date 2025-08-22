

O que é ACID?
?
São uma série de propriedades que os BD's devem respeitar:
As propriedades ACID são: Atomicidade, Consistência, Isolamento e Durabilidade.
<!--SR:!2025-08-23,7,268-->




O que é um dicionário de banco de dados?
?
A definição/descrição do banco de dados fica armazenada no próprio banco de dados na forma de  um catálogo ou dicionário de dados – esses dados sobre o banco de dados são chamados de
metadados.
<!--SR:!2025-08-25,11,288-->



O modelo conceitual, que reflete uma estrutura simplificada do banco de dados, é responsável por registrar como os dados estão armazenados no sistema de gerenciamento de banco de dados (SGBD). V ou F?
?
F. O modelo conceitual não depende do SGBD escolhido! Então como ele vai registrar como eles são armazenados? Mas eu entendo que talvez a ideia geral esteja certa? do comando
<!--SR:!2025-08-25,11,288-->


O que é independência física dos dados?
?
Significa que o esquema (modelo) conceitual não depende do modelo interno (eg. se vc quiser trocar seu hardware, nao precisa se preocupar em trocar seu modelo conceitual, visto que ele INDEPENDE do seu hardware)
<!--SR:!2025-08-30,10,268-->



O que significa uma transação num Banco de Dados?
?
Transação é qualquer operação de adicionar;excluir;modificar no seu BD.
<!--SR:!2025-08-25,11,288-->


O que quer dizer que transações PRECISAM ser atômicas, no contexto de BD?
?
Quer dizer que: pra que nao ocorram erros de leitura suja ou deadlocks, cada transação deve ser INTEIRAMENTE realizada ou NADA realizada.
<!--SR:!2025-08-25,11,288--> 



Existem 4 tipos de bloqueios dentro de um SGBD. Quais são esses bloqueios?
?
bloqueio **compartilhado**-> permite que mais de uma pessoa acesse o dado
Bloqueios **binários** –> bloqueado e desbloqueado
Bloqueio **exclusivo** é sinônimo de bloqueio compartilhado
Bloqueio em **duas fases** é pq ele tem uma fase de crescimento (do numero de bloqueios) e liberação(do n de bloqueios)
**conservador**-> espera todos pararem para liberar
**basico**-> libera de pouco a pouco (n impede deadlock ou leituras sujas)
<!--SR:!2025-08-25,6,248-->



O qq um administrador de Banco de Dados faz?
?
é um papel técnico. gerencia **como** o BD vai funcionar. tecnologias e tudo mais
<!--SR:!2025-08-24,10,288-->


Oq q um ADministrador de dados faz?
?
Um papel mais *business related*. Como usar o dados para coisas estratégicas de uma empresa.
<!--SR:!2025-08-27,12,270-->


Quais são os três tipos de níveis dentro de uma arquitetura SPARC?
?
![[arquitetura-3-niveis.PNG]]
<!--SR:!2025-08-24,10,288-->




Quais são os três tipos de modelos de um SGBD?
?
![[projetos-BD.PNG]]
<!--SR:!2025-08-26,12,288-->


# Quais são os tipos de BD existentes? são 7
?
![[Tipos-BD.PNG]]
<!--SR:!2025-08-22,5,228-->





Dentro da Arquitetura SPARC, qual a diferença de se dizer, por exemplo:
- nível físico <-> esquema físico?
?
nível-> estão NA VIDA REAL armazenados
esquema-> abstração de como estão armazenados.
Estupido mas vc ja errou isso.
<!--SR:!2025-08-26,12,288-->



A informação armazenada do catálogo do Sistema Gerenciador de Banco de Dados (SGBD), que possui a estrutura de cada arquivo, o tipo e o formato de armazenamento de cada item de dados, é chamada de?
?
Metadados. As informações do catálogo são dados sobre os próprios dados (estrutura, tipo, formato, etc), logo são chamadas de metadados.
<!--SR:!2025-08-26,12,288-->




Em um banco de dados, é necessária a abstração dos dados, de tal forma que o usuário não se importe com a forma como eles estão armazenados. V ou F?
?
Abstração é a retirada/redução de detalhes. Um banco de dados abstrai a complexidade de como os dados estão efetivamente armazenados. Em outras palavras, o usuário não se preocupa com a maneira como os dados estão fisicamente armazenados – ele se preocupa apenas com os valores dos dados em si. Gabarito: Correto
<!--SR:!2025-08-24,10,288-->



