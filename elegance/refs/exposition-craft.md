# Exposition craft: writing that carries the mathematics naturally

This file merges the Humanization Standard's catalog with the elegance report's account of what makes an explanation good, and shows the rules at work on small before/after examples. The examples were written for the Elegance setting and each was checked for correctness. `elegance/presentation.md` has the rules in short form; the full catalog with evidence labels is in `writing-standard.md`.

## Contents
1. Two kinds of elegance, and which one a sentence serves
2. Rules of exposition with the reason for each
3. Before and after: worked examples
4. Calibrating detail and register
5. Language, direction and typesetting
6. Rewriting someone else's text

---

## 1. Two kinds of elegance

| | Elegance of method | Elegance of presentation |
| --- | --- | --- |
| What it is | The solution uses the structure of the problem (symmetry, invariant, conservation law, right coordinates, identity) so that much follows from little | The text lets a reader follow, check and remember the argument |
| Where it lives | The choice of approach | Sentence order, notation, what is stated and what is left out |
| How it fails | Imported machinery for a simple question; an unmotivated trick; a shortcut whose conditions do not hold | Template scaffolding, echo, filler, drifting notation, steps that the reader cannot justify |
| Test | Can you say which feature of the problem makes the result true? | Can a competent reader restate the plan and check each step? |

They are independent: a beautiful method can be written badly, and a pedestrian method can be written well. Neither repairs a wrong result. Presentation polish applied to a poor method does not make the method elegant, and a clever method hidden behind unmotivated steps loses most of its value. When in doubt, improve the presentation of the method that is right for the problem rather than hunting for a cleverer one.

Order of priority when they conflict: **validity**, then the **right problem**, then an **appropriate method**, then **clear exposition**; the sense that the result is elegant is a by-product of the first four, not a goal. Never call a solution elegant; if it is, the reader will see why from what you show ("symmetry makes the integral vanish, so only the radial term survives").

## 2. Rules of exposition, with reasons

1. **Say why before what.** One clause of purpose before an important equation ("To eliminate $y$, subtract the second equation:"). *Reason:* the reader cannot tell what a line is for otherwise (B5).
2. **Justify each line from the previous ones.** Use "since", "hence", "substituting", "by Gauss's law". *Reason:* a claim that does not follow from the previous sentence must say what it follows from.
3. **Spend detail where a reader could slip.** Compress routine algebra into one line; expand the non-obvious step and name the theorem that licenses it. *Reason:* uniform step size (A3) is the opposite of what the reader needs, and "clearly" on a hard step (C2) hides the one place the argument could fail.
4. **Define before use, once.** Symbols, parameters, domains and conventions at first appearance; no trailing "where" list. *Reason:* undefined or overloaded symbols (B2).
5. **One object, one name, one symbol.** Do not alternate "function", "mapping", "expression" for the same thing, and do not reuse $e$ for charge and Euler's number. *Reason:* in mathematics a changed name invites the reader to suspect a new object (A5, B2).
6. **Formulas live inside sentences.** No sentence begins with a symbol; no two formulas are juxtaposed without a word; write "for every", "such that" in prose, keep $\forall,\exists,\Rightarrow$ for logic (B1, B3, D3).
7. **Verify hypotheses aloud.** When a theorem or shortcut is used, say that its conditions hold and why, in a clause (C3). If they do not hold, say so and switch method.
8. **Carry domains, conditions, signs and units.** Restrictions such as $x\neq1$, initial conditions, coordinate orientation and unit symbols stay visible (C5, B4).
9. **Motivate the key move.** A substitution, auxiliary function or clever identity gets a sentence on why one would try it ("adding and subtracting $4a^2b^2$ completes a square"). An unmotivated move is a rabbit from a hat (7.5) and weakens the argument even when it is correct.
10. **Interpret specifically.** Point to a limit, a sign, a dimension or a special case that the result passes, not "this is physically reasonable" (A8). If no real check was made, make one or say nothing.
11. **State the result once**, in a sentence saying what it is. No restated problem, no boxed duplicate, no closing summary of what was just shown (A2).
12. **Plain prose.** No stock significance ("it is important to note", "plays a crucial role", "this elegant result underscores"), no negative-parallelism tics, no forced triples, minimal bold, no headings inside a short derivation (A1, A4–A6).
13. **State the validity conditions of a shortcut at the point of use.** A symmetry argument says what is symmetric; an image argument says the images lie outside the region; an interchange of limits cites the theorem.
14. **Offer the fallback when the elegant route is conditional.** If the shortcut needs symmetry that may not hold, say what to do otherwise (nodal analysis, series, numerics).

