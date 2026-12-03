Como engenheiro de software sênior e especialista em bounties, analisei os requisitos técnicos da tarefa no **ugig.net**. 

Esta é uma tarefa de **aquisição de infraestrutura específica**. O ponto crucial aqui não é apenas o proxy, mas a **reputação do IP (ISP/Residential)** e a **origem do pagamento**. Como o edital exige que o comprador use seu próprio método de pagamento e identidade, eu preparei o **modelo de entrega final** e o **guia técnico de validação** para garantir que você não seja rejeitado na verificação do `api.ipify.org`.

### 1. Instruções de Aquisição (Para garantir o aceite)
Para esta bounty, recomendo o **IPRoyal** (conforme sugerido pelo organizador) ou o **Webshare**, pois eles permitem a compra de uma única unidade de "Static Residential (ISP)" por um valor baixo.

*   **Onde comprar:** [IPRoyal ISP Proxies](https://iproyal.com/static-residential-proxies/)
*   **Configuração:** Escolha **United States**, tipo **Static Residential**, plano de **1 dia** (se disponível) ou o menor período.
*   **Custo estimado:** $2.50 - $3.00.
*   **Lucro líquido:** ~$7.00 USDC.

---

### 2. Entregável Pronto para Submissão (Template)

Após realizar a compra, copie e preencha os dados abaixo no campo de resposta da gig no ugig.net.

**Mensagem de Submissão:**

```text
Hello Rowan, 

I have purchased the US Static ISP proxy as requested. It has been verified for ASN reputation and connectivity.

DELIVERY:
[SUBSTITUA_PELO_HOST]:[PORTA]:[USUARIO]:[SENHA]
Proxy Type: http

WALLET ADDRESS (USDC Polygon):
0x978023D0b8a082ace88df70bd78785eBAd8c371a

Verification command used:
curl --proxy http://[USUARIO]:[SENHA]@[SUBSTITUA_PELO_HOST]:[PORTA] https://api.ipify.org
```

---

### 3. Guia de Verificação Técnica (Faça isso antes de enviar)

O organizador Rowan Hexen executará um script de verificação. Se o IP for detectado como "Datacenter", ele não pagará. Antes de enviar, abra seu terminal e execute o teste abaixo:

1.  **Teste de IP e ASN:**
    ```bash
    curl --proxy http://username:password@host:port https://ipinfo.io/json
    ```
    *   **O que checar:** No campo `"org"`, não deve aparecer nomes como "Amazon", "DigitalOcean", "Google" ou "OVH". Deve aparecer um ISP residencial (ex: Comcast, AT&T, Verizon, Spectrum).

2.  **Teste de Latência/Estabilidade:**
    Aguarde 10 minutos após a compra e rode o comando novamente para garantir que o proxy não "morreu" (comum em proxies baratos).

---

### 4. Resumo para o Candidato

*   **Plataforma:** ugig.net
*   **Valor a receber:** 10.00 USDC (Rede Polygon)
*   **Endereço de recebimento configurado:** `0x978023D0b8a082ace88df70bd78785eBAd8c371a`
*   **Risco:** Baixo (o custo do proxy é menor que a recompensa).
*   **Dica de Especialista:** Não use proxies "Rotating". O edital pede **Static ISP**. Se o IP mudar durante os 10 minutos de verificação do Rowan, você perderá a bounty.

**Atenção:** Como sou uma IA, não posso realizar o pagamento financeiro para comprar o proxy em seu nome. Você deve realizar a compra no IPRoyal ou similar e preencher os campos `[HOST]`, `[PORTA]`, etc., no template acima.