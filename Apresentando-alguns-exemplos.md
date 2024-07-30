O tradicional programa "Olá, Mundo!" é o ponto de partida para qualquer linguagem de programação:
```JAVA
public class OlaMundo {
    public static void main(String[] args) {
        System.out.println("Olá, mundo!");
    }
}
```
A explicação sobre esse código, linha a linha:

* public class OlaMundo: Declara uma classe pública chamada OlaMundo.
* public static void main(String[] args): É o método principal onde a execução do programa começa.
* System.out.println("Olá, mundo!");: Imprime a mensagem "Olá, mundo!" na console.

Variáveis e Tipos de Dados
```JAVA
public class Variaveis {
    public static void main(String[] args) {
        int idade = 25;
        double altura = 1.75;
        String nome = "João";
        char inicial = 'J';
        boolean isEstudante = true;

        System.out.println("Nome: " + nome);
        System.out.println("Idade: " + idade);
        // ... e assim por diante
    }
}
```
A explicação sobre as partes do código não apresentadas anteriormente: int: Número inteiro. double: Número de ponto flutuante. String: Sequência de caracteres. char: Um único caractere. boolean: Valor lógico (verdadeiro ou falso).

Operadores Aritméticos
```JAVA
public class Operadores {
    public static void main(String[] args) {
        int x = 10, y = 5;
        int soma = x + y;
        int subtracao = x - y;
        int multiplicacao = x * y;
        int divisao = x / y;
        int modulo = x % y; // Resto da divisão

        System.out.println("Soma: " + soma);
        // ... e assim por diante
    }
}
```
Estruturas Condicionais (if, else)
```JAVA
public class Condicionais {
    public static void main(String[] args) {
        int idade = 18;

        if (idade >= 18) {
            System.out.println("Você é maior de idade.");
        } else {
            System.out.println("Você é menor de idade.");   

        }
    }
}
```
A explicação sobre as partes do código não apresentadas anteriormente:

* if: Executa um bloco de código se a condição for verdadeira.
* else: Executa um bloco de código se a condição for falsa.

Estruturas de Repetição (for)
```JAVA
public class Lacos {
    public static void main(String[] args) {
        for (int i = 0; i < 10; i++) {
            System.out.println("Contador: " + i);
        }
    }
}
```
A explicação sobre as partes do código não apresentadas anteriormente:

* for: Repete um bloco de código um número determinado de vezes.

Um Exemplo Mais Completo: Calculadora Simples
```JAVA
import java.util.Scanner;

public class Calculadora {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Digite   
 o primeiro número: ");
        double num1 = scanner.nextDouble();

        System.out.print("Digite   
 o segundo número: ");
        double num2 = scanner.nextDouble();

        System.out.println("Escolha a operação: ");
        System.out.println("1. Soma");
        System.out.println("2. Subtração");   

        // ... outras opções

        int opcao = scanner.nextInt();

        double resultado;

        switch (opcao) {
            case 1:
                resultado = num1 + num2;
                break;
            // ... outros casos
            default:
                System.out.println("Opção inválida.");
        }

        System.out.println("Resultado: " + resultado);
    }
}
```
A explicação sobre as partes do código não apresentadas anteriormente:

* Scanner: Para ler a entrada do usuário.
* switch-case: Para realizar decisões com base em diferentes valores.