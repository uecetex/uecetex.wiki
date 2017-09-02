![](https://raw.githubusercontent.com/uecetex/uecetex/master/imagens/exemplo-ilustracao-quadro.png)

```tex
\begin{quadro}[h!]	
    \centering
    \renewcommand{\arraystretch}{1.8}
    \caption{\label{tab:exemplo-1}  Definições e Características da Biblioteca Eletrônica, Digital e Virtual}		
    \IBGEtab{}{
        \begin{tabular}{|c|p{10cm}|}
            \hline
            \textbf{Título da Biblioteca} & \textbf{Definição e Característica}  \\
            \hline
            Biblioteca Eletrônica & A biblioteca eletrônica é o termo que se refere ao sistema no qual os processos básicos da biblioteca são de natureza eletrônica, o que implica ampla utilização de computadores e de suas facilidades na construção de índices on-line, busca de textos completos e na recuperação e armazenagem de registros. A biblioteca eletrônica se direcionará para ampliar o uso de computadores  na armazenagem, recuperação e disponibilidade de informação, podendo envolver-se em projetos para a digitalização de livros.\\
            \hline
            Biblioteca Digital & A informação que ela contém 	existe apenas na forma digital, podendo	residir em meios diferentes de armazenagem, como as memórias eletrônicas (discos magnéticos e óticos). Desta 	forma, a biblioteca digital não contém livros na forma convencional e a informação pode ser acessada, em locais específicos e remotamente, por meio de redes de computadores.\\
            \hline
        \end{tabular}
    }{
        \fonte{Elaborado pelo autor}
    }
\end{quadro}
```