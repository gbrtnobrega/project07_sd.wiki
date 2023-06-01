## Implementação própria de R.S.A.

Vejamos, agora, uma implementação própria de R.S.A. utilizando JavaScript, e um uso prático dessa mesma criptografia em um serviço de _chat_.

> Há um consenso geral quando o assunto é criptografia: implementar sua própria criptografia é, quase sempre, **uma péssima ideia**. O código escrito abaixo foi feito para fins de estudo, **não deve ser usado em um cenário real**.

### Função isPrime(num) - Verificação de número primo

![Função isPrime(num)](https://github.com/Teclaf25/project07_sd/blob/main/assets/func01.png)

Auto-explicativo. Função que verifica se um número é primo com base num algoritmo otimizado.

Se um número $num$ não for primo, ele pode ser fatorado em dois fatores $a$ e $b$:

$num = a * b$

$a$ e $b$ **não** podem ser ambos maiores que a raiz quadrada de n .Caso contrário, o produto $a * b$ seria maior que $\sqrt{num} * \sqrt{num} = num$. 

Portanto, em qualquer fatoração de $num$, **pelo menos um dos fatores** deve ser menor ou igual à raiz quadrada de $n$ e, se não conseguirmos encontrar nenhum fator menor ou igual à raiz quadrada, $num$ deve ser primo.

### Função gcd(a, b) - Verificação de M.D.C. (Máximo Divisor Comum) via algoritmo de Euclides

![Função gcd(a, b)](https://github.com/Teclaf25/project07_sd/blob/main/assets/func02.png)

Implementação do algoritmo de Euclides para verificação de M.D.C. 

Este algoritmo funciona da seguinte maneira:

* Divida $a$ por $b$ e obtenha o resto. Se o resto $r_{1}$ for zero, o MDC entre $a$ e $b$ é $b$.

* Se $r_{1}$ não for zero, divida $b$ por $r_{1}$ e obtenha o resto $r_{2}$. Se $r_{2}$ for zero, o MDC entre $a$ e $b$ é $r_{1}$.

* Se $r_{2}$ não for zero, divida $r_{1}$ por $r_{2}$ e obtenha o resto $r_{3}$. Se $r_{3}$ for zero, o MDC entre $a$ e $b$ é $r_{2}$.

.
.
.

* Se $r_{n}$ não for zero, divida $r_{n-1}$ por $r_{n}$ e obtenha o resto $r_{n+1}$. Se $r_{n+1}$ for zero, o MDC entre $a$ e $b$ é $r_{n}$.

### Função modInverse(e, phi) - Inverso multiplicativo, com o Algoritmo de Euclides Estendido

![Função modInverse(e, phi)](https://github.com/Teclaf25/project07_sd/blob/main/assets/func03.png)

Uma extensão do algoritmo de Euclides. Além de computar o m.d.c. de dois números, ele também calcula os coeficientes da identidade de Bézout: dois inteiros $x$ e $y$ de tal forma que...

$ax + by = mdc(a,b)$

### Função generateRSAKeys() - Geração das chaves pública e privada R.S.A.

![Função generateRSAKeys()](https://github.com/Teclaf25/project07_sd/blob/main/assets/func04.png)

Gera chaves R.S.A. a partir de dois números primos entre $100$ e $150$.

> Observação: o ideal é utilizar números primos com muitos dígitos, na casa das centenas, ou até mais. Implementamos valores baixos por questões de otimização e para mostrar o código rodando.

### Função encrypt(message, publicKey) - Criptografando a mensagem...

![Função encrypt(message, publicKey)](https://github.com/Teclaf25/project07_sd/blob/main/assets/func05.png)

### Função decrypt(encryptedMessage, privateKey) - Descriptografando a mensagem...

![Função decrypt(encryptedMessage, privateKey)](https://github.com/Teclaf25/project07_sd/blob/main/assets/func06.png)

Nas duas funções acima, note o uso de BigInt. Este tipo é feito especificamente para permitir operações com números extremamente grandes, acima de $2^{53}-1$, o limite do tipo `Number`.

### Função main() --- Hora de rodar

![Função main()](https://github.com/Teclaf25/project07_sd/blob/main/assets/func07.png)

Escolhemos a maior palavra da língua portuguesa para demonstrar o algoritmo rodando.

## Resultado:

![Resultado final](https://github.com/Teclaf25/project07_sd/blob/main/assets/func08.png)

Note que a mensagem cifrada é "lixo" aos olhos.  Os caracteres completamente estranhos e embaralhados fazem parte da codificação UTF-8.
