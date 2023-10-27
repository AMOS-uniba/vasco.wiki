### Class `RadialTransformer`



### Zenith alignment
$z = \arccos{ \left(\cos u \cos \varepsilon - \sin u \sin \varepsilon \cos b\right)}$

$a = E + \mathrm{atan2}\left(\sin b \sin u, \frac{\cos u - \cos \varepsilon \cos z}{\sin \varepsilon}\right)$
and $a$ is wrapped around to fit into the interval $\left[0, 2 \pi\right)$.

                    The inverse transformation is
                    \begin{equation}
                        \begin{aligned}
                            u &= \arccos{\left(\cos z \cos \varepsilon + \sin z \sin \varepsilon \cos \left(a - E\right)\right)}, \\
