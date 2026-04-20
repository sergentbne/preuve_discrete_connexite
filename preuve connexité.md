$$
\begin{align} \\
A = \left[
\begin{array}{cc}
a_{1,1} &a_{2,1}  & \dots \\
1_{1,2} & a_{2,2} & \dots \\
\dots & \dots &  a_{n,n} \\
\end{array} \\
\right]\\
\end{align}
$$

donc $n$ est taille de la matrice.
Puisque $n$ est la taille de la matrice, il est possible de dire que le graphe à $n$ sommets.
Puisque la marche la plus longue possible dans un graphe (*orienté ou pas*), est forcément égal à tous les sommets dans le graphe, la longueur jusqu'à auquel il faut calculer la matrice d'adjacence est donc aussi égale à $n$. 

Donc

$$
B= \sum_{k=1}^n A^n
$$

si un élément est égal à zero, ça veux dire qu'il pas accessible depuis un autre point dans le graphe. Selon la définition, ça veux donc dire que le graphe n'est pas connexe.

$$
\begin{align}
\prod_{i \in B} i> 0 \implies A \text{ est connexe}
\end{align}
$$

