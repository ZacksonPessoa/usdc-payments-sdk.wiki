# USDC Payments SDK for Stellar (Web & Mobile)

SDK para facilitar pagamentos com **USDC na Stellar**, focado em uso **Web e Mobile**, com uma experiência simples para:
- criar e gerenciar wallet
- enviar/receber pagamentos
- consultar saldo e histórico
- integrar com apps (React / React Native / Node)

> Objetivo: reduzir a complexidade do Stellar SDK “puro” e entregar uma camada de alto nível pronta para produto.

---

## Status do Projeto
- **Fase atual:** documentação + estrutura inicial
- **Versão:** 0.x (MVP em construção)
- **Rede suportada:** Testnet (inicialmente), Mainnet (planejado)

---

## Principais Recursos (MVP)
- Inicialização do SDK com config (rede, RPC/Horizon, etc.)
- Wallet:
  - gerar/importar seed (se aplicável)
  - obter public key
- USDC:
  - checar se trustline existe
  - criar trustline (quando necessário)
  - consultar saldo de USDC
- Pagamentos:
  - enviar USDC
  - obter hash/resultado da transação
- Utilitários:
  - validação de endereço
  - formatação de valores
  - handling de erros padronizado

---

## Quick Start (visão geral)
> Esta seção é um resumo. O passo a passo completo fica em **Getting Started**.

1. Instale o pacote
2. Configure o SDK (testnet)
3. Gere/importe wallet
4. Crie trustline do USDC (se preciso)
5. Envie USDC

---

## Documentação (páginas)
- **Getting Started**
- **Installation**
- **Configuration**
- **Wallet**
- **USDC (Trustline & Balance)**
- **Payments (Send/Receive)**
- **Examples**
- **Error Handling**
- **Security & Best Practices**
- **Roadmap**

---

## Roadmap (alto nível)
### 0.1 (MVP)
- Wallet + Balance + Trustline + Send USDC
- Exemplos Web e Mobile
- Documentação completa

### 0.2
- Recebimento/monitoramento (polling / streams)
- Retry/timeout/backoff
- Melhorias de DX (logs, types, utils)

### 1.0
- Estabilização de API
- Mainnet ready
- Templates prontos (Starter Kits)

---

## Contribuição
Pull requests são bem-vindos.
- Abra uma issue com o contexto
- Proponha abordagem
- Envie PR pequeno e bem explicado

---

## Licença
Definir (MIT recomendado para SDK).

