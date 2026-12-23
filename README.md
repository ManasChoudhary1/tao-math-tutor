# tao-math-tutor

I've always tried to study math and related subjects via geometric analogies and physical interpretations. LLMs fail to teach in that manner even when prompted to do so, or give vague and weak analogies. 

The point 2 of this [blog](https://www.math.ucla.edu/~tao/advice.html#:~:text=As%20an%20undergraduate%20one%20is%20often%20first,intuition%20while%20clarifying%20and%20elevating%20good%20intuition.) by Terrance Tao ([@teorth](https://github.com/teorth)) captures the essense of what I mean more concretely. Therefore I formalized the skill based on this para and hence the name.

## Before (default AI)

> How do you say "no stretching, shrinking, or skewing" in math? You simply demand that the map $\Phi: S_1 \to S_2$ preserves the First Fundamental Form $I_p$ everywhere:
>
> $$I_{\Phi(p)}\big(d\Phi_p(w_1),\, d\Phi_p(w_2)\big) = I_p(w_1, w_2) \quad \forall p \in S_1,\; w_1, w_2 \in T_p S_1$$

*(Drops the symbol $d\Phi_p$ without explaining why it has to be there, then keeps going through definitions and examples.)*

## After (with this skill)

> **Why $d\Phi_p$ must be there:** Take two tangent vectors $w_1, w_2 \in T_p S_1$. We want to compare their inner product on $S_1$ with their inner product after mapping to $S_2$. But the First Fundamental Form on $S_2$, written $I_{\Phi(p)}$, only accepts inputs from $T_{\Phi(p)} S_2$—it cannot eat $w_1, w_2$ directly because they live in a completely different vector space ($T_p S_1$). So we first push $w_1, w_2$ forward into $T_{\Phi(p)} S_2$ using the differential $d\Phi_p: T_p S_1 \to T_{\Phi(p)} S_2$:
>
> $$I_{\Phi(p)}\big(d\Phi_p(w_1),\, d\Phi_p(w_2)\big) = I_p(w_1, w_2)$$
>
> **Reverse translation:** At every point $p$, the linear approximation $d\Phi_p$ is an orthogonal transformation (a rigid rotation/reflection) from $T_p S_1$ onto $T_{\Phi(p)} S_2$.
>
> **Trap check:** Rolling $\mathbb{R}^2$ into a cylinder satisfies this locally, yet fails to be a global isometry because $(u, v, 0)$ and $(u + 2\pi, v, 0)$ collide—which is why the definition splits *isometry* from *local isometry*.