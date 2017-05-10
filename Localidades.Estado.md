**Informações disponíveis**

> * **Código**
> * **Sigla**
> * **Nome**

### Listagem dos estados brasileiros

**Exemplo**

```c#
DotCEP.Localidades.Estado.ObterListaDeEstados();
```

Saída: [Resultado](https://gist.github.com/CristianoRC/f48212320d461f2030b8faa004ef26e1)

***
### Você pode buscar o nome, código e a sigla de um estado brasileiro  de uma forma fácil.

**Exemplos**

```c#
DotCEP.Localidades.Estado.ObterNomeDoEstado(43)
```

Saída:`Rio Grande do Sul`


***

```c#
DotCEP.Localidades.Estado.ObterNomeDoEstado("SP")
```
Saída:`Sao Paulo`


***

```c#
DotCEP.Localidades.Estado.ObterCodigoDoEstado("RS")
```

Saída:`43`


***

```c#
DotCEP.Localidades.Estado.ObterCodigoDoEstado("Rio Grande do Sul")
```

Saída:`43`


***


```c#
DotCEP.Localidades.Estado.ObterSiglaDoEstado(43)
```
Saída:`RS`


***
```c#
DotCEP.Localidades.Estado.ObterSiglaDoEstado("Sao Paulo")
```
Saída:`SP`