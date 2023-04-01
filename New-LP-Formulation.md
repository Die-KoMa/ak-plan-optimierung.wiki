# New LP Formulation

### Notation

* $P\in\mathcal P$ persons
* $R\in\mathcal R$ rooms
* $A\in\mathcal A$ AKs
* $T\in B\in\mathcal B$, where $T$ is a timeslot within a time block (usually a day)

### Input/Constants

* $D_A$: duraction of an AK
* $C_R$: capacity of a room
* $P_{A,P}\in\{0,1,\mu\}$: preference of $P$ (the higher the more important participation at $A$)

### Variables:
* $F_{A,X}$ denotes wether AK $A$ interacts with $X$
 - if $X\in\mathcal P$, $F_{A,X}$ iff $X$ participates at $A$
TODO: other cases

### Cost function

We maximize the ratio of preferences fulfilled for each person:

$$\sum_{P\in\mathcal P}\frac{\sum_{A\in\mathcal A}P_{A,P}F_{A,P}}{\mathcal H^0(\{A\in\mathcal A|P_{A,P}\ne 0\})}$$
where $\mathcal H^0$ is the counting measure.