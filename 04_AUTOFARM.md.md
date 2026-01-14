# Capítulo 4: AutoFarm

[← Voltar ao Índice](./00_INDICE.md) | [← Capítulo Anterior](./03_ENGINE.md)

---

## Neste Capítulo Você Vai Aprender:

- O que é o AutoFarm e para que serve
- Como abrir e configurar o AutoFarm
- Explicação detalhada de cada configuração
- Como ativar e monitorar o funcionamento
- Dicas para maximizar seus resultados
- Solução de problemas comuns

---

## 4.1 O Que É o AutoFarm?

O **AutoFarm** (também conhecido como FarmGod) é um script que automatiza o envio de ataques para coletar recursos de aldeias bárbaras e aldeias abandonadas.

### O Que Ele Faz

| Função | Descrição |
|--------|-----------|
| **Busca alvos** | Encontra aldeias bárbaras disponíveis para farm |
| **Envia ataques** | Usa os modelos A, B ou C do assistente de saque |
| **Filtra alvos** | Ignora aldeias com muralha alta, perdas recentes, etc. |
| **Espiona** | Pode enviar espiões antes de atacar |
| **Quebra muralha** | Pode enviar aríetes para derrubar muralhas |
| **Repete** | Executa em ciclos, continuamente farmando |

### Benefícios

- **Economia de tempo:** Você não precisa clicar manualmente em cada ataque
- **Eficiência:** O script farma mais rápido que um humano
- **Consistência:** Farma 24 horas por dia (enquanto o computador estiver ligado)
- **Inteligência:** Evita automaticamente aldeias problemáticas

**[Imagem: autofarm_resultado.png]**
*Exemplo de recursos coletados pelo AutoFarm*

---

## 4.2 Antes de Começar

Antes de usar o AutoFarm, você precisa:

### Requisito 1: Ter Tropas

Você precisa de tropas nas suas aldeias para poder farmar. O AutoFarm usa as tropas disponíveis.

**Tropas recomendadas para farm:**
- Cavalaria Leve (LC) - Rápida e eficiente
- Cavalaria Pesada (HC) - Para farms mais distantes
- Arqueiros a Cavalo (MA) - Se disponível no mundo
- Bárbaros (Axe) - Alternativa mais lenta

---

### Requisito 2: Configurar os Modelos no Jogo

O AutoFarm usa os **modelos de ataque** do próprio jogo (A, B, C). Você precisa configurá-los primeiro.

**Como configurar os modelos:**

**Passo 1:** No jogo, vá até o **Assistente de Saque**

**[Imagem: acessando_assistente_saque.png]**
*Acessando o Assistente de Saque no menu*

---

**Passo 2:** Clique em **"Editar modelos"** ou vá nas configurações

**[Imagem: editar_modelos.png]**
*Botão para editar modelos*

---

**Passo 3:** Configure as tropas para cada modelo

**Exemplo de configuração recomendada:**

| Modelo | Tropas | Uso |
|--------|--------|-----|
| **Modelo A** | 5 Cavalaria Leve | Farms pequenos/rápidos |
| **Modelo B** | 15 Cavalaria Leve | Farms médios |
| **Modelo C** | 50 Cavalaria Leve + 3 Aríetes | Farms grandes + quebra muralha |

**[Imagem: configuracao_modelos.png]**
*Exemplo de configuração dos modelos*

---

**Passo 4:** Salve as configurações

---

### Requisito 3: Ter Aldeias na Lista de Farm

O Assistente de Saque precisa ter aldeias na lista para o AutoFarm funcionar.

Se sua lista estiver vazia:
1. Use o recurso "Buscar novas aldeias" do Assistente de Saque
2. Ou adicione aldeias manualmente

**[Imagem: lista_farm_cheia.png]**
*Lista de farm com aldeias disponíveis*

---

## 4.3 Abrindo o Painel do AutoFarm

Agora vamos abrir as configurações do AutoFarm.

### Passo a Passo

**Passo 1:** Clique no ícone ⚙️ para abrir a barra lateral

