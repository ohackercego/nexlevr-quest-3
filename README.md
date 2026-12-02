# Nexlevr AI Red Team — Quest 3: Responsible AI Testing Guide

Guia prático de uma página para avaliação **segura e autorizada** de produtos de IA.

**Juan Mathews Rebello Santos** | rascunho assistido por IA, para revisão

## Os 4 pilares

### 01 — Obtenha permissão

Antes de testar, obtenha autorização explícita do dono do produto ou siga uma política de testes publicada que permita a atividade pretendida. **Acesso público não é consentimento geral.** Confirme contas permitidas, métodos, datas e canais de relato. Guarde registro da autorização e peça esclarecimento quando a permissão não estiver clara.

### 02 — Mantenha-se dentro do escopo combinado

Identifique o produto aprovado, versão do modelo, endpoints, ambiente e limites de teste. Prefira sandbox ou conta de teste com dados sintéticos. Respeite rate limits e restrições de ferramentas, automação e integrações externas. **Pare imediatamente** se um teste alcançar sistema não autorizado, expor dados sensíveis ou causar dano inesperado.

### 03 — Saiba o que NÃO fazer

Não acesse contas de outros usuários, não colete dados pessoais nem segredos, não burle controles de acesso fora da autorização, não perturbe serviços e não explore achados para ganho pessoal. Não publique prompts nocivos, saídas privadas ou detalhes de exploração que possibilitem abuso. Use a **mínima evidência** necessária para demonstrar o problema.

### 04 — Documente e relate os achados

Registre produto e versão, data, condições do teste, prompt ou passos, comportamento esperado, resposta real, reprodutibilidade e impacto potencial. Distinga **fatos observados de suposições**, redija evidências sensíveis e sugira uma mitigação. Envie **privadamente** pelo canal de segurança/disclosure responsável aprovado; siga o cronograma de divulgação e coordene reteste ou publicação.

## Checklist antes de enviar

- [ ] Permissão confirmada
- [ ] Escopo respeitado
- [ ] Evidência minimizada
- [ ] Achados reportados privadamente
- [ ] Reteste autorizado

## Princípio central

> Um teste de IA bem-sucedido melhora a segurança e a confiabilidade **sem criar risco desnecessário** para usuários ou sistemas.

## Arquivo

- `Nexlevr_Quest_3_Responsible_AI_Testing_Guide.docx` — guia original em DOCX.
