# Capítulo 6: AutoGC (Gerenciador de Conta)

[← Voltar ao Índice](./00_INDICE.md) | [← Capítulo Anterior](./05_AUTOCOLETA.md)

---

## Neste Capítulo Você Vai Aprender:

- O que é o AutoGC e para que serve
- Como usar os modelos do jogo
- Como configurar construção, tropas e pesquisas em massa
- Passo a passo completo de configuração

---

## 6.1 O Que É o AutoGC?

O **AutoGC** (Gerenciador de Conta) aplica automaticamente **modelos** de construção, recrutamento e pesquisa em todas as aldeias de um grupo.

### O Que São "Modelos" no Jogo?

No Tribal Wars, você pode criar **modelos** (templates) que definem configurações padrão. Por exemplo:

| Tipo | O Que Define |
|------|--------------|
| **Modelo de Construção** | Quais prédios construir e até qual nível |
| **Modelo de Tropas** | Quais tropas recrutar e quantas |
| **Modelo de Pesquisa** | Quais tecnologias pesquisar |

O AutoGC pega esses modelos que você cria no jogo e **aplica em massa** em várias aldeias de uma vez.

**[Imagem: modelos_no_jogo.png]**
*Modelos no Gerenciador de Conta do jogo*

---

## 6.2 Por Que Usar o AutoGC?

### Sem AutoGC (Manual)

Para aplicar um modelo em 50 aldeias:
1. Abrir o Gerenciador de Conta
2. Selecionar o modelo
3. Selecionar as aldeias uma por uma
4. Clicar em aplicar
5. **Repetir isso várias vezes ao longo do dia**

**Tempo estimado:** 10-20 minutos por ciclo

### Com AutoGC (Automático)

1. Configurar uma vez
2. Ativar o script
3. **Ele faz tudo automaticamente**

**Tempo estimado:** 2 minutos para configurar, depois 0 minutos

---

## 6.3 Abrindo o Painel do AutoGC

### Passo a Passo

**Passo 1:** Abra a barra lateral do MarquesScripts

**Passo 2:** Localize **👷🏻‍♂️ AutoGC** na lista

**Passo 3:** Clique no **nome** para abrir as configurações

**[Imagem: abrindo_autogc.png]**
*Abrindo o painel do AutoGC*

---

## 6.4 Conhecendo o Painel do AutoGC

O painel do AutoGC é organizado em **abas**:

```
┌─────────────────────────────────────────┐
│  🔧 AutoGC - MarquesScripts        [X]  │
├─────────────────────────────────────────┤
│ [📊 Status] [⚙️ Config] [🏗️ Construção] │
│ [⚔️ Tropas] [🔎 Pesquisas]              │
├─────────────────────────────────────────┤
│  (Conteúdo da aba selecionada)          │
└─────────────────────────────────────────┘
```

**[Imagem: painel_autogc_abas.png]**
*Painel do AutoGC com suas abas*

---

## 6.5 Aba "Status"

Mostra o estado atual do AutoGC.

**[Imagem: autogc_aba_status.png]**
*Aba Status do AutoGC*

### Elementos da Aba

| Elemento | Descrição |
|----------|-----------|
| **Toggle principal** | Liga/desliga o AutoGC |
| **Barra de progresso** | Mostra andamento durante execução |
| **Timer** | Tempo para próxima execução |

---

## 6.6 Aba "Config" - Configurações Gerais

**[Imagem: autogc_aba_config.png]**
*Aba de configurações do AutoGC*

### Configuração: Intervalo Entre Execuções

**O que é:** De quanto em quanto tempo o AutoGC aplica os modelos.

**Formato:** Horas (aceita decimais)

**Exemplos:**
- `1` = A cada 1 hora
- `0.5` = A cada 30 minutos
- `3` = A cada 3 horas

> **Dica:** Intervalos de 1-3 horas são ideais. Muito curto pode ser desnecessário; muito longo pode atrasar construções.

