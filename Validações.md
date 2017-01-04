Você pode fazer dois tipos de validações, a validação do formato do CEP e a verificação da existência do CEP. Nos dois casos você pode passar o CEP por parâmetro, ele estando formatado ou não, mas o parâmetro deve ser passado como String. Os dois métodos retornam um valor booleano, com o resultado da verificação, se as informações passadas forem válidas retornará `true`.

**Exemplos de validação**

``` c#
bool saida = DotCEP.Validacoes.VerificarValidadeDoCep("70160-900")
```

``` c#
bool saida = DotCEP.Validacoes.VerificarValidadeDoCep("70160900")`
```

Nesse caso a saida dos dois será `true`, pois os dois são válidos.


***


**Exemplos de verificação de existência**

``` c#
bool PrimeiraSaida = DotCEP.Validacoes.VerificarExistenciaDoCEP("70160-900");
```

``` c#
bool SegundaSaida  = DotCEP.Validacoes.VerificarExistenciaDoCEP("70160-901");
```

A primeira saida será `true` e a segunda sera `false`, pois apesar do segundo CEP ser válido ele não existe.
