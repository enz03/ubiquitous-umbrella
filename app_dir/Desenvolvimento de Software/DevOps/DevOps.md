
Qual o principal objetivo da 'mentalidade' DevOps?
?
Almeja criar um ambiente de desenvolvimento rápido e flexível.
<!--SR:!2025-08-22,10,286-->

Quais os principios de DevOps? (são 6)
?
1. Crie um processo repetível e confiável para entrega de software
2. Automatize tudo que for possível
3. Mantenha tudo em um sistema de controle de versões
4. Se um passo causa dor, execute-o com mais frequência e o quanto antes (Um exemplo disso é a prática de Integração Contínua, em que o código é integrado regularmente para evitar problemas de integração no futuro.)
5. Concluído significa pronto para entrega
6. Todos são responsáveis pela entrega do software
<!--SR:!2025-09-13,26,286-->

Quais as etapas do ciclo de vida de um produto de software em DevOps?
?
1. Planejamento (oq vc vai fazer?)
2. Codificação (Como escrever o código fonte?)
3. Construção (Como eu buildo oq vc fez?)
4. Teste (Todos os casos de testes foram respeitados?)
5. Lançamento
6. Implantação (Como subir isso em prd?)
7. Operação (Como manter vivo?)
8. Monitoramento (Alarmes estao de boa?)
<!--SR:!2025-08-23,11,274-->

O que é integração contínua?
?
Com a Integração Contínua (CI), novo código é frequentemente integrado no ramo principal do projeto, mesmo que não esteja pronto para entrar em produção. Isso permite que outros desenvolvedores tenham conhecimento da existência desse código e evitem conflitos futuros de integração.
![[CI.PNG]]
<!--SR:!2025-08-28,15,294-->

O que é deployment contínuo?
?
O desenvolvedor desenvolve e testa o código em sua máquina local. Ele realiza um commit e o servidor de CI executa novamente o build e os testes de unidade. Algumas vezes por dia, o servidor de CI realiza testes mais abrangentes nos novos commits que ainda não foram colocados em produção. Isso inclui testes de integração, testes de interface e testes de desempenho. Se todos os testes forem aprovados, os commits são imediatamente colocados em produção, e os usuários já podem interagir com a nova versão do código.
![[CD-CI.PNG]]
<!--SR:!2025-08-27,14,294-->

O que é entrega contínua (em DevOps)?
?
Na Entrega Contínua, cada alteração feita pelos desenvolvedores é considerada pronta para ser lançada imediatamente. Eles trabalham com essa mentalidade, mas a liberação para os usuários finais não acontece automaticamente. É necessária a aprovação de alguém que está no comando, como um gerente de projetos ou de lançamentos. Essa pessoa decide quando as alterações serão disponibilizadas aos usuários. Essa decisão pode ser influenciada por estratégias da empresa ou pelo mercado em que o sistema está inserido.
![[CD-CI.PNG]]
<!--SR:!2025-08-29,16,294-->

O que e o Ansible? pra q serve?
?
O Ansible é uma ferramenta de TI de código aberto para gerenciar, automatizar, configurar servidores e, implantar aplicativos, a partir de uma localização central. Ele utiliza sua própria linguagem declarativa baseada em YAML para descrever as configurações do sistema e as tarefas que precisam ser executadas nos servidores. Essa linguagem de script é fácil de entender e permite a automação de tarefas em várias máquinas. Com o Ansible, você pode automatizar várias tarefas, como a configuração de servidores, provisionamento de infraestrutura, implantação de aplicativos e muito mais. Ele facilita o gerenciamento e a manutenção da infraestrutura, permitindo que você defina as configurações desejadas e as aplique de maneira consistente em diferentes ambientes.
<!--SR:!2025-08-23,11,286-->

Cite 2 tecnologias de Integração Contínua em DevOps
?
- **Jenkins**
- **GitLab CI/CD**
![[tools.PNG]]
<!--SR:!2025-08-22,10,286-->

