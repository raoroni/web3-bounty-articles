Como engenheiro sênior e pesquisador Web3, entendo que submissões para a **Immunefi** exigem um rigor técnico extremo. O programa da **Lista DAO** foca em DeFi (Liquid Staking/Collateralized Debt Positions).

Abaixo, apresento o **Template de Relatório de Vulnerabilidade** profissional, estruturado para maximizar as chances de aceitação e classificação como "Critical" ou "High".

---

### Vulnerability Report Template (Immunefi Standard)

**Title:** [Critical/High] Potential [Vulnerability Type, e.g., Reentrancy/Integer Overflow/Logic Error] in [Contract Name]

**Summary:**
A concise description of the vulnerability. Explain the impact (e.g., loss of funds, permanent freezing of assets) and the affected component.

**Vulnerability Details:**
Describe the technical root cause. Why does the code fail? Reference specific lines of code.

**Impact:**
Detail the financial impact. If it's a loss of funds, explain the attack vector (e.g., "An attacker can drain the liquidity pool by calling X function with Y parameters").

**Proof of Concept (PoC):**
*Note: Immunefi requires a functional PoC.*

===FILE: test/poc_vulnerability.sol===
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Test.sol";
import "../src/TargetContract.sol";

contract VulnerabilityPoC is Test {
    TargetContract public target;

    function setUp() public {
        // Deploy contracts and setup state
        target = new TargetContract();
    }

    function test_ExploitVulnerability() public {
        // 1. Setup malicious state
        // 2. Execute the exploit
        // 3. Assert the invariant violation (e.g., balance should be 0)
        
        vm.expectRevert(); // Or assert balance change
        target.vulnerableFunction();
    }
}
===END_FILE===

**Steps to Reproduce:**
1. Clone the repository: `git clone [repo_url]`
2. Install dependencies: `forge install`
3. Run the PoC: `forge test --match-path test/poc_vulnerability.sol -vvv`

**Mitigation:**
Provide the recommended fix.

===FILE: src/TargetContract_Fixed.sol===
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

// Apply ReentrancyGuard or fix logic
contract TargetContract {
    // ... fixed code ...
}
===END_FILE===

---

### Estratégia de Pesquisa para Lista DAO (Engenharia Sênior)

Para submeter um bug válido no ecossistema da Lista DAO (que utiliza o protocolo `lisUSD` e `slisBNB`), foque nestes vetores:

1.  **Oracle Manipulation:** Verifique como o `PriceFeed` é consultado. Se o contrato usa `latestRoundData` sem verificar a frescura dos dados (timestamp) ou se depende de um único orador (Chainlink sem fallback), isso é um ponto crítico.
2.  **Collateral Ratio Logic:** Analise a função `liquidate`. Se houver um erro de arredondamento ou uma falha na verificação do `health factor` que permita a um usuário evitar a liquidação ou liquidar a si mesmo com lucro, você tem um bug de severidade crítica.
3.  **Reward Distribution:** Em protocolos de staking, erros na distribuição de recompensas (accrued rewards) que permitem que um usuário drene o pool de recompensas através de depósitos/saques rápidos são comuns.

### Dicas de Ouro para Immunefi:
*   **Não envie stubs:** A Immunefi rejeita relatórios sem um PoC funcional (geralmente em Foundry).
*   **Seja direto:** O time de triagem da Immunefi é técnico. Evite "fluff" (texto desnecessário). Foque em: *O que está errado*, *Como explorar*, *Como corrigir*.
*   **Escopo:** Verifique sempre a lista de contratos no link oficial da Immunefi. Vulnerabilidades em contratos fora do escopo (ex: front-end ou infraestrutura não listada) não serão pagas.

**Deseja que eu escreva um PoC específico para algum desses vetores (ex: Reentrancy ou Oracle Manipulation)?** Se sim, forneça o trecho do código do contrato que você suspeita estar vulnerável.