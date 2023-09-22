`import java.util.Scanner

fun main() { val scanner = Scanner(System.in)

`println("Digite seu nome:")`
`val nome = scanner.nextLine()`

`println("Olá, $nome! Digite o primeiro número:")`
`val numero1 = scanner.nextDouble()`

`println("Digite o segundo número:")`
`val numero2 = scanner.nextDouble()`

val resultado = numero1 + numero2

`println("A soma de $numero1 e $numero2 é igual a $resultado")`
}`

O primeiro comando usado foi `main()`, Tudo o que você quer que seu programa faça deve ser colocado dentro desta função.

`Scanner(System.in):` Esta linha cria um objeto Scanner, Ele é usado para capturar dados inseridos pelo usuário.

`println("Digite seu nome:"):` Esse código exibe uma mensagem na tela, pedindo ao usuário que digite seu nome.

`val nome = scanner.nextLine():` Esta linha lê a entrada do usuário usando o Scanner e armazena o nome inserido na variável nome.

`println("Olá, $nome! Digite o primeiro número:"):` Esta linha exibe uma mensagem de saudação ao usuario usando o nome escolhido e ao mesmo tempo solicita que o mesmo digite o primeiro número.

`val numero1 = scanner.nextDouble():` Esta linha lê o primeiro número inserido pelo usuário usado o Scanner e o armazena na variável numero1.

`println("Digite o segundo número:"):` Esta linha solicita ao usuário que digite o segundo número.

`val numero2 = scanner.nextDouble():` Esta linha lê o segundo número inserido pelo usuário e o armazena na variável numero2.

val resultado = numero1 + numero2: Aqui, calculamos a soma dos dois números e armazenamos o resultado na variável resultado.

`'println("A soma de $numero1 e $numero2 é igual a $resultado"):` Por fim, esta linha exibe a soma dos números na tela, utilizando os valores de numero1, numero2 e resultado. O $ é usado para incorporar os valores das variáveis nas strings.
