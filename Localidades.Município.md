##Informações de municípios brasileiros##

### Listagem dos estados brasileiros

**Informações disponíveis**

> * **Código**
> * **Código Estado**
> * **Nome**


Você pode executar essa busca de dois modos:

1. Sem passar parâmetros que retornará todos os municípios brasileiros.

1. Passando por parâmetro a UF(Unidades federativas do Brasil) do estado, isso retornará todos os municípios dele.

**Exemplo**

```c#
List<DotCEP.Localidades.Municipio> Lista = DotCEP.Localidades.Municipio.ObterListaDeMunicipio(DotCEP.UF.RS);

foreach (var item in Lista)
{
	Console.WriteLine("\nCódigo:{0} \rCódigo Estado:{1} \rNome:{2}", item.Codigo, item.CodigoEstado, item.Nome);
}
```
Saída: [Resultado](https://gist.github.com/CristianoRC/092b8b3610d628dba95675260298a042)


***

### Obtenção do código do município

Para a obtenção do código do município você precisar passar duas informações por parâmetro, o nome e  a UF do seu estado, deve ser passado essas duas informações, pois no Brasil Uma em cada 11 cidades do país tem uma homônima.

```c#
DotCEP.Localidades.Municipio.ObterCodigoDoMunicipio("Bom Jesus",DotCEP.UF.PI)
```

Saída: `4302303`


***

### Informações de um município

Passando o código ou o nome do município a saída será a mesma.

**Na segunda opção, é necessário passar também a UF do estado.**

```c#
DotCEP.Localidades.Municipio municipioBase = new DotCEP.Localidades.Municipio();

municipioBase = DotCEP.Localidades.Municipio.ObterInformacoesDoMunicipio(4314407);

ou

municipioBase = DotCEP.Localidades.Municipio.ObterInformacoesDoMunicipio("Pelotas",DotCEP.UF.RS);

```

```c#
Console.WriteLine(String.Format("{0} {1} {2}", municipioBase.Codigo, municipioBase.CodigoEstado, municipioBase.Nome));
```

Saída: `4314407 43 Pelotas`

***
### Nome do município

Passando o código do município ele retornará o seu nome.

```c#
DotCEP.Localidades.Municipio.ObterNomeDoMunicipio(3550308)
```

Saída: `São Paulo`