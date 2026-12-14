# Pareto optimality and priceability in approval elections

*Research note · 14 December 2026 · AI-assisted · Not peer reviewed*

**Does every approval election admit a Pareto-optimal and priceable committee of the prescribed size?** Peters and Skowron [1, §6] ask this question. Becker, Greger and Peters [2, §6] leave it open. Their harmonic entropy rule guarantees Pareto optimality but can fail priceability.

This note proves a sharp $4/5$ price guarantee for two seats and outlines a proof of compatibility whenever at most three candidates lose. The general question remains open here. **The 43- and 49-voter examples are not counterexamples to the original question.** Both elections admit a priceable Pareto optimum.

## 1. A sharp guarantee for two seats

Consider a finite electorate and $m$ candidates, each approved by at least one voter. A committee $W$ has $k$ members, $1\le k\le m$. Utility is the number of approved winners. A weak improvement lowers no utility. A Pareto improvement also raises at least one. A committee is **Pareto optimal (PO)** if it admits no Pareto improvement. By finiteness, every committee has a PO weak improvement.

In a **funding** at price $p>0$, each voter may split a unit budget among approved winners, leaving any part unspent. Payments are nonnegative and each winner receives exactly $p$. A committee is **priceable** if a single funding at some $p$ satisfies all loser constraints simultaneously. For each loser, its supporters’ total unspent budget must be at most $p$. Write $\tau(W)$ for the **funding ceiling**, the largest fundable price before imposing these residual bounds.

Let $N(X)$ be the voters approving at least one member of $X$, and $s(x)=|N(x)|$. We write $xy$ for $\{x,y\}$. The funding ceiling of a pair is its maximin support value [3, §3],

$$
\tau(xy)=\min\{s(x),s(y),|N(xy)|/2\}.
$$

Necessity follows by counting budgets. For sufficiency, charge exclusive supporters first. If both winners still need funds, the bound on their union covers the combined deficit. For a single deficit the individual bound suffices.

**Theorem 1.** For $k=2$, let $T=\max_{xy}\tau(xy)$. Some PO pair is priceable at a price of at least $4T/5$. No larger universal factor is possible.

*Proof.* Choose a candidate $a$ of maximum support. Put $A=N(a)$ and $S=|A|$. Choose $b$ to maximize $\tau(ab)$ and call that maximum $g$. For $c\ne a$ with $s(c)>p\ge g$, both individual bounds for $ac$ exceed $p$. Since $\tau(ac)\le g$,

$$
|N(c)\setminus A|\le 2p-S. \tag{1}
$$

**Payment lemma.** Suppose a pair $Z$ can be funded at $p\ge g$, with $|N(Z)|\ge S$ and $|A\cap N(Z)|\ge p$. Then $Z$ is priceable at $p$.

Maximize total spending by $A$ over the compact set of fundings. If it were below $p$, a voter in $A\cap N(Z)$ would have spare budget. A winner this voter approves must receive money from outside $A$. The voter could take over part of that payment, contradicting maximality. Thus at most $S-p$ remains in $A$. For a loser $c\ne a$ with $s(c)>p$, (1) bounds the residual by $(S-p)+(2p-S)=p$. A loser with at most $p$ supporters automatically meets the bound. If $a$ loses, then $S\le2p$, since otherwise (1) forces both winners to have support at most $p$, contradicting $|N(Z)|\ge S$. Hence $a$ also meets its bound.

Set $q=4T/5$. Weak improvement preserves voter coverage and cannot decrease the sum of the winners’ support counts, which equals total utility.

**If $g\ge q$**, take a PO weak improvement $Z$ of $ab$. It covers $N(ab)$ and has support sum at least $S+s(b)$. Neither support exceeds $S$, so each winner has support at least $s(b)\ge g$. The pair formula gives $\tau(Z)\ge g$. Since $Z$ covers all of $A$, the lemma applies at $g$.

