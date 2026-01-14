# Capítulo 2: Conhecendo a Interface

[← Voltar ao Índice](./00_INDICE.md) | [← Capítulo Anterior](./01_PRIMEIROS_PASSOS.md)

---

## Neste Capítulo Você Vai Aprender:

- Como é organizada a interface do MarquesScripts
- O que cada elemento da tela significa
- Como abrir e fechar a barra lateral
- Como identificar o status de cada script
- Como ativar e desativar scripts

---

## 2.1 Visão Geral da Interface

O MarquesScripts adiciona uma barra lateral ao jogo Tribal Wars. Essa barra é sua **central de controle** para todos os scripts.

**[Imagem: visao_geral_interface.png]**
*Visão geral da interface do MarquesScripts no jogo*

---

## 2.2 O Ícone da Engine

Quando você entra no jogo, a primeira coisa que você verá é um **pequeno ícone** no lado esquerdo da tela.

### Localização

O ícone fica posicionado:
- **Lado:** Esquerdo da tela
- **Posição vertical:** Aproximadamente no meio da tela
- **Aparência:** Um círculo com o símbolo de engrenagem (⚙️)

**[Imagem: icone_engine_localizacao.png]**
*Localização do ícone da Engine na tela do jogo*

### Estados do Ícone

O ícone pode ter diferentes aparências dependendo do estado do sistema:

| Aparência | Significado |
|-----------|-------------|
| ⚙️ Normal (estático) | Sistema funcionando normalmente |
| ⚙️ Pulsando/Animado | Algum script está em execução |
| ⚙️ Com indicador vermelho | Atenção necessária (ex: sem aba principal) |

---

## 2.3 Abrindo a Barra Lateral

Para acessar todos os controles do MarquesScripts, você precisa abrir a barra lateral.

### Como Abrir

**Método 1: Clique no ícone**

Simplesmente clique uma vez no ícone ⚙️.

**[Imagem: clicando_icone.png]**
*Clicando no ícone para abrir a barra lateral*

---

**Resultado:** A barra lateral se expandirá, mostrando todos os scripts disponíveis.

**[Imagem: barra_lateral_aberta.png]**
*Barra lateral aberta mostrando todos os scripts*

---

### Como Fechar

Para fechar a barra lateral, você pode:

1. **Clicar no ícone novamente** - A barra se recolhe
2. **Clicar fora da barra** - Em qualquer lugar da tela do jogo
3. **Pressionar ESC** - No teclado

---

## 2.4 Anatomia da Barra Lateral

A barra lateral é dividida em seções. Vamos conhecer cada uma:

```
┌─────────────────────────────────────┐
│  ⚙️ MarquesScripts                  │  ← Cabeçalho
├─────────────────────────────────────┤
│  🌾 AutoFarm              [▶️]      │  ← Script 1
│  🌿 AutoColeta            [▶️]      │  ← Script 2
│  👷🏻‍♂️ AutoGC               [▶️]      │  ← Script 3
│  🪙 Cunhagem              [▶️]      │  ← Script 4
│  ⚖️ AutoBalancer          [▶️]      │  ← Script 5
│  📦 AutoPuxarRecursos     [▶️]      │  ← Script 6
│  💰 Cunhagem em Massa     [▶️]      │  ← Script 7
│  🚚 Auto Enviar           [▶️]      │  ← Script 8
│  💥 Auto Pacotes          [▶️]      │  ← Script 9
│  ⚔️ Auto Recrutamento     [▶️]      │  ← Script 10
│  🏗️ Auto Construção       [▶️]      │  ← Script 11
│  🔬 Auto Pesquisa         [▶️]      │  ← Script 12
│  🏇 Upar Paladino         [▶️]      │  ← Script 13
│  📅 Agendador             [🔧]      │  ← Agendador
├─────────────────────────────────────┤
│  ⚙️ Configurações                   │  ← Botão de Config
├─────────────────────────────────────┤
│  🔴 ABA ATIVA                       │  ← Indicador de Aba
└─────────────────────────────────────┘
```

---