**[Imagem: abrindo_barra_lateral.png]**

---

**Passo 2:** Localize o script **🌾 AutoFarm** na lista

**[Imagem: localizando_autofarm.png]**
*AutoFarm na lista de scripts*

---

**Passo 3:** Clique no **nome** "AutoFarm" (não no botão play)

**[Imagem: clicando_nome_autofarm.png]**
*Clicando no nome para abrir configurações*

---

**Resultado:** O painel de configurações do AutoFarm será aberto.

**[Imagem: painel_autofarm_completo.png]**
*Painel de configurações do AutoFarm*

---

## 4.4 Conhecendo o Painel do AutoFarm

O painel do AutoFarm é dividido em várias seções. Vamos conhecer cada uma:

### Estrutura do Painel

```
┌─────────────────────────────────────────┐
│  🌾 AutoFarm - MarquesScripts      [X]  │ ← Cabeçalho
├─────────────────────────────────────────┤
│  [Status] [Config] [Filtros] [Avançado] │ ← Abas
├─────────────────────────────────────────┤
│                                         │
│  (Conteúdo da aba selecionada)          │ ← Área de configuração
│                                         │
├─────────────────────────────────────────┤
│  ⏱️ Próxima execução: 00:15:32          │ ← Timer
├─────────────────────────────────────────┤
│  [▶️ ATIVAR]                            │ ← Botão principal
└─────────────────────────────────────────┘
```

---

## 4.5 Aba "Status"

A primeira aba mostra informações sobre o estado atual do AutoFarm.

**[Imagem: aba_status_autofarm.png]**
*Aba Status do AutoFarm*

### Informações Exibidas

| Campo | O Que Mostra |
|-------|--------------|
| **Status** | Se o script está Ativo, Inativo ou Executando |
| **Último ciclo** | Quando foi a última execução |
| **Ataques enviados** | Quantos ataques foram enviados no último ciclo |
| **Próximo ciclo** | Contagem regressiva para próxima execução |
| **Progresso** | Barra mostrando andamento do ciclo atual |

### Toggle de Ativação

Nesta aba você também encontra o **toggle principal** para ativar/desativar o AutoFarm.

**[Imagem: toggle_autofarm.png]**
*Toggle de ativação do AutoFarm*

- **Toggle LIGADO (direita/verde):** AutoFarm ativo
- **Toggle DESLIGADO (esquerda/cinza):** AutoFarm inativo

---

## 4.6 Aba "Config" - Configurações Principais

Esta é a aba mais importante. Aqui você define como o AutoFarm vai funcionar.

**[Imagem: aba_config_autofarm.png]**
*Aba de configurações do AutoFarm*

---

### Configuração: Modelo de Ataque

**O que é:** Define qual modelo de ataque usar (A, B ou C).

**Opções:**

| Opção | Descrição |
|-------|-----------|
| **Modelo A** | Usa o modelo A configurado no jogo |
| **Modelo B** | Usa o modelo B configurado no jogo |
| **Modelo C** | Usa o modelo C configurado no jogo |
| **Alternado** | Alterna entre os modelos automaticamente |

**[Imagem: config_modelo_ataque.png]**
*Seleção do modelo de ataque*

> **Dica:** Use "Modelo A" para farms rápidos com poucas tropas. Use "Alternado" para variar entre aldeias.

---

### Configuração: Intervalo Entre Ciclos

**O que é:** Define quanto tempo o script espera entre cada ciclo de farm.

**Formato:** Minutos

**Faixa recomendada:** 15 a 60 minutos

**[Imagem: config_intervalo.png]**
*Configuração do intervalo*

**Como definir:**
1. Digite o número de minutos desejado
2. Ou use os botões + e - para ajustar

**Exemplos:**
- `15` = O script farma a cada 15 minutos
- `30` = O script farma a cada 30 minutos
- `60` = O script farma a cada 1 hora

> **Dica:** Intervalos muito curtos (menos de 10 min) podem causar mais captchas. Intervalos entre 20-30 minutos são ideais.

---

### Configuração: Grupo de Aldeias

