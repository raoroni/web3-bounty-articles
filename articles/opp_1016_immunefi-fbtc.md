Como engenheiro sênior e pesquisador Web3, analisei o programa **FBTC** na Immunefi. O FBTC é um ativo sintético de Bitcoin (BTC) em redes EVM, operando através de um mecanismo de mint/burn e custódia.

Para submissões de Bug Bounty na Immunefi, a qualidade do **Proof of Concept (PoC)** é o fator determinante para a validação da severidade. Abaixo, apresento o template profissional de relatório e o plano de testes estruturado para submissão.

---

### 1. Bug Report Template (Immunefi Standard)

**Title:** [Critical/High] Missing Validation on `[Function Name]` allowing `[Impact]`

**Summary:**
Provide a concise description of the vulnerability. Example: "The `mint` function in `FBTCVault.sol` lacks a check for the `isPaused` state, allowing attackers to mint tokens even during emergency shutdowns."

**Vulnerability Details:**
Explain the root cause. Use technical terms (e.g., reentrancy, integer overflow, access control bypass, oracle manipulation).

**Impact:**
Describe the financial or operational impact. (e.g., "Loss of funds," "Unauthorized minting," "Denial of Service").

**Steps to Reproduce:**
1. Setup environment (Foundry/Hardhat).
2. Deploy the vulnerable contract.
3. Execute the exploit script.
4. Observe the state change/balance drain.

**Supporting Material (PoC):**
(Include the code block below)

---

### 2. Proof of Concept (PoC) Structure (Foundry)

Para submissões na Immunefi, utilize sempre o framework **Foundry**. Abaixo, o template de arquivo de teste para validar a vulnerabilidade.

===FILE: test/Exploit.t.sol===
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Test.sol";
import "../src/FBTCVault.sol"; // Ajuste o caminho conforme o repo

contract ExploitTest is Test {
    FBTCVault public vault;
    address attacker = address(0x1337);

    function setUp() public {
        vault = new FBTCVault();
        vm.deal(attacker, 100 ether);
    }

    function test_VulnerabilityExploit() public {
        vm.startPrank(attacker);
        
        // 1. Setup initial state
        // 2. Trigger the vulnerable function
        // 3. Assert the impact (e.g., balance increased)
        
        assertTrue(vault.balanceOf(attacker) > 0, "Exploit failed: Balance did not increase");
        vm.stopPrank();
    }
}
===END_FILE===

---

### 3. Plano de Testes (Checklist de Auditoria)

Como pesquisador, ao auditar o FBTC, foque nestes vetores de ataque específicos para o ecossistema de BTC sintético:

1.  **Peg/Oracle Manipulation:**
    *   Verifique se o preço do BTC é obtido via Chainlink.
    *   Teste se há *stale prices* ou se o contrato aceita preços de fontes não autorizadas.
2.  **Mint/Burn Logic:**
    *   Verifique se o `msg.sender` tem permissão para realizar o burn.
    *   Verifique se os tokens são devidamente queimados antes da liberação do BTC na camada nativa.
3.  **Emergency Pause:**
    *   Teste se todas as funções críticas (mint, burn, transfer) respeitam o modifier `whenNotPaused`.
4.  **Access Control:**
    *   Verifique se funções administrativas (ex: `setFee`, `updateOracle`) podem ser chamadas por endereços não autorizados.
5.  **Reentrancy:**
    *   Verifique se o padrão `Checks-Effects-Interactions` é seguido em todas as funções que interagem com tokens ERC20 externos.

---

### 4. Instruções para Submissão na Immunefi

1.  **Não envie o relatório por e-mail.** Utilize o formulário oficial na página da Immunefi (link fornecido).
2.  **Seja direto:** O time de triagem (Triage Team) da Immunefi prefere relatórios técnicos curtos e PoCs que rodem "out-of-the-box".
3.  **Privacidade:** Não publique o PoC em repositórios públicos do GitHub antes da correção e do período de *cooldown* da Immunefi.
4.  **Severidade:** Ao classificar, siga a [Immunefi Vulnerability Severity Classification System](https://immunefi.com/immunefi-vulnerability-severity-classification-system/). Se o bug permitir perda direta de fundos, classifique como **Critical**.

**Dica de Engenheiro:** Se você encontrar uma vulnerabilidade, certifique-se de que o seu PoC demonstre a **perda de valor financeiro**. Bugs de lógica que não resultam em perda de fundos ou interrupção de serviço geralmente são classificados como "Low" ou "Informational" e não pagam os $100k.