### Seção 1: Cabeçalho

O cabeçalho mostra o nome "MarquesScripts" e pode conter informações sobre a versão.

**[Imagem: cabecalho_barra.png]**
*Cabeçalho da barra lateral*

---

### Seção 2: Lista de Scripts

Esta é a parte principal da barra. Cada linha representa um script disponível.

**Cada linha contém:**

| Elemento | Descrição |
|----------|-----------|
| **Ícone** | Emoji que identifica visualmente o script |
| **Nome** | Nome do script |
| **Botão de Ação** | Botão para ativar/desativar ou abrir configurações |

**[Imagem: linha_script_detalhada.png]**
*Detalhes de uma linha de script*

---

### Seção 3: Botão de Configurações

Na parte inferior da barra, há um botão ⚙️ **Configurações** que abre o painel de configurações avançadas da Engine.

**[Imagem: botao_configuracoes.png]**
*Botão de configurações da Engine*

---

### Seção 4: Indicador de Aba Principal

O último elemento da barra é o indicador de **Aba Principal**. Isso é muito importante e será explicado em detalhes no próximo capítulo.

**[Imagem: indicador_aba.png]**
*Indicador de aba principal*

---

## 2.5 Entendendo os Status dos Scripts

Cada script pode estar em diferentes estados. É importante saber identificá-los:

### Status: Inativo (Desligado)

**Aparência:**
- Botão: ▶️ (play) em cor neutra/cinza
- Nome: Cor normal
- Sem indicadores especiais

**Significado:** O script não está rodando e não fará nada automaticamente.

**[Imagem: status_inativo.png]**
*Script em status inativo*

---

### Status: Ativo (Ligado)

**Aparência:**
- Botão: ⏸️ (pause) ou indicador verde
- Nome: Pode estar destacado
- Possível animação ou indicador de atividade

**Significado:** O script está ligado e realizará suas tarefas automaticamente.

**[Imagem: status_ativo.png]**
*Script em status ativo*

---

### Status: Em Execução

**Aparência:**
- Indicador visual de movimento/animação
- Possível barra de progresso
- Cor verde brilhante ou pulsante

**Significado:** O script está ativamente executando uma tarefa neste momento.

**[Imagem: status_executando.png]**
*Script em execução*

---

### Status: Na Fila (Aguardando)

**Aparência:**
- Indicador amarelo ou laranja
- Possível número indicando posição na fila

**Significado:** O script está ativado, mas aguardando sua vez de executar (outro script está rodando primeiro).

**[Imagem: status_na_fila.png]**
*Script aguardando na fila*

---

### Status: Próximo Ciclo

**Aparência:**
- Timer/contagem regressiva visível
- Indicador de tempo restante

**Significado:** O script terminou uma execução e está aguardando o tempo configurado para a próxima.

**[Imagem: status_proximo_ciclo.png]**
*Script aguardando próximo ciclo*

---

## 2.6 Ativando um Script

Agora que você conhece a interface, vamos aprender a ativar um script.

### Passo a Passo

**Passo 1:** Abra a barra lateral

Clique no ícone ⚙️ para abrir a barra lateral.

---

**Passo 2:** Localize o script desejado

Role a lista se necessário até encontrar o script que você quer ativar.

**[Imagem: localizando_script.png]**
*Localizando um script na lista*

---

**Passo 3:** Clique no botão de play (▶️)

Clique no botão ▶️ ao lado do nome do script.

**[Imagem: clicando_play.png]**
*Clicando no botão play para ativar o script*

---

**Resultado:**

O script será ativado. Dependendo do script:
- Ele pode começar a executar imediatamente
- Ele pode entrar na fila de execução
- Ele pode aguardar o próximo ciclo

**[Imagem: script_ativado.png]**
*Script após ser ativado*

---

> **Atenção:** Alguns scripts precisam ser configurados antes de serem ativados. Se você ativar um script sem configurá-lo, ele pode não fazer nada ou fazer algo diferente do esperado.

---

## 2.7 Abrindo as Configurações de um Script

