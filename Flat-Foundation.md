\subsubsection*{One dimensional case}

The maximum eccentricity of P without uplifting of the foundation is obtained for the following soil pressure distribution:

\begin{figure}[H]
    \centerline{\includegraphics[width=.9\paperwidth]{Figures_Solutions/S_Flat Foundation_Solutions_Fig.1.jpg}}
\end{figure}

Thus, $x_{P,max} = \frac{a}{2} - \frac{a}{3} = \frac{a}{6}$ and the condition of no uplift is fulfilled when $x_P \in \left[ -\frac{a}{6}, \frac{a}{6}\right]$.

\subsubsection*{Two dimensional case}

The eccentric axial load is statically equivalent to a centred axial force and two bending moments.

\begin{figure}[H]
    \centerline{\includegraphics[width=.9\paperwidth]{Figures_Solutions/S_Flat Foundation_Solutions_Fig.2.jpg}}
\end{figure}

The soil pressure resulting from each of the 3 forces ($P$, $M_x$ and $M_y$) are as follows.

\begin{figure}[H]
    \centerline{\includegraphics[width=.8\paperwidth]{Figures_Solutions/S_Flat Foundation_Solutions_Fig.3.jpg}}
\end{figure}

\begin{itemize}
    \item $\sigma_P = -\frac{P}{a \cdot b}$
    \item $M_x = \frac{1}{2} \cdot \sigma_{M_x} \cdot \frac{b}{2} \cdot a \cdot \frac{2 \cdot b}{3} = \frac{1}{6} \cdot \sigma_{M_x} \cdot b^2 \cdot a$, therefore, $\sigma_{M_x} = \frac{6 \cdot M_x}{b^2 \cdot a}$
    \item $M_y = \frac{1}{2} \cdot \sigma_{M_y} \cdot \frac{a}{2} \cdot b \cdot \frac{2 \cdot a}{3} = \frac{1}{6} \cdot \sigma_{M_y} \cdot a^2 \cdot b$, therefore, $\sigma_{M_y} = \frac{6 \cdot M_y}{a^2 \cdot b}$
\end{itemize}

For $x_P>0$ and $y_P>0$, the first corner to uplift would be corner A. The contact stress at this point is:
\[\sigma_A = -\sigma_P + \sigma_{M_x} - \sigma_{M_y} = \frac{P}{a\cdot b} + \frac{6 \cdot M_x}{b^2 \cdot a} + \frac{6 \cdot M_y}{a^2 \cdot b} = -\frac{P}{a \cdot b} + \frac{6 \cdot P \cdot y_P}{b^2 \cdot a} + \frac{6 \cdot P \cdot x_P}{a^2 \cdot b}\]

The maximum eccentricity for which the foundation just does not lift up is reached when $\sigma_A=0$, that is to say when:
\[-\frac{P}{a \cdot b} + \frac{6 \cdot P \cdot y_P}{b^2 \cdot a} + \frac{6 \cdot P \cdot x_P}{a^2 \cdot b} = 0\]
or when:
\[-1 + \frac{6 \cdot y_P}{b} + \frac{6 \cdot x_P}{a} = 0\]

The function $\frac{y_P}{b} + \frac{x_P}{a} = \frac{1}{6}$ is represented below. Note that it was derived for only $x_P>0$ and $y_P>0$. The space is symmetrical about the $x$ and $y$ axes. 

\begin{figure}[H]
    \centerline{\includegraphics[width=.9\paperwidth]{Figures_Solutions/S_Flat Foundation_Solutions_Fig.4.jpg}}
\end{figure}