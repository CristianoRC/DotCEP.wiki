Você pode formatar o seu CEP ele estando como String, basta utilizar a função `formatacao.FormatarCEP()`.
Você passa por parâmetro o valor do CEP e ele retorna um CEP já formatado em formatdo de String, mas se você passar um CEP já formatado ou que não seja um CEP válido a função ira retornar uma `String.Empty`.

**Exemplo**

```c#
**String saída = Formatacao.FormatarCEP("70160900");**
```

A saída vai ser: 70160-900.