Cada script tem seu próprio painel de configurações. Veja como acessá-lo:

### Passo a Passo

**Passo 1:** Abra a barra lateral

Clique no ícone ⚙️ para abrir a barra lateral.

---

**Passo 2:** Clique no NOME do script (não no botão play)

Para abrir as configurações, clique no **nome** do script, não no botão de ativação.

**[Imagem: clicando_nome_script.png]**
*Clicando no nome do script para abrir configurações*

---

**Resultado:**

Um painel de configurações será aberto. Cada script tem configurações diferentes.

**[Imagem: painel_configuracoes_aberto.png]**
*Painel de configurações de um script*

---

### Fechando o Painel de Configurações

Para fechar o painel:
1. Clique no **X** no canto superior direito do painel
2. Ou clique fora do painel
3. Ou pressione ESC

---

## 2.8 Desativando um Script

Para desativar um script que está rodando:

### Passo a Passo

**Passo 1:** Localize o script ativo na barra lateral

Scripts ativos terão um indicador visual diferente.

---

**Passo 2:** Clique no botão de pause (⏸️) ou no mesmo botão que você usou para ativar

O botão pode ter mudado de aparência quando o script foi ativado.

**[Imagem: desativando_script.png]**
*Desativando um script*

---

**Resultado:**

O script será desativado:
- Se estava em execução, terminará a ação atual e parará
- Se estava na fila, será removido da fila
- Se estava aguardando próximo ciclo, o timer será cancelado

---

## 2.9 Elementos Visuais Importantes

### Timer de Próximo Ciclo

Quando um script está configurado para rodar em intervalos, você verá um timer mostrando quanto tempo falta para a próxima execução.

**Formato:** `HH:MM:SS` (horas:minutos:segundos)

**[Imagem: timer_proximo_ciclo.png]**
*Timer mostrando tempo para próximo ciclo*

---

### Barra de Progresso

Durante a execução de algumas tarefas, você pode ver uma barra de progresso indicando o andamento.

**[Imagem: barra_progresso.png]**
*Barra de progresso durante execução*

---

### Notificações e Alertas

O sistema pode exibir notificações para informar sobre:
- Início/fim de execuções
- Erros ou problemas
- Captchas detectados
- Comandos agendados

**[Imagem: notificacao_exemplo.png]**
*Exemplo de notificação do sistema*

---

## 2.10 Dicas de Uso da Interface

> **Dica 1:** Você pode manter a barra lateral aberta enquanto joga normalmente. Ela não atrapalha a maioria das ações do jogo.

> **Dica 2:** Se a barra lateral estiver atrapalhando algo, basta fechá-la. Os scripts continuarão rodando mesmo com a barra fechada.

> **Dica 3:** Observe os indicadores de status regularmente para ter certeza de que seus scripts estão funcionando como esperado.

> **Dica 4:** Se algo parecer errado, o primeiro passo é verificar se a aba está definida como "Aba Principal" (veremos isso no próximo capítulo).

---

## 2.11 Próximos Passos

Agora que você conhece a interface, é hora de entender o componente mais importante do sistema: a **Engine**.

A Engine é o "cérebro" do MarquesScripts, e entender como ela funciona vai ajudá-lo a usar o sistema de forma muito mais eficiente.

---

### Resumo do Capítulo

Neste capítulo você aprendeu:

| ✅ | Tarefa |
|----|--------|
| ✅ | Onde fica e como identificar o ícone do MarquesScripts |
| ✅ | Como abrir e fechar a barra lateral |
| ✅ | Quais são as seções da barra lateral |
| ✅ | Como identificar o status de cada script |
| ✅ | Como ativar um script |
| ✅ | Como abrir as configurações de um script |
| ✅ | Como desativar um script |
| ✅ | Quais são os elementos visuais importantes |

---

[→ Próximo Capítulo: A Engine (Central de Controle)](./03_ENGINE.md)

[← Capítulo Anterior: Primeiros Passos](./01_PRIMEIROS_PASSOS.md) | [← Voltar ao Índice](./00_INDICE.md)
