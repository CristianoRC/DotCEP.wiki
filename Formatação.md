Você pode formatar o seu CEP ele estando como String ou uint, basta utilizar a função `formatacao.FormatarCEP()`.
Você passa por parâmetro o valor do CEP e ele retorna um CEP já formatado em formatdo de String, mas se você passar um CEP já formatado ou que não sejá um CEP válido a função ira retornar o mesmo valor que você passou por parâmetro.

**Exemplos**

**`String saida = Formatacao.FormatarCEP(70160900);`**

**`String saida = Formatacao.FormatarCEP("70160900");`**

A saida vai ser: "70160-900".

Mas se você passar um valor como 701609001 ou "701609001", a função retornará o mesmo valor passado por parâmetro, ou seja o mesmo 701609001.