# O que é

Tabela é uma forma não discursiva de apresentar informações, das quais o dado numérico (estatístico ou quantitativo) se destaca como informação central (formato aberto nas laterais), diferenciando-se do quadro, pois este é usado para dados descritivos e/ou nominais (formato fechado).

Elaborada conforme a ordem em que as tabelas aparecem no texto, onde cada item deve ser acompanhado do respectivo nome que o designa e do número da página. Conforme a NBR 14724 (ABNT, 2011), as tabelas são regidas segundo a norma de apresentação tabular do IBGE (1993).

Se você quer adicionar um quadro, <a href="https://github.com/uecetex/uecetex/wiki/Quadro">acesse aqui</a>.

# Exemplo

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