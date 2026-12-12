# Acesso Remoto Seguro a um Sistema Legado de Aprovações

**Nível:** básico  
**Tema(s):** reverse proxy, API gateway, WAF, autenticação multifator, identity provider (OIDC/SAML), zero trust, privilégio mínimo, auditoria  
**Resumo do problema:**  
Uma empresa usa um sistema interno legado para **aprovação de orçamentos e despesas**. É um monolito web que roda em máquinas virtuais atrás de um load balancer interno, e só pode ser acessado pela rede corporativa ou por **VPN**. O banco de dados é **compartilhado com o ERP** da empresa e contém informações fiscais e estratégicas.

Os aprovadores (diretores e gerentes) viajam muito e precisam aprovar solicitações pelo celular, em aeroportos ou nas instalações de clientes. A VPN é instável, difícil de usar no celular e vira um gargalo: aprovações ficam paradas por dias. Ao mesmo tempo, o sistema **não tem MFA** nem proteção contra ataques web, e expô-lo diretamente na internet seria um risco inaceitável.

O desafio é permitir o **acesso remoto seguro** sem reescrever a aplicação e sem expor o banco de dados.

## Requisitos Funcionais
- Aprovadores devem visualizar e aprovar/recusar solicitações pendentes de fora da rede corporativa, inclusive pelo celular.
- Login com **SSO** corporativo e **MFA**.
- Registrar em trilha de auditoria **quem** aprovou, **quando**, **de onde** (IP, dispositivo) e o que foi aprovado.
- O status das aprovações deve continuar refletindo no ERP como hoje.
- Bloquear acesso de dispositivos ou localizações suspeitas.

## Requisitos Não Funcionais
- **Segurança (crítico)**: TLS ponta a ponta, MFA obrigatório, proteção contra OWASP Top 10 (SQL injection, XSS).
- **Isolamento**: o banco compartilhado nunca pode ficar acessível a partir da internet ou da DMZ.
- **Privilégio mínimo**: o acesso remoto deve permitir apenas as telas e operações de aprovação, não o sistema inteiro.
- **Disponibilidade**: acesso a qualquer hora, mas com baixo volume (algumas centenas de aprovações por dia).
- **Observabilidade**: alertas para tentativas de acesso negadas, falhas de MFA e comportamentos anômalos.

## Restrições
- O código do legado é pouco documentado e não pode sofrer grandes alterações.
- A topologia do banco de dados não pode ser alterada.
- A solução deve ser barata e evitar reescrever a aplicação.

## Detalhes e Pistas de Implementação
- Compare três caminhos:
  1. **Reverse proxy com autenticação** (identity-aware proxy) na frente do legado, publicando só as rotas de aprovação.
  2. **ZTNA / VPN clientless**: acesso baseado em identidade e postura do dispositivo, sem abrir a aplicação para a internet.
  3. **Fachada nova**: um pequeno serviço (BFF) só para aprovações, que conversa com o legado ou com uma API interna, e é o único exposto.
- Coloque um **WAF** e **rate limiting** na borda.
- Integre com o **IdP** corporativo via OIDC/SAML e propague a identidade para o legado (header assinado, por exemplo).
- Faça **allowlist de rotas**: tudo que não for aprovação é bloqueado na borda.
- Se o legado não registra auditoria suficiente, a camada de borda pode registrar.

## Extensões / Perguntas de Reflexão (Opcional)
- Se o legado não entende OIDC, como ele "sabe" quem é o usuário que está aprovando?
- Qual o risco de um aprovador ter o celular roubado com a sessão aberta? Como limitar?
- A fachada nova deveria escrever direto no banco compartilhado ou passar pelo legado?
- Este pode ser o primeiro passo de uma modernização maior? Como evitar que vire mais um legado?

## Diagrama Conceitual (Mermaid)
```mermaid
flowchart LR
  A[Aprovador - Celular / Notebook] --> EDGE[WAF + Rate Limit]
  EDGE --> IAP[Proxy com Autenticação / ZTNA]
  IAP <--> IDP[Identity Provider - SSO + MFA]

  subgraph Rede Corporativa
    IAP -- só rotas de aprovação --> LB[Load Balancer Interno]
    LB --> LEG[Monolito de Aprovações]
    LEG --> DB[(Banco Compartilhado com ERP)]
    ERP[ERP] --> DB
  end

  IAP --> AUD[(Trilha de Auditoria)]
  IAP -.-> OBS[Alertas e Monitoramento]
```

## Desafio

Evoluir a solução para:

* 1 sistema legado / 200 aprovadores
* 10 sistemas legados internos / 5.000 usuários remotos
* Toda a empresa sem VPN (modelo zero trust)
