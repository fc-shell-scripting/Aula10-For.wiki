# O que é Incremento?

Incremento é quando somamos (geralmente) 1 ao valor de uma variável. De uma forma geral:
```shell
variavel=1
variavel=(( $variavel + 1 ))
```
Mas, como executamos este tipo de código muitas vezes, existe um caminho mais simples:
```shell
variavel=1
(( $variavel++ ))
```
Algumas linguagens de programação aceitam o incremento para valores diferentes de 1, de uma forma mais simples, como _C#_, por exmeplo:
```csharp
// Código em c#, para comparação
int variavel = 1;
// Incremento normal
variavel++;
// Incremento de valor diferente de 1
variavel += 2;
```

# E decremento?
Funciona da mesma forma que o incremento, mas ele faz a subtração de 1 na variável:
```shell
variavel=1
(( $variavel-- ))
```