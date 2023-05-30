# Introdução

Em fevereiro de 1978, os cientistas da computação Ron **R**ivest, **A**di Shamir e Leonard **A**dleman apresentaram um novo algoritmo de criptografia que tinha o intuito de substituir os métodos de criptografia existentes, com fortes implicações em, mas que não se restringem a, sistemas de correio eletrônico (ainda em sua infância, à época) e de transferência de fundos eletrônicos.

Os algoritmos anteriores ao RSA, como o NBS (National Bureau of Standards), para serem usados em comunicações privadas, tinham a necessidade de uma outra transação privada, necessária para distribuir as chaves de criptografia e descriptografia correspondentes ao remetente e ao destinatário, respectivamente. Nestes algoritmos, um mensageiro privado é usado para transportar essa chave do remetente ao destinatário. O RSA, sendo um sistema criptográfico de chave pública, ```elimina por completo a necessidade de mensageiros privados```, como é mencionado no próprio artigo - "uma criptografia de chave pública". o que viabiliza um sistema de correio eletrônico rápido e barato.

## Como funciona

* Na criptografia de chave pública, cada usuário põe em um arquivo público um procedimento de criptografia _E_.
  * Ou seja, o arquivo público é um diretório que fornece o procedimento de criptografia de cada usuário. 

* O usuário mantém em segredo os detalhes de seu procedimento de descriptografia correspondente _D_. 

* Esses procedimentos têm as quatro propriedades a seguir: 

  * (a) Decifrar a forma cifrada de uma mensagem $M$ produz $M$. Formalmente, $D(E(M)) = 0$ . (I) 
  * (b) Tanto $E$ quanto $D$ são fáceis de calcular.
  * (c) Ao revelar publicamente $E$, o usuário não revela uma maneira fácil de calcular $D$. Isso significa que, na prática, apenas ele pode descriptografar mensagens criptografadas com $E$ ou calcular $D$ com eficiência.
  * (d) Se uma mensagem $M$ é primeiro decifrada e depois cifrada, $M$ é o resultado. Formalmente, $E(D(M)) = M$. (2)

Um procedimento de criptografia (ou descriptografia) geralmente consiste em um método geral e uma chave de criptografia. O método geral, sob o controle da chave, cifra uma mensagem M para obter a forma cifrada da mensagem, chamada de texto cifrado $C$. Todos podem usar o mesmo método geral; a segurança de um determinado procedimento dependerá da segurança da chave. Revelar um algoritmo de criptografia significa revelar a chave.

Quando o usuário revela $E$, ele revela um método muito ineficiente de calcular $D(C)$: testar todas as mensagens $M$ possíveis até encontrar uma tal que $E(M) = C$. Se a propriedade (c) for satisfeita, o número de tais mensagens a testar será tão grande que esta abordagem é impraticável.

Estas funções são chamadas de "apenas ida" porque são fáceis de calcular em uma direção, mas (aparentemente) muito difícil de calcular no sentido contrário. As funções inversas são de fato fáceis de computar uma vez certas informações privadas são conhecidas.

## Privacidade



## Assinaturas


# Referências bibliográficas

* Rivest, R. L., Shamir, A., e Adleman, L. (1978). A method for obtaining digital signatures and public-key cryptosystems. Communications of the ACM, Volume 21 (Issue 2): 120–126.

* Milanov, E (2009). The RSA Algorithm.

