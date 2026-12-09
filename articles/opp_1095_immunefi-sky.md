Como Engenheiro de Software Sênior e pesquisador Web3, entendo que o programa de Bug Bounty da **Sky (antiga MakerDAO)** na Immunefi é um dos mais rigorosos do ecossistema devido à complexidade do protocolo (DSR, Spark, Vaults, Governance).

Para submissões na Immunefi, a qualidade do **Proof of Concept (PoC)** e a clareza do impacto financeiro são os diferenciais que garantem o payout máximo. Abaixo, apresento o **Template de Relatório de Vulnerabilidade** profissional, otimizado para o padrão de análise da Immunefi.

---

### Vulnerability Report Template (Immunefi Standard)

**Title:** [Critical/High] - [Vulnerability Name] in [Contract Name]
**Severity:** Critical (Impact: Loss of funds / Protocol Insolvency)
**Target:** [Link to specific contract on Etherscan/GitHub]

#### 1. Summary
A concise description of the vulnerability. Explain the root cause and the potential impact on the protocol (e.g., "An attacker can drain the DSR module by manipulating the `join` function due to a lack of reentrancy protection").

#### 2. Vulnerability Details
*   **Root Cause:** Detailed technical explanation of the logic error.
*   **Affected Code:** Reference the specific lines in the repository.
*   **Impact:** Quantify the impact. Is it total loss of TVL? Is it specific to a collateral type?

#### 3. Proof of Concept (PoC)
*Use a Foundry test script to demonstrate the exploit.*

===FILE: test/Exploit.t.sol===
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Test.sol";
import {TargetContract} from "../src/TargetContract.sol";

contract ExploitTest is Test {
    TargetContract public target;

    function setUp() public {
        target = new TargetContract();
    }

    function test_ExploitVulnerability() public {
        // 1. Setup attacker state
        // 2. Execute malicious transaction
        // 3. Assert state change (e.g., balance of target == 0)
        
        vm.expectRevert();
        target.vulnerableFunction();
    }
}
===END_FILE===

#### 4. Mitigation Recommendation
Provide a clear, code-based solution to fix the issue.

===FILE: src/TargetContract.sol.patch===
// Suggestion: Implement ReentrancyGuard or check-effects-interactions pattern
modifier nonReentrant() {
    require(!locked, "ReentrancyGuard: reentrant call");
    locked = true;
    _;
    locked = false;
}
===END_FILE===

---

### Plano de Testes (Passo a Passo para Auditoria)

Se você está realizando uma auditoria ativa no ecossistema Sky, siga este workflow:

1.  **Reconhecimento de Escopo:** Verifique se o contrato está listado no [Immunefi Sky Asset Table](https://immunefi.com/bug-bounty/sky/information). Não perca tempo com contratos fora do escopo.
2.  **Análise Estática:** Utilize o `Slither` para detectar padrões comuns de vulnerabilidades (reentrancy, shadow variables, uninitialized proxies).
    *   `slither . --detect reentrancy-eth,reentrancy-no-eth,uninitialized-proxy`
3.  **Análise Dinâmica (Fuzzing):** Utilize o `Foundry` para realizar *invariant testing*. Foque em invariantes do protocolo Sky (ex: `totalDebt` deve ser sempre menor que `totalCollateral * LTV`).
4.  **Simulação de Governance:** Se o bug envolver governança, utilize o `Tenderly` para simular a execução de propostas de governança maliciosas em um fork da mainnet.
5.  **Documentação:** Sempre anexe o log de execução do teste e o hash da transação no fork para que os mantenedores da Sky possam reproduzir instantaneamente.

---

### Dicas de Ouro para o Payout Máximo:
*   **Foco em "Critical":** A Sky prioriza bugs que permitem drenagem direta de fundos ou quebra do mecanismo de peg do DAI.
*   **Qualidade do PoC:** Um relatório sem um teste funcional (Foundry/Hardhat) raramente é aceito como "Critical".
*   **Comunicação:** Seja objetivo. Não tente "vender" o bug. Descreva o vetor de ataque, o impacto e a correção.
*   **Privacidade:** Nunca publique o PoC em repositórios públicos antes da resolução. Submeta via portal da Immunefi e aguarde a confirmação de recebimento.

**Nota:** Como engenheiro, recomendo que, antes de qualquer submissão, você valide se o comportamento observado não é uma "feature" intencional do protocolo (muitas vezes, comportamentos estranhos em contratos de governança são mecanismos de segurança deliberados).