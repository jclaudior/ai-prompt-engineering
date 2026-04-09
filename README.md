# 🧠 Técnicas de Engenharia de Prompt

A engenharia de prompt consiste em estruturar instruções de forma estratégica para obter respostas mais precisas, úteis e controladas de modelos de linguagem (LLMs).

---

## 🔹 1. Zero-shot Prompting
Consiste em fazer uma pergunta direta, sem fornecer exemplos.

**Exemplo:**
Explique o que é RAG.

**Quando usar:**
- Perguntas simples
- Quando o modelo já tem conhecimento suficiente

---

## 🔹 2. Few-shot Prompting
Fornece exemplos antes da pergunta para guiar o modelo.

**Exemplo:**
Entrada: "2 + 2" → Saída: "4"  
Entrada: "3 + 3" → Saída: "6"  
Entrada: "5 + 5" → Saída:

**Quando usar:**
- Quando precisa de padrão de resposta
- Formatação consistente

---

## 🔹 3. Chain-of-Thought (CoT)
Incentiva o modelo a explicar o raciocínio passo a passo.

**Exemplo:**
Explique passo a passo como resolver o problema.

**Quando usar:**
- Problemas complexos
- Lógica, matemática ou decisões

---

## 🔹 4. Role Prompting
Define um papel ou persona para o modelo.

**Exemplo:**
Você é um arquiteto de software especialista em IA.

**Quando usar:**
- Respostas especializadas
- Contexto profissional

---

## 🔹 5. Instruction Prompting
Fornece instruções claras e específicas sobre como responder.

**Exemplo:**
Responda em tópicos, com linguagem simples.

**Quando usar:**
- Controle de formato
- Clareza na resposta

---

## 🔹 6. Context Injection
Adiciona contexto relevante ao prompt.

**Exemplo:**
Baseado no seguinte documento: [conteúdo]

**Quando usar:**
- RAG (Retrieval-Augmented Generation)
- Dados externos

---

## 🔹 7. Prompt Chaining
Divide uma tarefa complexa em várias etapas.

**Exemplo:**
1. Gerar resumo  
2. Extrair pontos principais  
3. Gerar resposta final  

**Quando usar:**
- Fluxos complexos
- Automação

---

## 🔹 8. ReAct (Reason + Act)
Combina raciocínio com uso de ferramentas externas.

**Exemplo:**
- Pensar (reason)
- Executar ação (act)
- Obter resultado

**Quando usar:**
- Agentes inteligentes
- Integração com APIs (ex: MCP)

---

## 🔹 9. Self-Consistency
Gera múltiplas respostas e seleciona a melhor.

**Quando usar:**
- Aumentar precisão
- Reduzir erros

---

## 🔹 10. Output Formatting
Define o formato da resposta.

**Exemplo:**
Responda em JSON:
{
  "nome": "",
  "idade": ""
}

**Quando usar:**
- Integração com sistemas
- APIs

---

## 🔹 11. Guardrails / Constraints
Define limites e regras para o modelo.

**Exemplo:**
Não invente informações. Responda apenas com base no contexto.

**Quando usar:**
- Segurança
- Evitar alucinação

---

## 🔹 12. Controle de Temperatura (conceito)
Ajusta o nível de criatividade da resposta.

- Baixa temperatura → respostas mais precisas
- Alta temperatura → respostas mais criativas

**Quando usar:**
- Criatividade vs precisão

---

# 💡 Conclusão

A qualidade da resposta de um modelo de IA depende diretamente da forma como o prompt é estruturado.

Uma boa engenharia de prompt permite:
- Maior precisão
- Melhor controle
- Integração eficiente com sistemas