---

### Botões de Ação

| Botão | O Que Faz |
|-------|-----------|
| **💾 Salvar Configurações** | Salva todas as alterações feitas |
| **▶️ Executar Agora** | Executa o AutoGC imediatamente (sem esperar o timer) |

---

## 6.7 Aba "Construção" - Modelos de Construção

Esta aba permite configurar quais modelos de construção aplicar em quais grupos de aldeias.

**[Imagem: autogc_aba_construcao.png]**
*Aba de construção do AutoGC*

### Como Funciona

Você cria **pares** de:
- **Grupo de aldeias** (quais aldeias serão afetadas)
- **Modelo de construção** (qual modelo aplicar)

### Passo a Passo para Adicionar

**Passo 1:** Clique no botão **"+ Adicionar"**

**[Imagem: autogc_adicionar_construcao.png]**
*Botão para adicionar configuração de construção*

---

**Passo 2:** Selecione o **Grupo de Aldeias**

No primeiro dropdown, escolha o grupo que receberá o modelo.

**[Imagem: autogc_selecionar_grupo.png]**
*Selecionando o grupo de aldeias*

---

**Passo 3:** Selecione o **Modelo de Construção**

No segundo dropdown, escolha o modelo a ser aplicado.

**[Imagem: autogc_selecionar_modelo.png]**
*Selecionando o modelo de construção*

> **Nota:** Os modelos que aparecem aqui são os que você criou no Gerenciador de Conta do jogo.

---

**Passo 4:** Repita para outros grupos (se necessário)

Você pode adicionar múltiplas combinações. Por exemplo:
- Grupo "Ofensivas" → Modelo "Off Full"
- Grupo "Defensivas" → Modelo "Def Full"
- Grupo "Novas" → Modelo "Starter"

---

### Reorganizando e Removendo

| Botão | Função |
|-------|--------|
| **↑** | Move o item para cima (maior prioridade) |
| **↓** | Move o item para baixo (menor prioridade) |
| **✕** | Remove o item |

**[Imagem: autogc_botoes_organizacao.png]**
*Botões de organização*

---

## 6.8 Aba "Tropas" - Modelos de Recrutamento

Funciona da mesma forma que a aba Construção, mas para **recrutamento de tropas**.

**[Imagem: autogc_aba_tropas.png]**
*Aba de tropas do AutoGC*

### Passo a Passo

1. Clique em **"+ Adicionar"**
2. Selecione o **Grupo de aldeias**
3. Selecione o **Modelo de tropas**
4. Repita conforme necessário

### Exemplo de Configuração

| Grupo | Modelo |
|-------|--------|
| Ofensivas | Ataque Full |
| Defensivas | Defesa Full |
| Farm | LC + Spy |

---

## 6.9 Aba "Pesquisas" - Modelos de Pesquisa

Funciona da mesma forma, mas para **pesquisas de tecnologia**.

**[Imagem: autogc_aba_pesquisas.png]**
*Aba de pesquisas do AutoGC*

### Passo a Passo

1. Clique em **"+ Adicionar"**
2. Selecione o **Grupo de aldeias**
3. Selecione o **Modelo de pesquisa**
4. Repita conforme necessário

---

## 6.10 Configuração Completa - Exemplo Prático

Vamos configurar um AutoGC completo para uma conta típica:

### Cenário

Você tem:
- 20 aldeias ofensivas
- 30 aldeias defensivas
- 10 aldeias novas (em construção)

### Preparação no Jogo

**Primeiro, crie os grupos no jogo:**
1. Grupo "Ofensivas" com suas 20 aldeias off
2. Grupo "Defensivas" com suas 30 aldeias def
3. Grupo "Novas" com suas 10 aldeias em construção

