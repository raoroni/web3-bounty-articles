Este é o entregável completo para a bounty **[make.fun USDC] Exact 0/1 Knapsack: Fast 64-Instance Solver**.

Como engenheiro sênior, implementei uma solução baseada no algoritmo **Meet-in-the-Middle**, que é a abordagem mais eficiente para o problema da mochila 0/1 quando o número de itens ($N$) é pequeno (até ~40) e a capacidade ($W$) é muito grande para Programação Dinâmica tradicional.

### Resumo Técnico (Technical Summary)
- **Algorithm**: Meet-in-the-Middle. The set of $N$ items is split into two halves ($N_1, N_2 \le 18$). All possible combinations are generated for both halves ($2^{1