**O que é:** Define de quais aldeias você quer farmar.

**Opções:**
- **Todas as aldeias:** Farma de todas as suas aldeias
- **Grupo específico:** Farma apenas de aldeias de um grupo

**[Imagem: config_grupo_aldeias.png]**
*Seleção do grupo de aldeias*

**Como usar grupos:**

Se você tem muitas aldeias, pode criar grupos no jogo:
1. No jogo, vá em "Visão Geral" → "Grupos"
2. Crie um grupo chamado "Farm" (por exemplo)
3. Adicione as aldeias que você quer que farmem
4. No AutoFarm, selecione esse grupo

> **Dica:** Separe suas aldeias ofensivas das defensivas e crie um grupo só com as ofensivas para farmar.

---

### Configuração: Páginas para Processar

**O que é:** Define quantas páginas do Assistente de Saque o script vai processar.

**Opções:**
- **Automático:** O script determina automaticamente
- **Manual:** Você define um número específico

**[Imagem: config_paginas.png]**
*Configuração de páginas*

> **Dica:** Deixe em "Automático" na maioria dos casos. Só use manual se você tem MUITAS aldeias na lista (milhares).

---

## 4.7 Aba "Filtros" - Refinando os Alvos

Esta aba permite definir quais aldeias serão atacadas e quais serão ignoradas.

**[Imagem: aba_filtros_autofarm.png]**
*Aba de filtros do AutoFarm*

---

### Filtro: Muralha Máxima

**O que é:** Ignora aldeias que tenham muralha acima de um certo nível.

**Por que usar:** Aldeias com muralha alta causam perdas de tropas.

**[Imagem: filtro_muralha.png]**
*Filtro de muralha*

**Como configurar:**
- Digite o nível máximo de muralha aceitável
- Aldeias com muralha MAIOR que esse valor serão ignoradas

**Valores recomendados:**
| Situação | Valor |
|----------|-------|
| Início de jogo (tropas fracas) | 0 a 3 |
| Meio de jogo | 5 a 10 |
| Late game (tropas fortes) | 15 a 20 |

---

### Filtro: Distância Máxima

**O que é:** Ignora aldeias que estejam muito longe das suas.

**Por que usar:** Ataques muito distantes demoram muito e são menos eficientes.

**[Imagem: filtro_distancia.png]**
*Filtro de distância*

**Como configurar:**
- Digite a distância máxima em campos
- Aldeias mais distantes serão ignoradas

**Valores recomendados:**
| Tipo de Farm | Distância |
|--------------|-----------|
| Farm intensivo (LC) | 10 a 20 campos |
| Farm médio | 20 a 40 campos |
| Farm extensivo | 40+ campos |

---

### Filtro: Ignorar com Perdas Recentes

**O que é:** Ignora aldeias onde você teve perdas de tropas recentemente.

**Por que usar:** Se você perdeu tropas em uma aldeia, provavelmente ela tem defesa.

**[Imagem: filtro_perdas.png]**
*Filtro de perdas*

**Opções:**
- **Ativado:** Ignora aldeias com perdas nas últimas X horas
- **Desativado:** Ataca todas as aldeias, mesmo com histórico de perdas

> **Dica:** Mantenha ativado para evitar perder tropas repetidamente no mesmo lugar.

---

### Filtro: Apenas Aldeias Bárbaras

**O que é:** Ataca apenas aldeias bárbaras (cinzas), ignorando aldeias de jogadores inativos.

**[Imagem: filtro_barbaras.png]**
*Filtro de aldeias bárbaras*

**Opções:**
- **Ativado:** Só ataca bárbaras
- **Desativado:** Ataca bárbaras E aldeias abandonadas

---

## 4.8 Aba "Avançado" - Configurações Extras

Esta aba contém configurações para usuários mais experientes.

**[Imagem: aba_avancado_autofarm.png]**
*Aba de configurações avançadas*

---

### Configuração: Espionagem Automática

**O que é:** Envia espiões antes de atacar para verificar os recursos da aldeia.

**[Imagem: config_espionagem.png]**
*Configuração de espionagem*