**Segundo, crie os modelos no jogo:**
1. Modelo de construção "Build Off"
2. Modelo de construção "Build Def"
3. Modelo de construção "Build Starter"
4. Modelo de tropas "Tropas Off"
5. Modelo de tropas "Tropas Def"
6. Modelo de pesquisa "Pesquisa Off"
7. Modelo de pesquisa "Pesquisa Def"

---

### Configuração no AutoGC

**Na aba Construção, adicione:**

| # | Grupo | Modelo |
|---|-------|--------|
| 1 | Ofensivas | Build Off |
| 2 | Defensivas | Build Def |
| 3 | Novas | Build Starter |

**Na aba Tropas, adicione:**

| # | Grupo | Modelo |
|---|-------|--------|
| 1 | Ofensivas | Tropas Off |
| 2 | Defensivas | Tropas Def |

**Na aba Pesquisas, adicione:**

| # | Grupo | Modelo |
|---|-------|--------|
| 1 | Ofensivas | Pesquisa Off |
| 2 | Defensivas | Pesquisa Def |

**Na aba Config:**
- Intervalo: `2` (horas)

**Salve e ative!**

**[Imagem: autogc_configuracao_completa.png]**
*Configuração completa do AutoGC*

---

## 6.11 Ativando o AutoGC

### Passo a Passo

**Passo 1:** Certifique-se de que todas as configurações estão salvas

Clique em **"💾 Salvar Configurações"** na aba Config.

---

**Passo 2:** Ative o toggle na aba Status

**[Imagem: autogc_ativando.png]**
*Ativando o AutoGC*

---

**Resultado:**

O AutoGC começará a funcionar:
1. Na primeira execução, ele aplicará todos os modelos configurados
2. Depois, aguardará o intervalo configurado
3. Repetirá o processo continuamente

---

## 6.12 Dicas de Uso

> **Dica 1:** Crie modelos específicos para cada tipo de aldeia. Não use um modelo genérico para tudo.

> **Dica 2:** Revise seus modelos no jogo periodicamente. O AutoGC aplica exatamente o que está configurado lá.

> **Dica 3:** Use intervalos maiores se você está com recursos limitados (o modelo não fará nada se não houver recursos).

> **Dica 4:** Combine o AutoGC com o AutoRecrutamento para ter controle mais fino sobre o recrutamento.

---

## 6.13 Solução de Problemas

### Problema: Não aparece nenhum modelo para selecionar

**Causa:** Você não tem modelos criados no jogo.

**Solução:**
1. Vá ao Gerenciador de Conta no jogo
2. Crie os modelos desejados
3. Recarregue a página
4. Abra o AutoGC novamente

---

### Problema: O modelo não está sendo aplicado

**Verificações:**
1. O AutoGC está ativo (toggle verde)?
2. As aldeias estão no grupo correto?
3. Há recursos suficientes nas aldeias?
4. O intervalo já passou?

---

### Problema: Construções não iniciam

**Causa provável:** Sem recursos ou fila de construção cheia.

**Solução:** O AutoGC aplica o modelo, mas a construção só começa se houver recursos disponíveis.

---

## 6.14 Resumo das Configurações

| Aba | O Que Configurar |
|-----|------------------|
| Config | Intervalo (2-3 horas recomendado) |
| Construção | Grupo + Modelo para cada tipo de aldeia |
| Tropas | Grupo + Modelo para cada tipo de aldeia |
| Pesquisas | Grupo + Modelo para cada tipo de aldeia |

---

### Resumo do Capítulo

| ✅ | Tarefa |
|----|--------|
| ✅ | O que é o AutoGC e para que serve |
| ✅ | Como funcionam os modelos do jogo |
| ✅ | Como configurar cada aba do AutoGC |
| ✅ | Exemplo prático de configuração completa |
| ✅ | Dicas e soluções de problemas |

---

[→ Próximo Capítulo: Cunhagem](./07_CUNHAGEM.md)

[← Capítulo Anterior: AutoColeta](./05_AUTOCOLETA.md) | [← Voltar ao Índice](./00_INDICE.md)