## 3. Before and after

### 3.1 Template scaffolding and generic closer (A1, A2, A3, A8)

*Before.*

> **Step 1: Understand the Problem.** We are given a simple pendulum of length $L$ and mass $m$. We need to find the period $T$.
> **Step 2: Write the Equation of Motion.** The torque is $-mgL\sin\theta$, so $\ddot\theta = -\frac{g}{L}\sin\theta$.
> **Step 3: Apply the Small-Angle Approximation.** It is important to note that for small angles $\sin\theta\approx\theta$. **Final Answer:** $\boxed{T=2\pi\sqrt{L/g}}$. This shows that the result is physically reasonable.

*After.*

> Torque about the pivot gives $mL^2\ddot\theta=-mgL\sin\theta$, so $\ddot\theta=-(g/L)\sin\theta$. For amplitudes below about $0.24$ rad ($14^\circ$), $\sin\theta$ differs from $\theta$ by less than $1\%$, and the equation becomes that of a harmonic oscillator with $\omega^2=g/L$. The period is therefore $T=2\pi\sqrt{L/g}$. The mass drops out, and $\sqrt{L/g}$ is the only combination of $L$ and $g$ with the dimension of time, so a longer pendulum must be slower; quadrupling $L$ doubles $T$.

*What changed.* Headings and echo went; the one step that needs a condition (small angle) now carries its size; the closer names a dimensional check and a scaling. Nothing in the mathematics changed.

### 3.2 Trivialization replaced by the naming of a theorem (C2, C1)

*Before.* "Clearly we may differentiate under the integral sign, so $I'(b)=-\int_0^\infty 2x\,e^{-x^2}\sin 2bx\,dx$."

*After.* "Since $\left|2x\,e^{-x^2}\sin 2bx\right|\le 2x\,e^{-x^2}$, which is integrable on $[0,\infty)$ and does not depend on $b$, dominated convergence lets us differentiate under the integral sign: $I'(b)=-\int_0^\infty 2x\,e^{-x^2}\sin 2bx\,dx$. Integrating by parts gives $I'(b)=-2b\,I(b)$, and with $I(0)=\sqrt\pi/2$ we get $I(b)=\tfrac{\sqrt\pi}{2}e^{-b^2}$."

### 3.3 A trick, motivated (rabbit from a hat, 7.5)

*Before.* "Note that $a^4+4b^4=(a^2-2ab+2b^2)(a^2+2ab+2b^2)$."

*After.* "A sum of two squares does not factor over the reals in general, but here the fourth powers make a perfect square available: $a^4+4b^4=(a^2+2b^2)^2-4a^2b^2$. This is a difference of squares, so $a^4+4b^4=(a^2+2b^2-2ab)(a^2+2b^2+2ab)$."

### 3.4 Symbol grammar and drifting names (B1, A5)

*Before.* "Consider $S_q$, $q<p$. The function $f$ is continuous. $f(x)>0$. The mapping $f$ attains its minimum, so the expression $f$ is bounded below."

*After.* "Consider $S_q$ for $q<p$. The function $f$ is continuous and positive on $[a,b]$, so it attains its minimum there and is bounded below by a positive constant." (One name, one object; each formula inside a sentence; the interval, which the original omitted, is the kind of domain information to ask for if it was not given.)

