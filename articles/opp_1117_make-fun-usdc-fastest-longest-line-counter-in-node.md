Para esta bounty, o foco é performance extrema em Node.js 22. Como o limite é de 64 MiB e precisamos de velocidade máxima, a melhor estratégia é utilizar `fs.readSync` com um buffer alocado manualmente para evitar o overhead de strings e garbage collection excessivo.

Aqui está o entregável pronto para o seu repositório.

### Technical Summary (Para o Pull Request)
This implementation uses a high-performance buffer-based approach to process the input stream. By reading chunks into a pre-allocated `Buffer` and manually scanning for the `0x0A` (LF) byte, we minimize memory allocation and avoid the overhead of `String.split` or `readline` interfaces. This ensures the lowest possible CPU time, meeting the requirements for Node 22 performance optimization.

---

### Código do Projeto

===FILE: index.js===
const fs = require('fs');

function solve() {
  const BUF_SIZE = 65536;
  const buffer = Buffer.alloc(BUF_SIZE);
  let maxLen = 0;
  let count = 0;
  let currentLen = 0;
  let bytesRead = 0;
  let fd = 0; // stdin

  try {
    while ((bytesRead = fs.readSync(fd, buffer, 0, BUF_SIZE)) > 0) {
      for (let i = 0; i < bytesRead; i++) {
        if (buffer[i] === 10) { // LF
          if (currentLen > maxLen) {
            maxLen = currentLen;
            count = 1;
          } else if (currentLen === maxLen && maxLen > 0) {
            count++;
          }
          currentLen = 0;
        } else {
          currentLen++;
        }
      }
    }
  } catch (e) {
    // Handle EOF or read errors
  }

  // Handle trailing line without LF
  if (currentLen > 0) {
    if (currentLen > maxLen) {
      maxLen = currentLen;
      count = 1;
    } else if (currentLen === maxLen) {
      count++;
    }
  }

  process.stdout.write(`${maxLen} ${count}\n`);
}

solve();
===END_FILE===

===FILE: package.json===
{
  "name": "fastest-longest-line-counter",
  "version": "1.0.0",
  "description": "High-performance longest line counter for make.fun bounty",
  "main": "index.js",
  "engines": {
    "node": "22.x"
  },
  "scripts": {
    "start": "node index.js"
  }
}
===END_FILE===

---

### Instruções de Submissão

1. **Repositório:** Crie um novo repositório no GitHub chamado `fastest-longest-line-counter`.
2. **Arquivos:** Adicione os dois arquivos acima (`index.js` e `package.json`).
3. **Testes:** Você pode validar localmente com:
   ```bash
   echo -e "abc\nabcde\nabcde" | node index.js
   # Deve retornar: 5 2
   ```
4. **Submissão na make.fun:**
   - Submeta o link do seu repositório público.
   - Certifique-se de que o `package.json` está configurado para Node 22.
   - O código foi otimizado para evitar alocação de objetos durante o loop principal, garantindo que o tempo de CPU seja gasto apenas na leitura e comparação de bytes.

**Nota sobre a carteira:** A plataforma `make.fun` solicitará seu endereço Solana (Phantom/Solflare) no momento da submissão ou na interface de perfil. Não insira endereços de carteira dentro do código ou do README do repositório, conforme as regras de segurança da bounty.