# Capítulo 7: Cunhagem Automática

[← Voltar ao Índice](./00_INDICE.md) | [← Capítulo Anterior](./06_AUTOGC.md)

---

## Neste Capítulo Você Vai Aprender:

- O que é a cunhagem e como funciona no jogo
- Diferença entre Cunhagem (BG) e Cunhagem em Massa
- Como configurar a cunhagem automática
- Dicas para maximizar a produção de moedas

---

## 7.1 O Que É Cunhagem?

No Tribal Wars, para recrutar **nobres** (unidades que conquistam aldeias), você precisa de **moedas**. As moedas são produzidas através da **cunhagem** na Academia.

### Como Funciona no Jogo

1. Você precisa de uma Academia nível 1 (ou superior)
2. A cunhagem consome uma grande quantidade de recursos
3. Cada cunhagem produz moedas que ficam armazenadas na aldeia
4. As moedas são usadas ao recrutar nobres

**[Imagem: cunhagem_no_jogo.png]**
*Tela de cunhagem na Academia*

### Custo Aproximado por Moeda

Os recursos necessários dependem do mundo, mas geralmente:
- **Muita madeira**
- **Muita argila**
- **Muito ferro**

---

## 7.2 Scripts de Cunhagem do MarquesScripts

O MarquesScripts oferece **dois scripts** para cunhagem:

| Script | Ícone | Uso |
|--------|-------|-----|
| **Cunhagem (BG)** | 🪙 | Cunha em 1-3 aldeias específicas, roda em background |
| **Cunhagem em Massa** | 💰 | Cunha em todas as aldeias de um grupo |

### Quando Usar Cada Um

| Situação | Script Recomendado |
|----------|-------------------|
| Poucas aldeias de cunhagem | Cunhagem (BG) |
| Muitas aldeias cunhando | Cunhagem em Massa |
| Cunhagem contínua (24h) | Cunhagem (BG) |
| Cunhagem periódica (ciclos) | Cunhagem em Massa |

---

## 7.3 Cunhagem (BG) - Background

Este script roda **continuamente em segundo plano**, verificando se há recursos para cunhar.

### Abrindo o Painel

**Passo 1:** Abra a barra lateral

**Passo 2:** Clique em **🪙 Cunhagem**

**[Imagem: abrindo_cunhagem_bg.png]**
*Abrindo a Cunhagem (BG)*

---

### Configurações

**[Imagem: painel_cunhagem_bg.png]**
*Painel da Cunhagem (BG)*

#### Configuração: Aldeias Base

**O que é:** Coordenadas das aldeias que vão cunhar moedas.

**Como configurar:**
1. Clique em **"+ Adicionar aldeia"**
2. Digite a coordenada no formato `XXX|YYY`
3. Repita para adicionar mais aldeias

**[Imagem: config_aldeias_cunhagem.png]**
*Adicionando aldeias para cunhagem*

**Exemplo:**
```
500|500
501|501
502|502
```

> **Dica:** Use aldeias com alta produção de recursos ou que recebem recursos de outras aldeias.

---

#### Configuração: Mínimo de Moedas

**O que é:** Quantidade mínima de moedas a cunhar por ciclo.

**Por que usar:** Evita cunhar 1 moeda por vez, aguardando acumular recursos.

**Valor recomendado:** 2-5 moedas

**[Imagem: config_minimo_moedas.png]**
*Configuração do mínimo de moedas*

---

#### Configuração: Período Base

**O que é:** Intervalo entre verificações (em segundos).

**Valor recomendado:** 60-120 segundos

**[Imagem: config_periodo_cunhagem.png]**
*Configuração do período*

---

#### Configuração: Modo Inteligente

**O que é:** Quando ativado, o script calcula se vale a pena verificar baseado nos recursos atuais.

**Como funciona:**
- Se não houver recursos suficientes, ele aguarda mais tempo
- Se recursos estiverem chegando (mercado), ele prevê quando terá suficiente

**Recomendação:** Sempre manter **ativado**

**[Imagem: config_modo_inteligente.png]**
*Configuração do modo inteligente*

---

### Ativando a Cunhagem (BG)

**Passo 1:** Configure as aldeias e opções

**Passo 2:** Ative o toggle

**[Imagem: ativando_cunhagem_bg.png]**
*Ativando a Cunhagem (BG)*

> **Importante:** A Cunhagem (BG) sempre roda em **modo paralelo**. Ela não bloqueia outros scripts.

---

## 7.4 Cunhagem em Massa

Este script cunha moedas em **todas as aldeias** de um grupo de uma só vez.

### Abrindo o Painel

**Passo 1:** Abra a barra lateral

**Passo 2:** Clique em **💰 Cunhagem em Massa**

**[Imagem: abrindo_cunhagem_massa.png]**
*Abrindo a Cunhagem em Massa*

---

### Configurações

**[Imagem: painel_cunhagem_massa.png]**
*Painel da Cunhagem em Massa*

#### Configuração: Grupo de Aldeias

**O que é:** Grupo de aldeias que participarão da cunhagem.

**Como usar:**
1. Crie um grupo no jogo com suas aldeias de cunhagem
2. Selecione esse grupo no dropdown

**[Imagem: config_grupo_cunhagem_massa.png]**
*Selecionando o grupo*

---