**If $g<q$**, take $xy$ attaining $T$ and put $U=N(xy)$. Neither winner is $a$. Both have support at least $T$, so (1) at $g$ gives $2T-S\le |U\setminus A|\le4g-2S$. Thus $S\le4g-2T<6T/5$. A PO weak improvement $Z$ of $xy$ covers $U$ and has support sum at least $2T$. Each winner has support at least $2T-S>q$, and $|N(Z)|\ge2T>S$. Since $S\ge T$, we have

$$
|A\cap N(Z)|\ge |A\cap U|\ge2T-4g+2S\ge4T-4g>q.
$$

The pair formula gives $\tau(Z)\ge q$, and the lemma applies at $q$.

<div style="page-break-after: always; break-after: page"></div>

## 2. Sharpness and a three-seat obstruction

**Sharpness of Theorem 1.** For each integer $h\ge1$, take the following approval ballots. Each column lists an approval set and its multiplicity.

| Ballot | $ac$ | $ad$ | $bc$ | $bd$ | $c$ |
|:---|---:|---:|---:|---:|---:|
| Voters | $3h$ | $2h$ | $3h$ | $2h$ | $1$ |

The pair $ab$ is priceable at $5h$ by charging every voter except the last in full. Only $c$ has more than $5h$ supporters, so $T=5h$. Yet $cd$ Pareto improves on $ab$, giving the last voter a gain while preserving every other utility.

Every pair containing $d$ has ceiling at most $4h$. The remaining alternatives $ac$ and $bc$ each cover $8h+1$ voters, so their ceilings are at most $4h+1/2$. The pair $ac$ is PO because the $ac$ voters already get both approvals. To attain the bound, let $ad$ pay $2h$ to $a$, and let the $bc$ voters and the singleton voter pay $3h+1$ to $c$ in total. Split the $ac$ group's budget between $a$ and $c$ in amounts $2h+1/2$ and $h-1/2$. Only the $bd$ group has unspent budget, totaling $2h$.

Thus the best price $B$ achievable by a priceable PO pair satisfies

$$
\frac{B}{T}=\frac{4h+1/2}{5h}=\frac{4}{5}+\frac{1}{10h}\longrightarrow\frac{4}{5} .
$$

This proves sharpness even if the benchmark is restricted to priceable pairs. $\square$

### Can Pareto improvements repair a sequential Phragmén outcome?

Sequential Phragmén produces priceable committees [1, Prop. 2] and can fail PO [4, Example 2]. In the election below, the outcome has just one Pareto improvement, which fails priceability at **every** price.

**Example 1 (43 voters, three seats).** The final two rows give utilities by ballot type.

| Ballot | $a$ | $ace$ | $ae$ | $be$ | $bd$ | $cd$ | $f$ |
|:---|---:|---:|---:|---:|---:|---:|---:|
| Voters | 11 | 7 | 1 | 9 | 3 | 4 | 8 |
| Utility at $abc$ | 1 | 2 | 1 | 1 | 1 | 1 | 0 |
| Utility at $ade$ | 1 | 2 | 2 | 1 | 1 | 1 | 0 |

In continuous time, voters earn one unit per unit time. When a candidate’s supporters collectively hold one unit, the candidate is elected and those supporters’ balances reset. With $r_i$ denoting the last reset time of voter $i$ (initially zero), the next possible election time of $x$ is $(1+\sum_{i\in N(x)}r_i)/s(x)$. Each row has a unique minimum.

| Elected so far | $a$ | $b$ | $c$ | $d$ | $e$ | $f$ |
|:---|---:|---:|---:|---:|---:|---:|
| None | **1/19** | 1/12 | 1/11 | 1/7 | 1/17 | 1/8 |
| $a$ | — | **1/12** | 26/209 | 1/7 | 27/323 | 1/8 |
| $ab$ | — | — | **26/209** | 5/28 | 165/1292 | 1/8 |

