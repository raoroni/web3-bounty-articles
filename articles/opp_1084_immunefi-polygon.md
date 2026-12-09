Como Engenheiro de Software Sênior e pesquisador Web3, compreendo que o programa da Polygon na Immunefi é um dos mais rigorosos do ecossistema. Para submissões de **Bug Bounty**, a qualidade do relatório é tão importante quanto a descoberta técnica.

Abaixo, apresento o **Template de Relatório de Vulnerabilidade (Vulnerability Report Template)** otimizado para o padrão Immunefi, seguido pelo **Plano de Testes (Proof of Concept - PoC)** que você deve seguir para garantir a elegibilidade da sua submissão.

---

### 1. Vulnerability Report Template (Immunefi Standard)

Este é o formato que você deve preencher ao submeter sua descoberta no portal da Immunefi.

**Title:** [Critical/High/Medium] - [Brief description of the vulnerability]
**Severity:** [Select based on Immunefi Impact Guidelines]
**Target:** [Contract Address or Component Name]

**Description:**
Provide a concise summary of the vulnerability. Explain what the bug is, which component is affected, and the potential impact on the protocol (e.g., loss of funds, bricking of contracts, unauthorized state changes).

**Impact:**
Detail the financial or operational impact. If funds are at risk, estimate the TVL (Total Value Locked) affected.

**Proof of Concept (PoC):**
*   **Prerequisites:** List any specific network state or account requirements.
*   **Steps to Reproduce:**
    1. Deploy the following test script.
    2. Execute `[command]`.
    3. Observe the state change/loss of funds.
*   **Code Snippet:** (Use the file format below if providing a test file).

**Recommended Mitigation:**
Suggest a specific code change (e.g., "Add a reentrancy guard to function X", "Validate the input parameter Y against the whitelist").

---

### 2. Proof of Concept (PoC) Structure

Para submissões que envolvem Smart Contracts (Solidity), utilize este padrão de arquivo para o seu teste de reprodução (Hardhat/Foundry).

===FILE: test/vulnerability_poc.t.sol===
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Test.sol";
import "../src/TargetContract.sol"; // Adjust path

contract VulnerabilityPoC is Test {
    TargetContract public target;

    function setUp() public {
        // Setup environment state to match the vulnerability conditions
        target = new TargetContract();
    }

    function test_VulnerabilityReproduction() public {
        // 1. Setup malicious actor
        address attacker = address(0x1337);
        vm.startPrank(attacker);

        // 2. Trigger the vulnerability
        // Example: target.withdrawAll();
        
        // 3. Assert the impact
        // assertEq(address(target).balance, 0);
        
        vm.stopPrank();
    }
}
===END_FILE===

---

### 3. Plano de Testes (Passo a Passo para o Pesquisador)

Para garantir que sua submissão seja validada, siga este checklist antes de enviar:

1.  **Verificação de Escopo:** Confirme se o contrato está listado na seção "Assets in Scope" da página da Polygon na Immunefi. Vulnerabilidades em contratos fora do escopo são automaticamente rejeitadas.
2.  **Isolamento:** Certifique-se de que a vulnerabilidade não depende de condições externas (ex: oráculos de terceiros que não fazem parte do ecossistema Polygon).
3.  **Impacto Financeiro:** A Immunefi prioriza bugs que resultam em perda direta de fundos. Se o bug for de "lógica", demonstre claramente como um atacante pode drenar o contrato.
4.  **Reproduzibilidade:** O código da PoC deve rodar sem erros. Se você estiver usando Foundry, certifique-se de que `forge test` passe exatamente onde o bug é exposto.
5.  **Privacidade:** **NUNCA** publique o relatório em repositórios públicos (GitHub/Gist) antes da resolução do bug. Submeta **exclusivamente** através do formulário oficial da Immunefi.

---

### Dicas de Especialista para o Programa Polygon:
*   **Foco em Bridge/L2:** A Polygon valoriza muito bugs relacionados à ponte (Bridge) e ao estado da L2. Verifique inconsistências entre o `RootChainManager` e o `ChildChainManager`.
*   **Severidade:** Não infle a severidade. Se o bug requer condições muito específicas (ex: um admin malicioso ou uma transação de um usuário específico), classifique como *Medium* ou *Low*. A honestidade na classificação aumenta sua reputação com os triagers.
*   **Clareza:** O triager da Immunefi pode não ser o desenvolvedor original. Escreva o relatório como se estivesse explicando para um engenheiro sênior que nunca viu aquele contrato.

**Atenção:** Mantenha suas chaves privadas seguras. Não utilize carteiras com fundos reais para rodar PoCs de vulnerabilidades. Use sempre ambientes de teste (Fork da Mainnet via Alchemy/Infura).