#### Configuração: Intervalo

**O que é:** Tempo entre cada ciclo de cunhagem.

**Formato:** Minutos ou horas

**Valor recomendado:** 30-60 minutos

---

### Ativando a Cunhagem em Massa

**Passo 1:** Selecione o grupo

**Passo 2:** Configure o intervalo

**Passo 3:** Ative o toggle

**[Imagem: ativando_cunhagem_massa.png]**
*Ativando a Cunhagem em Massa*

---

## 7.5 Combinando com AutoPuxarRecursos

Para maximizar a cunhagem, combine com o script **AutoPuxarRecursos**.

### Estratégia

```
     Aldeias de Farm
           │
           ▼
     Recursos coletados
           │
           ▼
   AutoPuxarRecursos
   envia para aldeias
   de cunhagem
           │
           ▼
    Aldeias de Cunhagem
    (com muitos recursos)
           │
           ▼
    Cunhagem automática
    produz moedas
```

### Como Configurar

1. Configure o **AutoPuxarRecursos** para enviar recursos para suas aldeias de cunhagem
2. Configure a **Cunhagem (BG)** com essas mesmas aldeias
3. Os recursos chegarão automaticamente e serão cunhados

**[Imagem: fluxo_cunhagem_completo.png]**
*Fluxo completo de recursos para cunhagem*

---

## 7.6 Proporção Ideal de Recursos

As moedas no Tribal Wars consomem recursos em uma proporção específica. Para cunhar de forma eficiente:

### Proporção Aproximada

| Recurso | Proporção |
|---------|-----------|
| Madeira | ~34% |
| Argila | ~36% |
| Ferro | ~30% |

### Dica do AutoPuxarRecursos

O script **AutoPuxarRecursos** tem uma opção chamada **"Usar proporção para moedas"** que envia recursos exatamente nessa proporção, evitando desperdício.

**[Imagem: config_proporcao_moedas.png]**
*Opção de proporção para moedas no AutoPuxarRecursos*

---

## 7.7 Dicas para Maximizar a Cunhagem

> **Dica 1:** Escolha aldeias bem localizadas (centro do seu território) para facilitar o envio de recursos.

> **Dica 2:** Mantenha a produção de recursos alta nessas aldeias (fazendas completas, bosques/minas no máximo).

> **Dica 3:** Use o AutoBalancer ou AutoPuxarRecursos para manter um fluxo constante de recursos.

> **Dica 4:** Se possível, use aldeias com Academia nível alto (reduz custo de moedas em alguns mundos).

> **Dica 5:** Não cunhe em aldeias na fronteira de guerra - elas podem ser atacadas e você perderá os recursos.

---

## 7.8 Monitorando a Cunhagem

### Na Cunhagem (BG)

O painel mostra:
- Quantas moedas foram cunhadas no total
- Moedas por aldeia
- Tempo desde última cunhagem
- Status atual

**[Imagem: monitorando_cunhagem_bg.png]**
*Monitorando a Cunhagem (BG)*

### Na Cunhagem em Massa

O painel mostra:
- Progresso do ciclo atual
- Aldeias processadas
- Moedas cunhadas no ciclo

**[Imagem: monitorando_cunhagem_massa.png]**
*Monitorando a Cunhagem em Massa*

---

## 7.9 Solução de Problemas

### Problema: Não está cunhando

**Verificações:**
1. A aldeia tem Academia construída?
2. Há recursos suficientes para pelo menos 1 moeda?
3. A coordenada foi digitada corretamente?
4. Esta aba é a aba principal? (para Cunhagem em Massa)

---

### Problema: Cunha muito devagar

**Causas possíveis:**
1. Recursos chegando devagar
2. Período configurado muito longo
3. Mínimo de moedas muito alto

**Soluções:**
1. Aumente o fluxo de recursos (AutoPuxarRecursos)
2. Reduza o período de verificação
3. Reduza o mínimo de moedas para 1-2

---

### Problema: "Aldeia não encontrada"

**Causa:** A coordenada está incorreta ou a aldeia não é sua.

**Solução:** Verifique se a coordenada está no formato correto (XXX|YYY) e se a aldeia pertence a você.

---

## 7.10 Resumo

| Script | Uso | Modo |
|--------|-----|------|
| Cunhagem (BG) | 1-3 aldeias específicas | Paralelo (sempre) |
| Cunhagem em Massa | Muitas aldeias (grupo) | Sequencial |

| Configuração | Recomendação |
|--------------|--------------|
| Aldeias | Centrais, alta produção |
| Mínimo moedas | 2-5 |
| Período | 60-120 segundos |
| Modo inteligente | Ativado |

---

### Resumo do Capítulo

| ✅ | Tarefa |
|----|--------|
| ✅ | O que é cunhagem e como funciona |
| ✅ | Diferença entre os dois scripts de cunhagem |
| ✅ | Como configurar a Cunhagem (BG) |
| ✅ | Como configurar a Cunhagem em Massa |
| ✅ | Como combinar com AutoPuxarRecursos |
| ✅ | Dicas para maximizar a produção |

---

[→ Próximo Capítulo: AutoBalancer](./08_AUTOBALANCER.md)

[← Capítulo Anterior: AutoGC](./06_AUTOGC.md) | [← Voltar ao Índice](./00_INDICE.md)