The three minima elect $a,b,c$ in that order without ties. Any weak improvement on $abc$ must retain $a$ because of the singleton voters. Without $e$, the $ace$ and $be$ voters force $c$ and $b$. With $e$, the last seat must satisfy both $bd$ and $cd$, forcing $d$. Thus $ade$ is the sole Pareto improvement. It is itself PO. Its winner $d$ has only seven supporters, while the eight voters approving only $f$ spend nothing. Priceability would require $8\le p\le7$.

**The starting committee is priceable.** For $abc$ at $p=11$, fund $a$ from all eleven singleton $a$ voters, $b$ from nine $be$ and two $bd$ voters, and $c$ from all $ace$ and $cd$ voters. Residuals for $d,e,f$ are $(1,1,8)$.

**A different committee meets both requirements.** For $abe$ at $p=8$, fund $a$ from eight singleton $a$ voters, $b$ from five $be$ and three $bd$ voters, and $e$ from all $ace$ and $ae$ voters. Residuals for $c,d,f$ are $(4,4,8)$. The three most approved candidates are $a,e,b$, so $abe$ maximizes total utility and is PO. It cannot be reached by Pareto improvements from $abc$, since the $cd$ voters would lose their only approved winner.

<div style="page-break-after: always; break-after: page"></div>

## 3. At most three unelected candidates

Call $W$ **protected** at $p$ if it can be funded at $p$ and *every* such funding meets all loser bounds. Ordinary priceability needs just one successful funding.

**Theorem 2.** If $m-k\le3$, some PO committee $W$ is protected at $\tau(W)$.

**Cut test.** For nonempty $D$, put $h(D)=|N(D)|/|D|$. In the flow network from voters to approved winners, the max-flow min-cut theorem gives $\tau(W)=\min_{\varnothing\ne D\subseteq W}h(D)$. At a fundable price $p$, some funding leaves the supporters of a loser $z$ with more than $p$ precisely when

$$
h(D\cup\{z\})>p\quad\text{for every }D\subseteq W. \tag{2}
$$

Indeed, these are the additional cuts for paying $z$ slightly more than $p$ alongside $W$. Adding or deleting that payment proves the equivalence. Call such a loser *free*. A loser free at the ceiling stays free at every lower positive price.

### Proof outline

**Extremal choice.** The case $m=k$ is immediate. Suppose the claim fails. By (2) and continuity, failure persists under small perturbations of the positive ballot multiplicities as real weights, since the PO family stays fixed. Avoid ties between distinct linear density forms. Equal densities now imply equal sizes and identical covered voters. In any set fundable at $p$, at most one cut is *tight* (density $p$), since the union of two would have lower density.

For a union $A$ of ballots with $|A|\le k$, let $P(A)$ be the largest ceiling of a PO committee containing $A$. Such completions exist because weak improvements retain every constituent ballot in full. With one or two losers take $A=\varnothing$. With three, choose $A$ inclusion-maximal with $\tau(A)>P(A)$, taking $\tau(\varnothing)=\infty$. Set $p=P(A)$. With three losers, maximality **excludes** any ballot $S$ for which $A\subsetneq A\cup S$, $|A\cup S|\le k$ and $\tau(A\cup S)>p$, since $P(A\cup S)\le p$.

The tight cuts of all PO completions attaining $p$ cover the same voters $Q$. An *exterior* voter lies outside $Q$ and approves some candidate outside $A$. Among those completions choose $W$ maximizing total exterior utility. Its tight cut $L$ cannot lie inside $A$. By the assumed failure of protection, a free loser extends $W$ to a fundable $(k+1)$-set $H$. By (2) with $D=L$, the loser has supporters outside $Q$, so exterior utility strictly increases. With three losers, reselect $H$ to maximize exterior utility over **all** $(k+1)$-sets that contain $A\cup L$ and are fundable at $p$.

