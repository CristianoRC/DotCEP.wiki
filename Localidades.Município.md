.##Informações de municípios brasileiros##

### Listagem dos estados brasileiros

**Informações disponíveis**

> * **Código**
> * **Código Estado**
> * **Nome**


Você pode executar essa busca de dois modos:

1. Sem passar parâmetros que retornará todos os municípios brasileiros.

1. Passando por parâmetro o código do estado, isso retornará todos os municípios dele.

**Exemplo**

`List<DotCEP.Localidades.Municipio> Lista = DotCEP.Localidades.Municipio.ObterListaDeMunicipio(43);`

	foreach (var item in Lista)
	{
		Console.WriteLine("\nCódigo:{0} \rCódigo Estado:{1} \rNome:{2}", item.Codigo, item.CodigoEstado, item.Nome);
	}

Saida: [Resultado](https://gist.github.com/CristianoRC/092b8b3610d628dba95675260298a042)