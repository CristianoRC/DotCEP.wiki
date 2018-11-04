![Logo](https://camo.githubusercontent.com/4b432b832c20bed64f9edfcb4b2d32a921e27e88/687474703a2f2f692e696d6775722e636f6d2f313258363332612e706e67)

**Documentação para versões 1.2.x**(Antiga): [Documentação](https://github.com/CristianoRC/DotCEP/wiki/Home-1.2.x)

wiki
============

 * [Consultas](https://github.com/CristianoRC/DotCEP/wiki/Consultas)
 * [Formatações](https://github.com/CristianoRC/DotCEP/wiki/Formata%C3%A7%C3%A3o)
 * [Localidades.Estado](https://github.com/CristianoRC/DotCEP/wiki/Localidades.Estado)
 * [Localidades.Município](https://github.com/CristianoRC/DotCEP/wiki/Localidades.Munic%C3%ADpio)
 * [Validações](https://github.com/CristianoRC/DotCEP/wiki/Valida%C3%A7%C3%B5es)
 * [UF](https://github.com/CristianoRC/DotCEP/wiki/UF)



***
### Instalação
Você pode instalar pelo console do Nuget pelo comando:
<h4><b><code>Install-Package DotCEP</code>

Ou você pode instalar diretamente pela ferremnta gráfica que está desponível para o Visual Studio ou Monodevelop, fazendo a pesquisa por DotCet.

**_IMPORTANTE!_**

O pacote irá criar uma pasta com nome DotCEP no diretório do seu projeto, que contém os arquivos necessários para o funcionamento dos dados de "localidades", contém um banco slqite com os dados de estados e municípios. Você deve copiar todos os arquivos que estão na pasta e colar nas pastas `bin/Debug` e `bin/Release` se for um projeto desktop, para projetos WEB basta colocar os arquivos no diretório raiz do projeto.