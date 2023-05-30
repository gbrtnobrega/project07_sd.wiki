# Introdução

Em fevereiro de 1978, os cientistas da computação Ron **R**ivest, Adi **S**hamir e Leonard **A**dleman apresentaram um novo algoritmo de criptografia que tinha o intuito de substituir os métodos de criptografia existentes, com fortes implicações em, mas que não se restringem a, sistemas de correio eletrônico (ainda em sua infância, à época) e de transferência de fundos eletrônicos.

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

A criptografia é o meio padrão de tornar uma comunicação privada. O remetente ```codifica``` cada mensagem antes de transmiti-la ao destinatário. O receptor (mas nenhuma pessoa não autorizada) conhece a função de decifração apropriada para aplicar à mensagem recebida para obter a mensagem original. Um intruso que ouve a mensagem transmitida será capaz de ler apenas lixo (o texto cifrado) sem sentido para ele, pois ele não sabe como descriptografá-lo.

Dois usuários podem estabelecer comunicação privada entre si ```através de um canal de comunicação inseguro```. Cada usuário envia sua chave de criptografia para o outro. Depois todas as mensagens são cifradas com a chave de criptografia do destinatário, como no sistema de chave pública. Um intruso ouvindo o canal não consegue decifrar nenhuma mensagem, pois não é possível derivar as chaves de descriptografia das chaves de criptografia. 

## Assinaturas

Para que o correio eletrônico possa, satisfatoriamente, substituir correio em papel, uma mensagem eletrônica deve ser possível de ser "assinada". O destinatário de uma mensagem assinada deve ter a prova de que a mensagem foi originada pelo remetente.

Uma assinatura eletrônica deve ser dependente da mensagem **E** do signatário. Caso contrário, o destinatário poderia modificar a mensagem antes de mostrar o par mensagem-assinatura a um juiz. Ou ele poderia anexar a assinatura a qualquer mensagem, já que é impossível detectar o "recortar e colar" eletrônico.

### Exemplo prático

Como o usuário Foo poderia enviar a Bar uma mensagem "assinada" $M$ em um sistema criptográfico de chave pública? Ele primeiro calcula sua "assinatura" S para a mensagem M usando I)a: S = D~(M). (Decifrar uma mensagem não cifrada "faz sentido" pela propriedade (d) de um sistema criptográfico de chave pública: cada mensagem é o texto cifrado para alguma outra mensagem.) Ele então criptografa S usando EA (para privacidade) e envia o resultado EA(S) para Bar. Ele não precisa enviar M também; pode ser calculado a partir de S. Bar primeiro descriptografa o texto cifrado com DA para obter S. Ela sabe quem é o suposto remetente da assinatura (neste caso, Foo); isso pode ser fornecido, se necessário, em texto simples anexado a S. Ela então extrai a mensagem com o procedimento de criptografia do remetente, neste caso F-u (disponível no arquivo público): M= F~(S). Ela agora possui um par mensagem-assinatura (M, S) com propriedades semelhantes às de um documento em papel assinado. Foo não pode mais tarde negar ter enviado esta mensagem a Bar, já que ninguém mais poderia ter criado S = DB (M). Bar pode convencer um "juiz" de que Eu(S) = M, então ela tem a prova de que Foo assinou o documento. Claramente, Bar não pode modificar M para uma versão diferente de M', pois então ela teria que criar a assinatura correspondente S' = I~(M') também. Portanto, Bar recebeu uma mensagem "assinada" por Foo, que ela pode "provar" que ele enviou, mas que ela não pode modificar. (Também não pode falsificar a assinatura dele para qualquer outra mensagem.)

# Referências bibliográficas

* Rivest, R. L., Shamir, A., e Adleman, L. (1978). A method for obtaining digital signatures and public-key cryptosystems. Communications of the ACM, Volume 21 (Issue 2): 120–126.

* Milanov, E (2009). The RSA Algorithm.

