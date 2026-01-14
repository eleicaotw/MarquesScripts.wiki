# Capítulo 8: AutoBalancer

[← Voltar ao Índice](./00_INDICE.md) | [← Capítulo Anterior](./07_CUNHAGEM.md)

---

## Neste Capítulo Você Vai Aprender:

- O que é o AutoBalancer e para que serve
- Diferença entre os modos COSTACHE e SHINKO
- Como configurar cada modo detalhadamente
- Quando usar cada estratégia de balanceamento

---

## 8.1 O Que É o AutoBalancer?

O **AutoBalancer** distribui recursos automaticamente entre suas aldeias, garantindo que nenhuma aldeia fique com recursos em excesso (desperdiçando) ou em falta (parando construções/recrutamento).

### O Problema que Ele Resolve

Sem balanceamento:
```
Aldeia A: 300.000 madeira (transbordando!)
Aldeia B: 5.000 madeira (sem recursos para construir)
Aldeia C: 150.000 madeira (ok)
```

Com AutoBalancer:
```
Aldeia A: 150.000 madeira
Aldeia B: 150.000 madeira
Aldeia C: 150.000 madeira
         ↑ Recursos equilibrados!
```

**[Imagem: antes_depois_balanceamento.png]**
*Comparação antes e depois do balanceamento*

---

## 8.2 Os Dois Modos do AutoBalancer

O AutoBalancer oferece **dois algoritmos** diferentes:

| Modo | Foco | Ideal Para |
|------|------|------------|
| **COSTACHE** | Balanceamento simples e eficiente | Maioria dos jogadores |
| **SHINKO** | Priorização de aldeias em construção | Contas em crescimento rápido |

---

## 8.3 Abrindo o Painel do AutoBalancer

### Passo a Passo

**Passo 1:** Abra a barra lateral do MarquesScripts

**Passo 2:** Localize **⚖️ AutoBalancer** na lista

**Passo 3:** Clique no **nome** para abrir as configurações

**[Imagem: abrindo_autobalancer.png]**
*Abrindo o AutoBalancer*

---

## 8.4 Estrutura do Painel

O painel é dividido em abas:

```
┌─────────────────────────────────────────┐
│  ⚖️ AutoBalancer                   [X]  │
├─────────────────────────────────────────┤
│  [📊 Status] [⚙️ Geral] [🔵 COSTACHE]   │
│  [🟣 SHINKO]                            │
├─────────────────────────────────────────┤
│  (Conteúdo da aba selecionada)          │
└─────────────────────────────────────────┘
```

**[Imagem: painel_autobalancer.png]**
*Painel do AutoBalancer*

---

## 8.5 Aba "Status"

Mostra o estado atual do AutoBalancer.

**[Imagem: autobalancer_status.png]**
*Aba Status*

### Elementos

| Elemento | Descrição |
|----------|-----------|
| **Toggle principal** | Liga/desliga o AutoBalancer |
| **Modo ativo** | Qual algoritmo está sendo usado |
| **Último balanceamento** | Quando foi a última execução |
| **Próximo ciclo** | Timer para próxima execução |

---

## 8.6 Aba "Geral" - Configurações Comuns

Configurações que se aplicam a ambos os modos.

**[Imagem: autobalancer_geral.png]**
*Aba de configurações gerais*

### Configuração: Escolha do Modo

**O que é:** Define qual algoritmo usar.

**[Imagem: escolha_modo.png]**
*Seleção do modo*

**Opções:**
- **COSTACHE** - Balanceamento tradicional
- **SHINKO** - Foco em crescimento

---

### Configuração: Período Entre Ciclos

**O que é:** Intervalo entre cada balanceamento.

**Formato:** Horas

**Valores recomendados:**
| Situação | Intervalo |
|----------|-----------|
| Crescimento ativo | 1-2 horas |
| Manutenção | 3-6 horas |
| Economia de comerciantes | 6-12 horas |

---

## 8.7 Modo COSTACHE - Configuração Detalhada

O modo COSTACHE é o mais simples e funciona bem para a maioria dos jogadores.

### Como Funciona

1. Calcula a **média** de recursos de todas as aldeias
2. Identifica aldeias **acima** da média (doadoras)
3. Identifica aldeias **abaixo** da média (receptoras)
4. Envia recursos das doadoras para as receptoras
5. Usa **clusters** (grupos de aldeias próximas) para eficiência

