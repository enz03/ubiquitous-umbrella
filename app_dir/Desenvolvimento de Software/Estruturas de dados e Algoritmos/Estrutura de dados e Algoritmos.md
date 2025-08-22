Faça a leitura em pré-ordem da árvore:
![[q1.png]]
?
![[pre-ordem1.png]]
<!--SR:!2025-08-26,16,296-->

Faca a Leitura em pos-ordem dessa arvore:
![[q1.png]]
?
![[ans2.PNG]]
<!--SR:!2025-08-25,15,296-->

Faca a Leitura em in-ordem (in-order) dessa arvore:
![[q1.png]]
?
![[ans3.PNG]]
<!--SR:!2025-08-19,7,276-->

O que quer dizer um grafo (fortemente) conectado?
?
Todo nó é acessível de qualquer outro nó
<!--SR:!2025-08-21,15,290-->

O que quer dizer um grafo regular?
?
Todo nó tem mesmo grau
<!--SR:!2025-08-19,10,276-->

O que quer dizer uma árvore estritamente binária?
?
Todo nó tem grau 0 ou 2.
<!--SR:!2025-08-26,16,296-->

O que quer dizer uma árvore completamente binária?
?
Todas folhas tem a mesma altura.
<!--SR:!2025-08-17,11,270-->

O que são árvores AVL?
?
Árvores em que a diferença entre as folhas é <= 1.
<!--SR:!2025-08-20,14,290-->

Um valor a ser armazenado em uma tabela Hash pode usar uma chave já existente?
?
Geralmente sim.
<!--SR:!2025-08-25,15,296-->

A função pilha.push() adiciona um item no final da pilha. (Certo ou Errado)
?
Errado. Pilha não tem fim seu bobao.
<!--SR:!2025-08-24,14,296-->

Como funciona o Bubble sort?
?
https://visualgo.net/en/sorting


Como funciona Selection Sort?
?
sempre só pega o menor numero e taca no final do array sorteado
https://visualgo.net/en/sorting


Como funciona Insertion Sort?
?
é um bubble sort invertido, basicamente se é menor que o numero atual vai trocando
https://visualgo.net/en/sorting


Como funciona o Quick sort?
?
1. ultimo elemento(pode ser o primeiro tambem) é o pivot
2. seja i=j=0 até n do tamanho da lista
3. se a[pivot]>a[i]; i++;
4. se a[pivot]<=a[j] i++;j++; swap a[i] e a[j]!
5. quando chegar no final, o pivot vai estar no meio
6. faça 1, 2, 3, 4 com os dois subarrays
https://www.youtube.com/watch?v=WprjBK0p6rw


Como funciona Merge Sort?
?
Dividir pra conquistar
1. divide o array em 2 recusivamente ate chegar em 1
2. compara o array de um lado com o outro e adiciona no array que é a soma dos dois do jeito certo
3. faz a mesma coisa pro outro lado
4. repete o passo 2
5. 
https://visualgo.net/en/sorting


Como funciona Shell Sort?
?
1. faça gap = n/2
2. fassa a[i+gap] > a[i] swap;até que a[i-gap]<0. basicamente iterando sobre o array de 0 ate o  n gap que vc esta
https://www.youtube.com/watch?v=qzXAVXddcPU


Como funciona o Heap Sort?
?
1. faça uma arvore da esquerda pra direita com os valores
2. faça que o pai de um nó sempre seja maior que os dois filhos
3. troca o ultimo nó pela raiz. retira a folha (que era a raiz)
4. faca os passos 1 e 2 com a raiz até ela virar uma folha ou algum lugar do meio
https://www.youtube.com/watch?v=Q1yi1eaqN7I


**Qual o pior caso do Bubble Sort?**  
?  
O(n²) (array em ordem decrescente).



**Qual o pior caso do Selection Sort?**  
?  
O(n²).


**Qual o melhor caso do Selection Sort?**  
?  
O(n²) (mesmo já ordenado).



**Qual o melhor caso do Bubble Sort?**  
?  
O(n) (array já ordenado, se implementado com flag de trocas).



**Qual o melhor caso do Insertion Sort?**  
?  
O(n) (array já ordenado).


**Qual o caso médio do Quick Sort?**  
?  
O(nlog⁡n).


**Qual a complexidade de espaço do Quick Sort?**  
?  
O(log⁡n)(recursão).


**Qual o pior caso do Merge Sort?**  
?  
O(nlog⁡n).


**Qual a complexidade de espaço do Merge Sort?**  
?  
O(n) (arrays auxiliares).


**Qual o pior caso do Shell Sort?**  
?  
Entre O(n^3/2) e O(n²), depende da sequência de gaps.


**Qual o pior caso do Heap Sort?**  
?  
O(nlog⁡n).


**Qual o caso médio do Heap Sort?**  
?  
O(nlog⁡n).


**Qual o melhor caso do Heap Sort?**  
?  
O(nlog⁡n).

#Estrutura-de-dados

