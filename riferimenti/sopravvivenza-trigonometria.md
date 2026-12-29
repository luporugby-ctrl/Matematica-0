# Scheda di sopravvivenza — Trigonometria: le formule

La tabella con i valori di $\sin$, $\cos$ e $\tan$ per tutti gli angoli notevoli è nella scheda **Limiti e trigonometria**. Qui trovi le formule.

## 1. Prima di tutto: i radianti

In Analisi gli angoli si misurano **sempre in radianti**. Non è una preferenza: il limite notevole
$$\lim_{x \to 0} \frac{\sin x}{x} = 1$$
è vero solo in radianti. In gradi verrebbe $\frac{\pi}{180}$, e salterebbero anche tutte le derivate trigonometriche.

$$\text{radianti} = \text{gradi} \cdot \frac{\pi}{180} \qquad \text{gradi} = \text{radianti} \cdot \frac{180}{\pi}$$

**Esempio:** $60° = 60 \cdot \dfrac{\pi}{180} = \dfrac{\pi}{3}$.

## 2. Le identità fondamentali

| Formula | A cosa serve |
|---|---|
| $\sin^2 x + \cos^2 x = 1$ | Da una funzione ricavi l'altra. Il segno lo decide il quadrante. |
| $\tan x = \dfrac{\sin x}{\cos x}$ | Esiste solo dove $\cos x \neq 0$, cioè per $x \neq \dfrac{\pi}{2} + k\pi$. |
| $1 + \tan^2 x = \dfrac{1}{\cos^2 x}$ | Si ottiene dividendo la prima per $\cos^2 x$. Torna utile negli integrali. |

**Esempio:** se $\sin x = \dfrac{3}{5}$ e $x$ è nel secondo quadrante, allora $\cos^2 x = 1 - \dfrac{9}{25} = \dfrac{16}{25}$. Nel secondo quadrante il coseno è negativo, quindi $\cos x = -\dfrac{4}{5}$.

## 3. Angoli associati: tornare al primo quadrante

| Angolo | $\sin$ | $\cos$ |
|---|---|---|
| $-x$ | $-\sin x$ | $\cos x$ |
| $\dfrac{\pi}{2} - x$ | $\cos x$ | $\sin x$ |
| $\pi - x$ | $\sin x$ | $-\cos x$ |
| $\pi + x$ | $-\sin x$ | $-\cos x$ |
| $x + 2k\pi$ | $\sin x$ | $\cos x$ |

**Esempio:** $\cos\dfrac{2\pi}{3} = \cos\left(\pi - \dfrac{\pi}{3}\right) = -\cos\dfrac{\pi}{3} = -\dfrac{1}{2}$.

Dalla prima riga si legge la simmetria: il seno è **dispari**, il coseno è **pari**.

## 4. Addizione, duplicazione, bisezione

$$\sin(a \pm b) = \sin a \cos b \pm \cos a \sin b$$
$$\cos(a \pm b) = \cos a \cos b \mp \sin a \sin b$$

Nel coseno il segno si **ribalta**: il più diventa meno.

| Formula | Quando serve |
|---|---|
| $\sin 2x = 2 \sin x \cos x$ | Equazioni e derivate con $2x$. |
| $\cos 2x = \cos^2 x - \sin^2 x = 1 - 2\sin^2 x = 2\cos^2 x - 1$ | Tre scritture equivalenti: scegli quella che semplifica. |
| $\sin^2 x = \dfrac{1 - \cos 2x}{2}$ | Per integrare $\sin^2 x$. |
| $\cos^2 x = \dfrac{1 + \cos 2x}{2}$ | Per integrare $\cos^2 x$. |

## 5. Le funzioni inverse

| Funzione | Dominio | Valori che restituisce |
|---|---|---|
| $\arcsin x$ | $[-1, 1]$ | $\left[-\dfrac{\pi}{2}, \dfrac{\pi}{2}\right]$ |
| $\arccos x$ | $[-1, 1]$ | $[0, \pi]$ |
| $\arctan x$ | $\mathbb{R}$ | $\left(-\dfrac{\pi}{2}, \dfrac{\pi}{2}\right)$ |

## 6. Quale formula mi serve?

| Se vedi | Pensa a |
|---|---|
| $\dfrac{\sin t}{t}$ o $\dfrac{1 - \cos t}{t^2}$ con $t \to 0$ | Limiti notevoli |
| $\sin x - \sin x_0$ in un rapporto incrementale | Prostaferesi (scheda **Derivate**) |
| $\int \sin^2 x\,dx$ o $\int \cos^2 x\,dx$ | Bisezione |
| $\sin x$ o $\cos x$ in uno studio di funzione | Periodicità: basta studiare un periodo |
| $\tan x$ nel testo | Dominio: escludi $x = \dfrac{\pi}{2} + k\pi$ |

## Le trappole che costano più punti

1. Scrivere $\sin(a+b) = \sin a + \sin b$: è falso. Con $a = b = \dfrac{\pi}{2}$ a sinistra viene $0$, a destra $2$.
2. Scrivere $\sin 2x = 2\sin x$: manca il $\cos x$.
3. Ricavare $\cos x$ da $\sin x$ e dimenticare di scegliere il segno guardando il quadrante.
4. Confondere $\sin^2 x$, che è $(\sin x)^2$, con $\sin(x^2)$.
5. Credere che $\arcsin(\sin x) = x$ valga sempre: vale solo per $x$ tra $-\dfrac{\pi}{2}$ e $\dfrac{\pi}{2}$.