**[Imagem: costache_funcionamento.png]**
*Diagrama do funcionamento COSTACHE*

---

### Configurações do COSTACHE

**[Imagem: aba_costache.png]**
*Aba de configurações COSTACHE*

#### Reserva de Recursos

**O que é:** Quantidade mínima de recursos a manter em cada aldeia.

**Por que usar:** Garante que nenhuma aldeia fique zerada.

**[Imagem: costache_reserva.png]**
*Configuração de reserva*

**Exemplo:**
- Reserva: 10.000
- Se uma aldeia tem 50.000, ela pode doar até 40.000
- Os 10.000 finais são intocáveis

---

#### Tempo Máximo de Transporte

**O que é:** Distância máxima (em tempo de viagem) para enviar recursos.

**Formato:** Horas

**[Imagem: costache_tempo.png]**
*Configuração de tempo*

**Por que usar:** Evita enviar recursos para aldeias muito distantes (comerciantes ficam ocupados muito tempo).

**Valores recomendados:**
- Contas pequenas: 2-4 horas
- Contas médias: 4-8 horas
- Contas grandes: 1-2 horas (comerciantes precisam estar disponíveis)

---

#### Nível de Média

**O que é:** Quão agressivo é o balanceamento.

**Valores:**
- **1** = Balanceamento leve (só extremos)
- **2** = Balanceamento médio
- **3** = Balanceamento intenso (busca igualdade total)

**[Imagem: costache_media.png]**
*Configuração de nível de média*

---

#### Clusters

**O que é:** Agrupa aldeias próximas para balancear entre elas primeiro.

**[Imagem: costache_clusters.png]**
*Configuração de clusters*

**Valores:**
- **1** = Sem clusters (balanceia tudo junto)
- **2-5** = Divide em grupos por região

**Por que usar:** Aldeias do mesmo cluster balanceiam mais rápido entre si.

---

#### Máximo de Comerciantes

**O que é:** Limite de comerciantes a usar por aldeia.

**[Imagem: costache_comerciantes.png]**
*Configuração de comerciantes*

**Por que usar:** Deixa comerciantes disponíveis para outras tarefas (cunhagem, puxar recursos manualmente).

---

## 8.8 Modo SHINKO - Configuração Detalhada

O modo SHINKO é mais avançado e focado em **crescimento de aldeias**.

### Como Funciona

1. Identifica aldeias que **precisam de recursos** (em construção, baixa produção)
2. Identifica aldeias que **podem doar** (completas, alta produção)
3. Prioriza envio para aldeias que **mais precisam**
4. Considera se aldeias estão **cunhando** moedas

**[Imagem: shinko_funcionamento.png]**
*Diagrama do funcionamento SHINKO*

---

### Configurações do SHINKO

**[Imagem: aba_shinko.png]**
*Aba de configurações SHINKO*

#### Priorizar Cunhagem

**O que é:** Se ativado, aldeias que estão cunhando têm prioridade.

**[Imagem: shinko_cunhagem.png]**
*Opção de priorizar cunhagem*

**Quando usar:** Quando você está focado em produzir moedas para nobres.

---

#### Pontos Baixos (Low Points)

**O que é:** Aldeias com menos pontos que esse valor são consideradas "em crescimento" e recebem prioridade.

**[Imagem: shinko_pontos_baixos.png]**
*Configuração de pontos baixos*

**Exemplo:**
- Low Points: 5.000
- Aldeias com menos de 5.000 pontos recebem recursos primeiro

---

#### Pontos Altos (High Points)

**O que é:** Aldeias com mais pontos que esse valor são consideradas "completas" e podem doar mais.

**[Imagem: shinko_pontos_altos.png]**
*Configuração de pontos altos*

**Exemplo:**
- High Points: 10.000
- Aldeias com mais de 10.000 pontos doam mais livremente

---

#### Farm Alta (High Farm)

**O que é:** Limite de população da fazenda para considerar aldeia como "completa".

**[Imagem: shinko_farm.png]**
*Configuração de farm*

**Exemplo:**
- High Farm: 24.000
- Aldeias com fazenda acima de 24.000 pop são consideradas completas

---

#### Porcentagem "Built Out"

**O que é:** Porcentagem de construção para considerar aldeia pronta.

