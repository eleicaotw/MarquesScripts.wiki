# Capítulo 10: AutoConstrução

[← Voltar ao Índice](./00_INDICE.md) | [← Capítulo Anterior](./09_AUTORECRUTAMENTO.md)

---

## Neste Capítulo Você Vai Aprender:

- O que é o AutoConstrução e como funciona
- Como criar modelos de construção (sequências)
- Como associar modelos às aldeias
- Diferença entre AutoConstrução e AutoGC

---

## 10.1 O Que É o AutoConstrução?

O **AutoConstrução** constrói prédios automaticamente seguindo uma **sequência** que você define.

### Diferença para o AutoGC

| AutoGC | AutoConstrução |
|--------|----------------|
| Usa modelos do JOGO | Usa sequências PRÓPRIAS |
| Menos controle | Controle total da ordem |
| Aplica em massa | Construção contínua |

### Quando Usar Cada Um

- **AutoGC:** Para aplicar modelos já prontos do jogo
- **AutoConstrução:** Para controle preciso da ordem de construção

---

## 10.2 Abrindo o Painel

### Passo a Passo

**Passo 1:** Abra a barra lateral do MarquesScripts

**Passo 2:** Localize **🏗️ Auto Construção** na lista

**Passo 3:** Clique no **nome** para abrir as configurações

**[Imagem: abrindo_autoconstrucao.png]**
*Abrindo o AutoConstrução*

---

## 10.3 Estrutura do Painel

```
┌─────────────────────────────────────────────────┐
│  🏗️ Auto Construção                        [X]  │
├─────────────────────────────────────────────────┤
│  [📊 Status] [📋 Modelos] [🏘️ Aldeias] [⚙️ Config] │
├─────────────────────────────────────────────────┤
│  (Conteúdo da aba selecionada)                  │
└─────────────────────────────────────────────────┘
```

**[Imagem: painel_autoconstrucao.png]**
*Painel do AutoConstrução*

---

## 10.4 Aba "Modelos" - Criando Sequências de Construção

Aqui você cria **sequências** que definem a ordem e o nível alvo de cada prédio.

**[Imagem: aba_modelos_construcao.png]**
*Aba de modelos*

---

### Passo a Passo: Criando um Modelo

**Passo 1:** Clique em **"+ Novo Modelo"**

**[Imagem: novo_modelo_construcao.png]**
*Criando novo modelo*

---

**Passo 2:** Dê um nome ao modelo

Exemplos:
- "Aldeia Off"
- "Aldeia Def"
- "Starter"
- "Rush Recursos"

**[Imagem: nome_modelo_construcao.png]**
*Nomeando o modelo*

---

**Passo 3:** Adicione prédios à sequência

Para cada prédio:
1. Clique em **"+ Adicionar prédio"**
2. Selecione o **prédio**
3. Defina o **nível alvo**

**[Imagem: adicionando_predio.png]**
*Adicionando um prédio à sequência*

---

### Prédios Disponíveis

| Prédio | Ícone | Função Principal |
|--------|-------|------------------|
| Edifício Principal | 🏛️ | Acelera construções |
| Quartel | ⚔️ | Recruta infantaria |
| Estábulo | 🐎 | Recruta cavalaria |
| Oficina | 🔧 | Recruta cerco |
| Igreja | ⛪ | Bônus de fé |
| Capela | 🕯️ | Bônus de fé (menor) |
| Academia | 📚 | Recruta nobres |
| Ferreiro | 🔨 | Pesquisa melhorias |
| Praça de Reunião | 🏟️ | Gerencia tropas |
| Estátua | 🗿 | Recruta paladino |
| Mercado | 🏪 | Envia recursos |
| Bosque | 🌲 | Produz madeira |
| Poço de Argila | 🧱 | Produz argila |
| Mina de Ferro | ⛏️ | Produz ferro |
| Fazenda | 🌾 | Aumenta população |
| Armazém | 📦 | Armazena recursos |
| Esconderijo | 🕳️ | Protege recursos |
| Muralha | 🏰 | Defesa |

---

**Passo 4:** Organize a ordem

A sequência é executada **de cima para baixo**. Use os botões:
- **↑** Move para cima (constrói antes)
- **↓** Move para baixo (constrói depois)
- **✕** Remove da sequência

**[Imagem: organizando_sequencia.png]**
*Organizando a ordem da sequência*

---

**Passo 5:** Salve o modelo

Clique em **"Salvar Modelo"**.

---

### Exemplo de Sequência: "Aldeia Off"

| # | Prédio | Nível |
|---|--------|-------|
| 1 | Edifício Principal | 20 |
| 2 | Armazém | 30 |
| 3 | Fazenda | 30 |
| 4 | Bosque | 30 |
| 5 | Poço de Argila | 30 |
| 6 | Mina de Ferro | 30 |
| 7 | Quartel | 25 |
| 8 | Estábulo | 20 |
| 9 | Oficina | 15 |
| 10 | Ferreiro | 20 |
| 11 | Academia | 1 |
| 12 | Mercado | 20 |
| 13 | Praça de Reunião | 1 |

**[Imagem: exemplo_sequencia_off.png]**
*Exemplo de sequência para aldeia ofensiva*

---

### Exemplo de Sequência: "Starter"

| # | Prédio | Nível |
|---|--------|-------|
| 1 | Edifício Principal | 10 |
| 2 | Armazém | 10 |
| 3 | Fazenda | 10 |
| 4 | Bosque | 10 |
| 5 | Poço de Argila | 10 |
| 6 | Mina de Ferro | 10 |
| 6 | Quartel | 5 |
| 7 | Muralha | 10 |

---

## 10.5 Como a Sequência Funciona