**Why two entrants are necessary.** Among fundings of $H$ at $p$, minimize the weighted sum of squares of individual payments to members of $L$. Within $L\setminus A$ draw $i\to j$ if a voter approving both pays more to $j$. A cycle would let us shift equal small amounts back along its arcs, preserving totals and decreasing the objective. Hence there is a sink $x$. The voters in $Q$ exhaust their budgets on $L$, so each supporter of $x$ pays at least as much to $x$ as to any other member of $H\setminus A$.

Removing $x$ leaves all cut densities above $p$ and preserves the exterior utility gain. The resulting committee contains $A$, so it cannot be PO by the definition of $p$. Any PO dominator $Y$ must have ceiling strictly below $p$ by the choice of $W$.

Write $E=Y\setminus H$ for the entrants and $R=H\setminus Y$ for the departures. Dominance gives $|S\cap R|\le \mathbf{1}_{x\in S}+|S\cap E|$ on each ballot $S$. Voters missing $E$ approve at most one member of $R$, and then approve $x$. By the sink property, their combined payments to $R$ are at most $p$. Since $|R|=|E|+1$, supporters of $E$ pay at least $|E|p$ to $R$. A cut of $Y$ containing all entrants covers those payments in addition to $p$ per retained member of the cut. A cut containing no entrant was already funded in $H$. Thus a *deficient* cut (density below $p$) must split $E$. This is impossible with at most two losers, since at most one candidate lies outside $H$.

**The three-loser case.** Now $E=\{d,e\}$ and $|R|=3$. Write $F=H\cap Y$ and label the entrants so a deficient cut lies in $F\cup\{d\}$. We summarize the remaining cases. The ballot exclusion forces a payment to $R$ from a voter approving neither entrant. Such a voter must approve all of $L\setminus A$ and at most one departure, which locates a unique $y\in L\cap R$. More than $p$ of the payments to $R\setminus\{y\}$ come from voters approving $e$ but not $d$. Redirecting $p$ of these funds to $e$ makes $K=F\cup\{y,e\}$ fundable at $p$. The deficient cut blocks $d$. If another loser were free, extending $K$ by that loser would contain an entire exterior ballot missing $x$, violating the exclusion. Thus $K$ is protected.

Since $K$ retains the tight cut $L$, its ceiling is $p$. Under the assumed failure, $K$ must therefore have a PO dominator. It must retain $L$ and include $d$. At ceiling $p$, analyzing the three omitted candidates and a free extension contradicts maximality, the deficient cut or the exclusion. Below $p$, the final cases use Hall's inequalities on payments released by omitted candidates, keeping other payments fixed. The detailed case analysis is omitted.

<div style="page-break-after: always; break-after: page"></div>

## 4. Priceability without protection

**Example 2 (49 voters, three seats).** No PO committee in this election is protected at any price. Yet $abc$ is PO and priceable at $p=12$.

| Ballot | $a$ | $bde$ | $cf$ | $cdef$ | $ceg$ | $bh$ | $bdfh$ | $bgh$ | $bcefgh$ |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Voters | 12 | 4 | 8 | 2 | 4 | 2 | 8 | 8 | 1 |

**One committee, two fundings.** Any weak improvement on $abc$ must retain $a$. Ballots $cf$ and $bh$ force one winner from each pair. Then $bde$ and $ceg$ force $b$ and $c$. Thus $abc$ is PO. Pay $a$ from its singleton group, $b$ from $bde$ and $bgh$ in amounts $4,8$, and $c$ from $cf$ and $ceg$ in amounts $8,4$. The residuals for $d,e,f,g,h$ are $(10,3,11,1,11)$. Change only the payments to $b$, taking $2,8,1,1$ from $bh,bgh,bcefgh,bdfh$, respectively. Now the supporters of $d$ retain $13$.

