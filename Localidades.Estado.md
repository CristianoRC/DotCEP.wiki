##Informações de estados Brasileiros##

### Listagem dos estados brasileiros

**Informações disponíveis**

> * **Código**
> * **Sigla**
> * **Nome**

**Exemplo**

`List<DotCEP.Localidades.Estado> lista = DotCEP.Localidades.Estado.ObterListaDeEstados();`

`foreach (var item in lista)`
          
 `Console.WriteLine(String.Format("\nCódigo: {0} \rSigla: {1} \rNome: {2}",
					  item.Codigo, item.Sigla, item.Nome));`


Saida: [Resultado](https://gist.github.com/CristianoRC/f48212320d461f2030b8faa004ef26e1)

***
### Você pode buscar o nome, código e a sigla de um estado brasileiro  de uma forma fácil.

**Exemplos**

`DotCEP.Localidades.Estado.ObterNomeDoEstado(43)`

Saida:`Rio Grande do Sul`


***


`DotCEP.Localidades.Estado.ObterNomeDoEstado("SP")`

Saida:`Sao Paulo`


***


`DotCEP.Localidades.Estado.ObterCodigoDoEstado("RS")`

Saida:`43`


***


`DotCEP.Localidades.Estado.ObterSiglaDoEstado(43)`

Saida:`RS`


***


`DotCEP.Localidades.Estado.ObterSiglaDoEstado("Sao Paulo")`

Saida:`SP`