**[Imagem: shinko_built.png]**
*Configuração de built out*

**Valores:**
- **0.25** = 25% construída já pode doar
- **0.50** = 50% construída já pode doar
- **0.75** = 75% construída já pode doar

---

#### Porcentagem "Needs More"

**O que é:** Porcentagem abaixo da qual a aldeia precisa de recursos urgentemente.

**[Imagem: shinko_needs.png]**
*Configuração de needs more*

**Valores:**
- **0.85** = Se está abaixo de 85% da capacidade, precisa de recursos
- **0.50** = Só precisa se estiver abaixo de 50%

---

## 8.9 Qual Modo Escolher?

### Use COSTACHE se:

- ✅ Você quer simplicidade
- ✅ Suas aldeias são relativamente parecidas
- ✅ Você não está em crescimento intenso
- ✅ É sua primeira vez usando balanceamento

### Use SHINKO se:

- ✅ Você está crescendo muitas aldeias novas
- ✅ Tem mix de aldeias pequenas e grandes
- ✅ Quer priorizar aldeias de cunhagem
- ✅ Já tem experiência com o sistema

---

## 8.10 Ativando o AutoBalancer

### Passo a Passo

**Passo 1:** Escolha o modo (COSTACHE ou SHINKO) na aba Geral

**Passo 2:** Configure as opções do modo escolhido

**Passo 3:** Defina o período entre ciclos

**Passo 4:** Ative o toggle na aba Status

**[Imagem: ativando_autobalancer.png]**
*Ativando o AutoBalancer*

---

## 8.11 Dicas de Uso

> **Dica 1:** Comece com COSTACHE e configurações padrão. Ajuste conforme necessário.

> **Dica 2:** Não configure reservas muito altas - isso limita o balanceamento.

> **Dica 3:** Se você usa AutoPuxarRecursos para cunhagem, ajuste o AutoBalancer para não competir pelos mesmos recursos.

> **Dica 4:** Intervalos muito curtos podem deixar comerciantes sempre ocupados.

> **Dica 5:** Observe os resultados por alguns ciclos antes de ajustar configurações.

---

## 8.12 Solução de Problemas

### Problema: Balanceamento não está funcionando

**Verificações:**
1. O AutoBalancer está ativo?
2. Há comerciantes disponíveis nas aldeias?
3. O tempo de transporte não está muito baixo?
4. Há diferença significativa de recursos entre aldeias?

---

### Problema: Comerciantes sempre ocupados

**Causa:** Intervalo muito curto ou muitos envios.

**Solução:**
1. Aumente o intervalo entre ciclos
2. Reduza o número máximo de comerciantes
3. Aumente o tempo máximo de transporte

---

### Problema: Algumas aldeias não recebem recursos

**Verificações:**
1. A aldeia está muito longe (tempo de transporte)?
2. A aldeia já está acima da média?
3. Os clusters estão separando as aldeias?

---

## 8.13 Resumo das Configurações

### COSTACHE

| Configuração | Valor Recomendado |
|--------------|-------------------|
| Reserva | 5.000-20.000 |
| Tempo | 2-4 horas |
| Média | 1-2 |
| Clusters | 1-3 |
| Comerciantes | 50-100 |
| Período | 2-4 horas |

### SHINKO

| Configuração | Valor Recomendado |
|--------------|-------------------|
| Cunhagem | Conforme necessidade |
| Low Points | 3.000-5.000 |
| High Points | 8.000-12.000 |
| Farm Alta | 20.000-24.000 |
| Built Out | 0.25-0.50 |
| Needs More | 0.75-0.85 |
| Período | 3-6 horas |

---

### Resumo do Capítulo

| ✅ | Tarefa |
|----|--------|
| ✅ | O que é balanceamento de recursos |
| ✅ | Diferença entre COSTACHE e SHINKO |
| ✅ | Como configurar o modo COSTACHE |
| ✅ | Como configurar o modo SHINKO |
| ✅ | Quando usar cada modo |
| ✅ | Dicas e solução de problemas |

---

[→ Próximo Capítulo: AutoRecrutamento](./09_AUTORECRUTAMENTO.md)

[← Capítulo Anterior: Cunhagem](./07_CUNHAGEM.md) | [← Voltar ao Índice](./00_INDICE.md)