### 3.5 A shortcut with its conditions (rule 13, 14)

*Before.* "By symmetry, the current splits equally, so the resistance across the body diagonal of the cube of $12$ resistors is $\tfrac56R$."

*After.* "All $12$ edges equal $R$, so the cube is symmetric about the body diagonal: the three edges leaving a corner carry equal current, as do the six middle edges and the three edges entering the far corner. With current $I$ entering, the potential drops are $\tfrac13IR$, $\tfrac16IR$, $\tfrac13IR$, so $R_{\rm eq}=\tfrac56R$. If one edge had a different resistance this symmetry would be lost and the nodal equations would have to be solved."

### 3.6 Level of detail for two audiences (D4, B6)

The same step, for a student worked example: "Substituting $x=r\cos\theta$, $y=r\sin\theta$, the Jacobian is $r$, so $dx\,dy=r\,dr\,d\theta$ and the integrand $e^{-(x^2+y^2)}$ becomes $e^{-r^2}$." For a research paper: "In polar coordinates the integral factors." Choose by the audience, and keep that level throughout.

## 4. Calibrating detail and register

- **Quick question** (a value, a check, a short derivation): answer in a few sentences, no headings, no restated problem. A single displayed equation is enough if it is the answer.
- **Worked solution for learning**: keep routine steps visible, justify non-obvious ones in full, point out the key idea in one sentence, and say where a common mistake would occur.
- **Proof**: state the claim precisely, name theorems used, check hypotheses, mark case splits, finish with the claim established, not a summary.
- **Physics or engineering derivation**: start from the governing principle, name conventions and boundary conditions, keep units, end with a limit or dimensional check that bears on the result.
- **Over-explaining** is a failure too: three lines to expand $(x+1)^2$ in a calculus solution, or re-deriving a standard formula the audience knows. **Under-explaining** is the other: "it is easy to see that the operator is compact". Use the reader's level to decide, and when the reader is unknown, assume a capable student in the field.
- **Elegant but long**: a longer argument can be more elegant if it removes an unexplained step or proves a wider statement (7.3). Do not shorten an argument by deleting justification.

## 5. Language, direction and typesetting

- Write prose in the user's language; keep the mathematics in standard LaTeX notation (inline `$...$`, displayed `$$...$$`, or the form the user's interface renders). If the user writes in Persian, Arabic or Hebrew, keep formulas left-to-right inside the right-to-left text, put a word of the sentence around each formula, and do not translate symbols or standard function names. Use the language's usual mathematical terms; give the English term in parentheses when it is the one the user will search for.
- Units upright with a thin space: `v = 3\,\mathrm{m/s}`; quantities italic (B4, D2). Number displayed equations only if they are referred to. Keep short expressions inline.
- Keep LaTeX the user already uses and do not change valid notation merely for variety.

## 6. Rewriting someone else's text

1. Read it as a mathematician first: what is claimed, is it true, is each step valid? Separate **errors** (checkable: wrong sign, dimension, theorem misuse, missing domain, unsupported claim) from **style** (awkward but correct).
2. Do not touch a correct equation merely to make it look different. Do not introduce deliberate mistakes, odd notation or imitation of a person's quirks.
3. Fix errors and say so in a short note ("the period formula had $g/L$ under the root; corrected to $L/g$ by dimensional analysis").
4. Rewrite the prose: remove template scaffolding and echo, connect the steps, allocate detail by difficulty, define symbols at first use, keep one name per object.
5. Keep units, signs, indices, domains, coordinates, boundary and initial conditions intact. Flag what is ambiguous or incomplete instead of filling it silently.
6. Report briefly: errors found and fixed, what was changed in style, what you verified, anything unresolved.
7. Never promise that the result will pass an AI detector, and do not present stylistic traits as evidence of how a text was written. If the work is for a course or journal, the institution's own policy governs its use.
