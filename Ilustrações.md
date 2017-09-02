# O que é

Ilustração é uma designação genérica de imagem, que ilustra ou elucida um texto. São consideradas ilustrações:

* [Desenho](https://github.com/uecetex/uecetex/wiki/Desenho)
* [Esquema](https://github.com/uecetex/uecetex/wiki/Esquema)
* [Fluxograma](https://github.com/uecetex/uecetex/wiki/Fluxograma)
* [Fotografia](https://github.com/uecetex/uecetex/wiki/Fotografia)
* [Gráfico](https://github.com/uecetex/uecetex/wiki/Gráfico)
* [Mapa](https://github.com/uecetex/uecetex/wiki/Mapa)
* [Organograma](https://github.com/uecetex/uecetex/wiki/Organograma)
* [Planta](https://github.com/uecetex/uecetex/wiki/Planta)
* [Quadro](https://github.com/uecetex/uecetex/wiki/Quadro)
* [Retrato](https://github.com/uecetex/uecetex/wiki/Retrato)
* [Figura](https://github.com/uecetex/uecetex/wiki/Figura)
* [Imagem](https://github.com/uecetex/uecetex/wiki/Imagem)
* [Foto](https://github.com/uecetex/uecetex/wiki/Foto)

*Clique no tipo de ilustração que você desenha inserir no seu texto para ver o código em latex que você deve utilizar.*

# Lista de Ilustrações

Segundo o manual da biblioteca, cada tipo de ilustração pode ter uma lista própria. No entanto, dependerá da quantidade de items. Você pode imprimir separadamente cada lista usando os seguintes comandos:

```tex
\imprimirListaDeDesenhos
\imprimirListaDeEsquemas
\imprimirListaDeFluxogramas
\imprimirListaDeFotografias
\imprimirListaDeGraficos
\imprimirListaDeMapas
\imprimirListaDeOrganogramas
\imprimirListaDePlantas
\imprimirListaDeRetratos
\imprimirListaDeFiguras
\imprimirListaDeImagens
\imprimirListaDeFotos
```
O documento fala também que se tiver um número pequeno de itens a serem listados, de vários tipos diferentes de ilustrações, deve-se escolher um título geral (LISTA DE ILUSTRAÇÕES). Para isso, você deve usar o seguinte código e adaptar para o seu trabalho

```tex
\newcommand{\imprimirListaDeIlustracoes}{ %
    \renewcommand{\desenholistname}{Lista de Ilustra\c{c}\~oes}
    \renewcommand{\fotolistname}{}
    \listofdesenhos
    \listoffotos
    \pagebreak
}
```
Primeiro você deve apagar o nome das listas e deixar somente o nome da ilustração mais acima. Depois você deve chamar o comando para imprimir as listas:

```tex
\imprimirListaDeIlustracoes
```