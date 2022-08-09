\documentclass[../Solutions.tex]{subfiles}
\graphicspath{{\subfix{Figures/}}}

\begin{document}

\subsection{Isostatic, hyperstatic systems, and mechanisms}

The first step to determine if a structure is isostatic or hyperstatic is always to verify that the system is not a mechanism. If it is not the case, the structure should then be dislocated and the connection and reaction forces externalised. 

Then, the number of unknowns can be counted (making sure that we count one unknown for both an action and a reaction in the case of connection forces). The number of equation can then be determined by counting 3 for beam elements and 1 for bars. 

Bars are drawn with a lighter line to distinguish them from the beams. When a bar is connected to a hinged support, it can be reduced to a rolling support with its reaction in the direction of the bar.

\subsection*{System 1}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.5\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.1.jpg}}
\end{figure}

\begin{itemize}
    \item 7 unknowns
    \item $3+3+1 = 7$ equations
    \item The system is isostatic
\end{itemize}

\subsection*{System 2}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.5\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.2.jpg}}
\end{figure}

\begin{itemize}
    \item 8 unknowns
    \item $3+3+3+1 = 10$ equations
    \item The system is hyperstatic with degree $10-8=2$
\end{itemize}

\subsection*{System 3}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.3.jpg}}
\end{figure}

\begin{itemize}
    \item 4 unknowns
    \item $3$ equations
    \item The system is hyperstatic with degree $4-3=1$
\end{itemize}

\subsection*{System 4}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.4.jpg}}
\end{figure}

\begin{itemize}
    \item 11 unknowns
    \item $3+3+3+1+1=11$ equations
    \item The system is isostatic
\end{itemize}

\subsection*{System 5}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.5.jpg}}
\end{figure}

\begin{itemize}
    \item 3 unknowns
    \item $3$ equations
    \item The system is isostatic
\end{itemize}

\subsection*{System 6}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.6.jpg}}
\end{figure}

\begin{itemize}
    \item 7 unknowns
    \item $6$ equations
    \item The system is hyperstatic with degree $7-6 = 1$
\end{itemize}

\subsection*{System 7}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.7.jpg}}
\end{figure}

\begin{itemize}
    \item 6 unknowns
    \item $3+3=6$ equations
    \item The system is isostatic
\end{itemize}

\subsection*{System 8}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.2\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.9.jpg}}
\end{figure}

It is a mechanism. The placement of the bars do not prevent lateral displacement of the structure.

\subsection*{System 9}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.10.jpg}}
\end{figure}

\begin{itemize}
    \item 9 unknowns
    \item $3+3+3=9$ equations
    \item The system is isostatic
\end{itemize}

\subsection*{System 10}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.11.jpg}}
\end{figure}

\begin{itemize}
    \item 4 unknowns
    \item $3$ equations
    \item The system is hyperstatic with degree $4-3=1$
\end{itemize}

\subsection*{System 11}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.12.jpg}}
\end{figure}

\begin{itemize}
    \item 9 unknowns
    \item $3+3+3=9$ equations
    \item The system is isostatic
\end{itemize}

\subsection*{System 12}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.13.jpg}}
\end{figure}

The system is a mechanism.

\subsection*{System 13}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.14.jpg}}
\end{figure}

\begin{itemize}
    \item 9 unknowns
    \item $3+3+3=9$ equations
    \item The system is isostatic
\end{itemize}

\subsection*{System 14}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.15.jpg}}
\end{figure}

\begin{itemize}
    \item 12 unknowns
    \item $3+3+3+3=12$ equations
    \item The system is isostatic
\end{itemize}

\subsection*{System 15}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.16.jpg}}
\end{figure}

\begin{itemize}
    \item 10 unknowns
    \item $3+3+3=9$ equations
    \item The system is hyperstatic with degree $10-9=1$
\end{itemize}

\subsection*{System 16}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.17.jpg}}
\end{figure}

We first consider the truss beam on the right-hand side as a solid element. 
\begin{itemize}
    \item 6 unknowns
    \item $3+3$ equations
    \item The system is isostatic externally
\end{itemize}

We check the internal isostaticity of the truss beam.
\begin{itemize}
    \item Number of bars: 9 (1 unknown per bar)
    \item Numbers of hinges: 6 (2 equations per hinge)
    \item $2\cdot6 -9= 3$. As we need 3 external forces for the equilibrium of the solid, the truss beam is internally isostatic.
\end{itemize}

\subsection*{System 17}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.18.jpg}}
\end{figure}

\begin{itemize}
    \item 10 unknowns
    \item $3+3+4(cable)=10$ equations
    \item The system is isostatic
\end{itemize}

\subsection*{System 18}

The system is clearly isostatic

\subsection*{System 20}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.19.jpg}}
\end{figure}

The system may be simplified to a system of beams. A mechanism is easily detectable.

\subsection*{System 21}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.20.jpg}}
\end{figure}

A mechanism is easily detectable.

\subsection*{System 22}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.21.jpg}}
\end{figure}

\begin{itemize}
    \item 21 unknowns
    \item $3\cdot7=21$ equations
    \item The system is isostatic
\end{itemize}

\subsection*{System 23}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.22.jpg}}
\end{figure}

A mechanism is easily detectable.

\subsection*{System 24}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.23.jpg}}
\end{figure}

\begin{itemize}
    \item 3 unknowns
    \item $3$ equations
    \item The system is isostatic
\end{itemize}

\subsection*{System 25}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.24.jpg}}
\end{figure}

\begin{itemize}
    \item 6 unknowns
    \item $3+3=6$ equations
    \item The system is isostatic
\end{itemize}

\subsection*{System 26}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.25.jpg}}
\end{figure}

\begin{itemize}
    \item 6 unknowns
    \item $6$ equations
    \item The system is isostatic
\end{itemize}

\subsection*{System 27}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.26.jpg}}
\end{figure}

A mechanism is easily detectable.

\subsection*{System 28}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.27.jpg}}
\end{figure}

\begin{itemize}
    \item 6 unknowns
    \item $3$ equations
    \item The system is hyperstatic with degree $6-3=3$
\end{itemize}

\subsection*{System 29}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.28.jpg}}
\end{figure}

\begin{itemize}
    \item 12 unknowns
    \item $3+3+3+1=10$ equations
    \item The system is hyperstatic with degree $12-10=2$
\end{itemize}

\subsection*{System 30}

\begin{figure}[H]
    \centerline{\includegraphics[width=0.8\paperwidth]{Figures_Solutions/E_Isostatic, hyperstatic…_Solutions_Fig.29.jpg}}
\end{figure}

\begin{itemize}
    \item 5 unknowns
    \item $3$ equations
    \item The system is hyperstatic with degree $5-3=2$
\end{itemize}

\subsection*{System 31}

The system is clearly isostatic externally. Internally:

\begin{itemize}
    \item Number of bars: 16 (1 unknown per bar)
    \item Numbers of hinges: 8 (2 equations per hinge)
    \item $2\cdot8 -16= 0$. As we need 3 external forces for the equilibrium of the solid, we miss 3 equations, the system is 3 times hyperstatic.
\end{itemize}

\subsection*{System 32}

The sytem is clearly three times hyperstatic internally and three times hyperstatic externally.

\subsection*{System 33}

The sytem is clearly two times hyperstatic.

\end{document}