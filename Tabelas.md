![](https://raw.githubusercontent.com/uecetex/uecetex/master/imagens/exemplo-ilustracao-tabela.png)

```tex
\begin{table}[h!]
    \renewcommand{\arraystretch}{1.8}	
    \centering
    \caption{\label{tab:exemplo-1} Modelo de Tabela}		
    \IBGEtab{}{
        \begin{tabular}{lcccc}
            \toprule
            \textbf{Áreas} & \textbf{UNESP} & \textbf{UNICAMP} & \textbf{USP} & \textbf{Total} \\
            \midrule
            Interdisciplinar & 2 & 2 & 2 & 6 \\
            Biológicas e da Saúde & 2 & 2 & 2 & 6 \\
            Exatas e Tecnológicas & 2 & 2 & 2 & 6 \\
            Humanas e Artes & 2 & 2 & 2 & 6 \\
            \midrule
            Total & 8 & 8 & 8 & 24 \\
            \bottomrule
        \end{tabular}
    }{
        \fonte{Elaborado pelo autor}
    }
\end{table}
```