**Triples omitting $a$.** The support counts for $b$ through $h$ are $23,15,14,11,19,13,19$. To fund a triple at $12$, each winner needs at least $12$ supporters and each pair must cover at least $24$ voters. Only $bcd,bdg,bfg,cdh$ pass both tests. The triple $bdg$ covers just $29$ voters. The other three are Pareto dominated by $bef,bch,bcd$, respectively. Thus every PO triple omitting $a$ has ceiling below $12$. The twelve voters who approve only $a$ cannot pay any winner. Their residual budget is $12>p$ at every feasible price, so no such PO triple is priceable.

**Triples containing $a$.** Write the triple as $aX$. Eight pairs $X$ have the following strict improvements, with $a$ retained.

| $X$ | $cd$ | $ch$ | $dg$ | $dh$ | $eh$ | $fg$ | $fh$ | $gh$ |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| Replacement | $ef$ | $bc$ | $bc$ | $bd$ | $bc$ | $bc$ | $bf$ | $bg$ |

For the remaining pairs, the table gives a free loser $z$ in matching order. The column $\delta$ is the minimum of the four densities $h(D\cup\{z\})$ for $D\subseteq X$.

| Pairs $X$ | Corresponding $z$ | $\delta$ | Upper bound on $\tau(aX)$ |
|:---|:---|---:|---:|
| $bc,\ bd,\ be,\ bf,\ bg,\ bh$ | $d,\ c,\ f,\ g,\ f,\ c$ | $37/3$ | $12$ |
| $ce,\ cf,\ cg,\ ef$ | $h,\ b,\ b,\ h$ | $37/3$ | $12$ |
| $de$ | $h$ | $29/3$ | $19/2$ |
| $df,\ eg$ | $g,\ f$ | $35/3$ | $23/2$ |

For instance, $de$ covers $19$ voters and $deh$ covers $29$, giving the ceiling bound $19/2$ and the minimizing density $29/3$ in the third row. Each $\delta$ strictly exceeds the corresponding ceiling bound. Since twelve voters approve only $a$ and nobody else approves $a$, adding $a$ to a cut averages its density with $12$, weighted by set size. The result still exceeds the ceiling. Thus (2) rules out protection at every feasible price. Together the two cases cover all 56 triples.

**Additional result (computer-assisted).** With at most seven candidates, compatibility holds for every committee size. A candidate of maximum support settles $k=1$. Theorems 1–2 leave only $(m,k)=(7,3)$. An analytic reduction and 26 proof trees (3,160,118 nodes in total) settle this case. A separately written verifier checked all 26 trees. The core result in [5] concerns seven voter types.

### References

1. D. Peters and P. Skowron. [Proportionality and the Limits of Welfarism](https://arxiv.org/abs/1911.11747v3). §4.1 and §6.
2. P. Becker, M. Greger and D. Peters. [Existence of the Core in Approval-Based Committee Elections](https://arxiv.org/abs/2609.11912v2). Proposition 6.6 and Example D.1.
3. L. Sánchez-Fernández et al. [The maximin support method: an extension of the D’Hondt method to approval-based multiwinner elections](https://doi.org/10.1007/s10107-022-01805-8).
4. M. Lackner and P. Skowron. [Utilitarian Welfare and Representation Guarantees of Approval-Based Multiwinner Rules](https://arxiv.org/abs/1801.01527v4). Example 2, p. 24.
5. P. Becker, M. Greger and D. Peters. [Core Existence in Approval-Based Committee Elections with up to Seven Voter Types](https://arxiv.org/abs/2605.06194v2).

**Authorship and review.** The author directed the research and is responsible for the content. GPT and Claude developed arguments and examples. GPT drafted the note. Claude separately reviewed the mathematical arguments and checked the numerical examples with independently written exact-arithmetic code. No human expert has yet reviewed the results.

**Supporting material.** The full proof of Theorem 2, the proof trees and verifier for $(m,k)=(7,3)$, and further partial results are available from the author on request.