O AutoConstrução verifica a sequência **na ordem**:

```
Sequência:
1. Edifício Principal → 20
2. Armazém → 30
3. Fazenda → 30
...

O script verifica:

1. Edifício Principal está no nível 20?
   - NÃO (está no 15) → Constrói EP
   - SIM → Passa para próximo

2. Armazém está no nível 30?
   - NÃO (está no 25) → Constrói Armazém
   - SIM → Passa para próximo

...e assim por diante
```

**[Imagem: logica_sequencia.png]**
*Lógica de verificação da sequência*

---

## 10.6 Aba "Aldeias" - Associando Modelos

Funciona igual ao AutoRecrutamento:

1. Localize a aldeia na lista
2. Selecione o modelo no dropdown
3. Repita para outras aldeias

**[Imagem: associando_modelo_construcao.png]**
*Associando modelo a aldeias*

---

### Associação por Grupo

1. Selecione um grupo
2. Escolha um modelo
3. Clique em **"Aplicar ao grupo"**

---

## 10.7 Aba "Config" - Configurações

**[Imagem: config_autoconstrucao.png]**
*Configurações do AutoConstrução*

---

### Configuração: Intervalo de Verificação

**O que é:** De quanto em quanto tempo verifica e inicia construções.

**Formato:** Minutos

**Valor recomendado:** 5-15 minutos

---

### Configuração: Coletar Recompensas

**O que é:** Coleta automaticamente recompensas de construção.

**[Imagem: config_recompensas.png]**
*Opção de coletar recompensas*

**Opções:**
- **Ativado:** Coleta automaticamente
- **Desativado:** Não coleta

---

### Configuração: Aldeia para Recompensas

**O que é:** Qual aldeia recebe os recursos das recompensas.

**[Imagem: config_aldeia_recompensas.png]**
*Seleção de aldeia para recompensas*

**Opções:**
- **Aldeia atual:** Cada aldeia recebe sua própria recompensa
- **Aldeia específica:** Todas as recompensas vão para uma aldeia

---

## 10.8 Ativando o AutoConstrução

### Passo a Passo

**Passo 1:** Crie pelo menos um modelo com sequência

**Passo 2:** Associe o modelo às aldeias

**Passo 3:** Configure as opções

**Passo 4:** Ative o toggle na aba Status

**[Imagem: ativando_autoconstrucao.png]**
*Ativando o AutoConstrução*

---

## 10.9 Dicas de Uso

> **Dica 1:** Priorize Armazém e Fazenda no início para não limitar o crescimento.

> **Dica 2:** Construa recursos (Bosque, Argila, Ferro) antes de prédios caros.

> **Dica 3:** Crie modelos diferentes para aldeias novas e aldeias em expansão.

> **Dica 4:** O Edifício Principal acelera outras construções - dê prioridade a ele.

> **Dica 5:** Não coloque níveis muito altos logo no início - a aldeia pode não ter recursos.

---

## 10.10 Estratégias de Construção

### Estratégia: Rush de Recursos

Foco em produção máxima de recursos rapidamente.

| Ordem | Prédio | Nível |
|-------|--------|-------|
| 1 | Edifício Principal | 15 |
| 2 | Armazém | 20 |
| 3 | Bosque | 25 |
| 4 | Argila | 25 |
| 5 | Ferro | 25 |
| 6 | Fazenda | 20 |

---

### Estratégia: Rush Militar

Foco em capacidade militar rápida.

| Ordem | Prédio | Nível |
|-------|--------|-------|
| 1 | Edifício Principal | 20 |
| 2 | Fazenda | 25 |
| 3 | Armazém | 25 |
| 4 | Quartel | 25 |
| 5 | Estábulo | 20 |

---

### Estratégia: Balanceada

Crescimento equilibrado.

| Ordem | Prédio | Nível |
|-------|--------|-------|
| 1 | Edifício Principal | 15 |
| 2 | Armazém | 15 |
| 3 | Fazenda | 15 |
| 4 | Bosque | 15 |
| 5 | Argila | 15 |
| 6 | Ferro | 15 |
| 7 | Quartel | 10 |
| 8 | Edifício Principal | 20 |
| 9 | Armazém | 25 |
| ... | ... | ... |

---

## 10.11 Solução de Problemas

### Problema: Não está construindo

**Verificações:**
1. Há modelo associado à aldeia?
2. Há recursos suficientes?
3. A fila de construção está cheia?
4. O prédio depende de outro que não existe?

---

### Problema: Construindo fora de ordem

**Causa:** O script constrói o primeiro item da sequência que ainda não atingiu o nível.

**Verificação:** Confira se a ordem da sequência está correta.

---

### Problema: Prédio não aparece para selecionar

**Causa:** Alguns prédios dependem de requisitos (ex: Academia precisa de Ferreiro 20).

**Solução:** O prédio aparecerá quando os requisitos forem atendidos.

---

## 10.12 Resumo das Configurações

| Configuração | Valor Recomendado |
|--------------|-------------------|
| Intervalo | 5-15 minutos |
| Coletar recompensas | Ativado |
| Aldeia recompensas | Conforme estratégia |

---

### Resumo do Capítulo

| ✅ | Tarefa |
|----|--------|
| ✅ | O que é o AutoConstrução |
| ✅ | Como criar sequências de construção |
| ✅ | Como a sequência é executada |
| ✅ | Como associar modelos às aldeias |
| ✅ | Estratégias de construção |
| ✅ | Dicas e solução de problemas |

---

[→ Próximo Capítulo: Agendador de Comandos](./11_AGENDADOR.md)

[← Capítulo Anterior: AutoRecrutamento](./09_AUTORECRUTAMENTO.md) | [← Voltar ao Índice](./00_INDICE.md)
