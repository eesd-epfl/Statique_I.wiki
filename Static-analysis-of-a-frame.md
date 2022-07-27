\subsection*{1}

If we look closely at this structure, we can see that the beam and the two columns can be analysed separately with regards to the moment and the shear force. This means that we can solve the three parts independently. Additionally, we propose to use the principle of superposition and calculate separately the internal forces diagrams for the distributed loads and the concentrated loads, summing up the diagrams in the end. The normal force diagram is left for later as it can be obtained quickly without using the principle of superposition.

First for the beam we obtain the following diagrams:

\begin{figure}[H]
    \centerline{\includegraphics[width=.7\paperwidth]{Figures_Solutions/L_Static analysis…_Solutions_Fig.1.jpg}}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=.7\paperwidth]{Figures_Solutions/L_Static analysis…_Solutions_Fig.3.jpg}}
\end{figure}

Then for the left-hand column:

\begin{figure}[H]
    \centerline{\includegraphics[width=.4\paperwidth]{Figures_Solutions/L_Static analysis…_Solutions_Fig.2.jpg}}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=.7\paperwidth]{Figures_Solutions/L_Static analysis…_Solutions_Fig.4.jpg}}
\end{figure}

For the right-hand beam:

\begin{figure}[H]
    \centerline{\includegraphics[width=.6\paperwidth]{Figures_Solutions/L_Static analysis…_Solutions_Fig.5.jpg}}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=.7\paperwidth]{Figures_Solutions/L_Static analysis…_Solutions_Fig.14.jpg}}
\end{figure}

Finally, we can sum up the bending moment and shear force diagrams. The normal force diagram is obtained by using the shear diagram. For each node — starting from the hinges and going down — we can use equilibrium of vertical forces. This gives us the normal force diagram in the columns. Using equilibrium of horizontal forces around the left-hand corner of the frame will give us the normal force inside the beam which is transmitted to the support at the right-hand corner of the frame.

\begin{figure}[H]
    \centerline{\includegraphics[width=.7\paperwidth]{Figures_Solutions/L_Static analysis…_Solutions_Fig.6.jpg}}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=.7\paperwidth]{Figures_Solutions/L_Static analysis…_Solutions_Fig.7.jpg}}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=.7\paperwidth]{Figures_Solutions/L_Static analysis…_Solutions_Fig.8.jpg}}
\end{figure}

\subsection*{2}
The deformed shape is obtained from the moment diagram. At the hinges, the right angle should not be conserved.

\begin{figure}[H]
    \centerline{\includegraphics[width=.7\paperwidth]{Figures_Solutions/L_Static analysis…_Solutions_Fig.12.jpg}}
\end{figure}

\subsection*{3}

If we remove the two hinges, we know that the frame will deform differently. We begin by drawing the deformed shape instinctively. The main difference is that the right angle will be conserved at the corners of the frame. This has an effect on the curvature and therefore on the moment diagram. We can consider that the shape of the moment diagram does not change but the values at the corners of the frame are not forced to 0. Using that, we can modify the moment diagram obtained previously and adapt it so it produces the deformed shape of the hyperstatic frame. 

\begin{figure}[H]
    \centerline{\includegraphics[width=.7\paperwidth]{Figures_Solutions/L_Static analysis…_Solutions_Fig.13.jpg}}
\end{figure}

\begin{figure}[H]
    \centerline{\includegraphics[width=.7\paperwidth]{Figures_Solutions/L_Static analysis…_Solutions_Fig.10.jpg}}
\end{figure}

\subsection*{4}

As we see in the deformed shape, the displacements both in the beam and in the column are smaller, the structure is working together rather than apart to transmit the bending moment which means that it becomes more rigid. Additionally, the effect of developing a negative moment at the corner of the frame is that the mid-span moment of the beam is reduced. This means that smaller cross-section dimensions or/and reinforcement for this beam can be chosen. In the columns however, the behaviour is not really improved. Overall, monolithic structures are preferred when using reinforced concrete as producing rigid corners is easier with this material than making hinges and the overall behaviour is much improved. 