**Opções:**
- **Desativado:** Não envia espiões
- **Antes de atacar:** Envia espião, espera o retorno, depois ataca
- **Junto com ataque:** Envia espião junto com as tropas de ataque

**Quando usar:**
- Use "Antes de atacar" se você quer verificar se vale a pena atacar
- Use "Junto com ataque" para ter relatórios mais completos

---

### Configuração: Quebra de Muralha

**O que é:** Envia automaticamente aríetes para aldeias com muralha.

**[Imagem: config_quebra_muralha.png]**
*Configuração de quebra de muralha*

**Opções:**
- **Desativado:** Ignora aldeias com muralha (usa o filtro)
- **Automático:** Envia aríetes se a aldeia tiver muralha

**Se ativado, configure também:**
- **Quantidade de aríetes:** Quantos aríetes enviar
- **Muralha mínima:** Só quebra se muralha for maior que X

> **Dica:** A quebra de muralha consome mais tropas e tempo. Use com moderação.

---

### Configuração: Randomização de Intervalo

**O que é:** Adiciona variação aleatória ao intervalo entre ciclos.

**Por que usar:** Faz o script parecer mais "humano", reduzindo chances de detecção.

**[Imagem: config_randomizacao.png]**
*Configuração de randomização*

**Exemplo:**
- Intervalo base: 30 minutos
- Randomização: ±5 minutos
- Resultado: O intervalo real varia entre 25 e 35 minutos

> **Dica:** Sempre mantenha a randomização ativada. Isso ajuda a evitar padrões detectáveis.

---

## 4.9 Ativando o AutoFarm

Agora que você configurou tudo, vamos ativar o script.

### Passo a Passo

**Passo 1:** Verifique todas as configurações

Revise as abas Config, Filtros e Avançado para ter certeza de que está tudo correto.

---

**Passo 2:** Ative o toggle na aba "Status"

Clique no toggle para movê-lo para a direita (posição verde).

**[Imagem: ativando_toggle.png]**
*Ativando o toggle do AutoFarm*

---

**OU**

**Passo 2 (alternativo):** Use o botão na barra lateral

Feche o painel de configurações e clique no botão ▶️ ao lado do AutoFarm na barra lateral.

**[Imagem: ativando_barra_lateral.png]**
*Ativando pela barra lateral*

---

**Resultado:**

O AutoFarm entrará em ação:
1. Primeiro, ele entra na fila de execução da Engine
2. Quando for sua vez, ele começará a processar
3. Você verá o progresso na aba Status
4. Após completar, ele aguardará o próximo ciclo

**[Imagem: autofarm_em_execucao.png]**
*AutoFarm em execução*

---

## 4.10 Monitorando o AutoFarm

Enquanto o AutoFarm estiver ativo, você pode acompanhar seu funcionamento.

### O Que Observar

**No painel (aba Status):**
- Barra de progresso do ciclo atual
- Contador de ataques enviados
- Timer para próximo ciclo

**Na barra lateral:**
- Indicador de status (verde = ativo)
- Possível animação durante execução

**No jogo:**
- Comandos saindo na Praça de Reunião
- Recursos chegando nos retornos

**[Imagem: monitorando_autofarm.png]**
*Monitorando o AutoFarm em funcionamento*

---

## 4.11 A Blacklist (Lista Negra)

O AutoFarm mantém uma lista de aldeias problemáticas automaticamente.

### O Que É

A **Blacklist** é uma lista de coordenadas que o AutoFarm ignora automaticamente.

### Como Aldeias Entram na Blacklist

Uma aldeia é adicionada à blacklist quando:
- Você teve perdas significativas ao atacá-la
- A aldeia apresentou erros repetidos
- A aldeia não está mais disponível (conquistada por outro jogador)

### Visualizando a Blacklist

No painel do AutoFarm, você pode ver quantas aldeias estão na blacklist.

**[Imagem: visualizando_blacklist.png]**
*Visualizando a blacklist*

### Limpando a Blacklist

Se você quiser dar uma nova chance às aldeias bloqueadas:

1. Abra as configurações avançadas do AutoFarm
2. Encontre a opção "Limpar Blacklist"
3. Clique no botão

**[Imagem: limpando_blacklist.png]**
*Botão para limpar a blacklist*

> **Atenção:** Limpar a blacklist fará o script tentar atacar aldeias que antes causaram problemas. Use com cautela.

---

## 4.12 Dicas para Maximizar Resultados

### Dica 1: Configure os Modelos no Jogo

Invista tempo configurando bons modelos A, B e C no Assistente de Saque do jogo. O AutoFarm só é tão bom quanto os modelos que você configura.

---

### Dica 2: Use o Intervalo Adequado

| Situação | Intervalo Recomendado |
|----------|----------------------|
| Poucas aldeias (1-10) | 15-20 minutos |
| Muitas aldeias (10-50) | 20-30 minutos |
| Muitas aldeias (50+) | 30-60 minutos |

---

### Dica 3: Ajuste os Filtros Gradualmente

Comece com filtros restritivos (muralha baixa, distância curta) e vá relaxando conforme você ganha tropas e experiência.

---

### Dica 4: Monitore as Perdas

Verifique periodicamente seus relatórios de combate. Se estiver tendo muitas perdas, ajuste os filtros.

---

### Dica 5: Combine com AutoColeta

Use o AutoFarm junto com o AutoColeta para maximizar a entrada de recursos. As tropas que não estão farmando podem estar coletando!

---

## 4.13 Solução de Problemas

### Problema: AutoFarm não envia ataques

**Causas possíveis:**

1. **Sem tropas disponíveis**
   - Solução: Espere as tropas retornarem ou recrute mais

2. **Lista de farm vazia**
   - Solução: Adicione aldeias à lista no Assistente de Saque

3. **Filtros muito restritivos**
   - Solução: Relaxe os filtros (aumente distância, muralha máxima)

4. **Não é a aba principal**
   - Solução: Defina esta aba como principal

---

### Problema: AutoFarm causa muitas perdas

**Causas possíveis:**

1. **Filtro de muralha muito alto**
   - Solução: Reduza o nível máximo de muralha

2. **Atacando aldeias de jogadores ativos**
   - Solução: Ative o filtro "Apenas aldeias bárbaras"

3. **Modelo de ataque com poucas tropas**
   - Solução: Aumente as tropas nos modelos

---

### Problema: AutoFarm é muito lento

**Causas possíveis:**

1. **Intervalo muito longo**
   - Solução: Reduza o intervalo entre ciclos

2. **Processando muitas páginas**
   - Solução: Limite o número de páginas

3. **Muitos scripts ativos ao mesmo tempo**
   - Solução: Desative scripts que não está usando

---

## 4.14 Resumo das Configurações

| Configuração | Onde Fica | Valor Recomendado |
|--------------|-----------|-------------------|
| Modelo de ataque | Config | A ou Alternado |
| Intervalo | Config | 20-30 minutos |
| Grupo de aldeias | Config | Suas aldeias ofensivas |
| Muralha máxima | Filtros | 5-10 |
| Distância máxima | Filtros | 20-30 campos |
| Ignorar perdas | Filtros | Ativado |
| Randomização | Avançado | Ativado |

---

### Resumo do Capítulo

Neste capítulo você aprendeu:

| ✅ | Tarefa |
|----|--------|
| ✅ | O que é o AutoFarm e para que serve |
| ✅ | Como preparar o jogo para usar o AutoFarm |
| ✅ | Como abrir o painel de configurações |
| ✅ | O que cada configuração faz |
| ✅ | Como ativar e monitorar o AutoFarm |
| ✅ | O que é a blacklist e como gerenciá-la |
| ✅ | Dicas para maximizar resultados |
| ✅ | Como resolver problemas comuns |

---

[→ Próximo Capítulo: AutoColeta](./05_AUTOCOLETA.md)

[← Capítulo Anterior: A Engine](./03_ENGINE.md) | [← Voltar ao Índice](./00_INDICE.md)
