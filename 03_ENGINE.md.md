# Capítulo 3: A Engine (Central de Controle)

[← Voltar ao Índice](./00_INDICE.md) | [← Capítulo Anterior](./02_INTERFACE.md)

---

## Neste Capítulo Você Vai Aprender:

- O que é a Engine e por que ela é importante
- Como funciona o sistema de fila de execução
- O que é a "Aba Principal" e por que você precisa configurá-la
- Como acessar e usar as configurações da Engine
- Como organizar a prioridade dos scripts
- Diferença entre modo Sequencial e Paralelo

---

## 3.1 O Que É a Engine?

A **Engine** (pronuncia-se "ênjin") é o **coração** do MarquesScripts. Ela é responsável por:

| Função | O Que Faz |
|--------|-----------|
| **Coordenar scripts** | Decide qual script executa e quando |
| **Gerenciar a fila** | Organiza a ordem de execução dos scripts |
| **Controlar abas** | Garante que apenas uma aba execute scripts |
| **Detectar problemas** | Identifica captchas e erros |
| **Sincronizar** | Mantém tudo funcionando em harmonia |

### Por Que a Engine É Importante?

Imagine que você ativou 5 scripts ao mesmo tempo:
- AutoFarm
- AutoColeta
- Cunhagem
- AutoRecrutamento
- AutoBalancer

Sem a Engine, todos tentariam executar ao mesmo tempo, causando:
- Conflitos entre ações
- Erros no jogo
- Comandos duplicados
- Banimentos

**A Engine resolve isso** organizando tudo em uma fila inteligente, garantindo que cada script execute na hora certa, sem conflitos.

**[Imagem: engine_organizando.png]**
*Ilustração: A Engine organizando múltiplos scripts*

---

## 3.2 O Sistema de Fila

Quando você ativa múltiplos scripts, eles entram em uma **fila de execução**.

### Como Funciona a Fila

```
Você ativa 4 scripts:

      ┌─────────────┐
   1º │  AutoFarm   │ ← Executando agora
      ├─────────────┤
   2º │ AutoColeta  │ ← Aguardando
      ├─────────────┤
   3º │   AutoGC    │ ← Aguardando
      ├─────────────┤
   4º │ Recrutamento│ ← Aguardando
      └─────────────┘
```

**O que acontece:**

1. O **primeiro script** da fila começa a executar
2. Os **outros scripts** ficam aguardando
3. Quando o primeiro termina, o **segundo** começa
4. E assim por diante...

**[Imagem: fila_execucao.png]**
*Visualização da fila de execução*

---

### Ordem da Fila: Prioridades

A Engine não coloca os scripts na fila aleatoriamente. Cada script tem uma **prioridade** (um número).

**Quanto MENOR o número, MAIOR a prioridade** (executa primeiro).

| Prioridade | Script | Significado |
|------------|--------|-------------|
| 1 | AutoFarm | Executa primeiro |
| 2 | AutoColeta | Executa segundo |
| 3 | AutoGC | Executa terceiro |
| ... | ... | ... |
| 99 | Cunhagem (BG) | Caso especial (paralelo) |

> **Nota:** Você pode alterar essas prioridades nas configurações da Engine (veremos mais adiante).

---

## 3.3 A Aba Principal

Esta é **uma das configurações mais importantes** do MarquesScripts. Preste muita atenção!

### O Que É a Aba Principal?

Quando você joga Tribal Wars, pode ter várias abas do jogo abertas no navegador. Por exemplo:
- Aba 1: Visão geral das aldeias
- Aba 2: Mapa
- Aba 3: Praça de reunião

**O MarquesScripts precisa saber qual dessas abas deve executar os scripts.** Essa aba é chamada de **Aba Principal**.

**[Imagem: multiplas_abas.png]**
*Exemplo de múltiplas abas do jogo abertas*

---

### Por Que Isso É Importante?

Se não houvesse o conceito de Aba Principal:
- Todas as abas tentariam executar os scripts
- Você enviaria comandos duplicados (ex: mesmo farm 3 vezes)
- Haveria conflitos e erros
- O jogo poderia te banir por comportamento suspeito

**Com a Aba Principal:**
- Apenas UMA aba executa os scripts
- As outras abas ficam "dormindo"
- Sem duplicações, sem conflitos

---

### Como Identificar a Aba Principal

Na barra lateral do MarquesScripts, o último item é o indicador de Aba Principal.

**Cores e Significados:**

| Cor | Aparência | Significado |
|-----|-----------|-------------|
| 🟢 **Verde** | Estável | Esta aba É a aba principal |
| 🔴 **Vermelho** | Piscando | NENHUMA aba é principal (PROBLEMA!) |
| ⚪ **Cinza** | Desabilitado | OUTRA aba é a principal |

**[Imagem: indicador_aba_principal_estados.png]**
*Os três estados do indicador de Aba Principal*

---

### Como Definir a Aba Principal

**Situação 1: Indicador está VERMELHO (piscando)**

Isso significa que nenhuma aba está definida como principal. **Seus scripts NÃO estão rodando!**

**Solução:**
1. Clique no botão vermelho "ABA ATIVA"
2. O botão ficará verde
3. Esta aba agora é a principal

**[Imagem: definindo_aba_principal.png]**
*Clicando para definir a aba principal*

---

**Situação 2: Indicador está CINZA**

Isso significa que OUTRA aba é a principal. Os scripts estão rodando, mas na outra aba.

**Se você quiser que ESTA aba seja a principal:**
1. Você precisará ir até a outra aba e fechá-la
2. Ou esperar o sistema transferir automaticamente

> **Dica:** Normalmente, você não precisa se preocupar se está cinza. Os scripts estão funcionando em outra aba.

---

**Situação 3: Indicador está VERDE**

Perfeito! Esta aba é a principal e os scripts estão funcionando normalmente.

---

### Transferência Automática

Se você fechar a aba principal, o sistema automaticamente:
1. Detecta que a aba principal foi fechada
2. Procura outra aba aberta do jogo
3. Define essa aba como a nova principal

Isso leva alguns segundos (5-10 segundos).

**[Imagem: transferencia_automatica.png]**
*Sistema transferindo aba principal automaticamente*

---

## 3.4 Configurações da Engine

A Engine tem seu próprio painel de configurações onde você pode personalizar o comportamento do sistema.

### Como Acessar

**Passo 1:** Abra a barra lateral (clique no ícone ⚙️)

**Passo 2:** Role até o final da barra

**Passo 3:** Clique no botão **"⚙️ Configurações"**

**[Imagem: acessando_config_engine.png]**
*Acessando as configurações da Engine*

---

**Resultado:** O painel de configurações da Engine será aberto.

**[Imagem: painel_config_engine.png]**
*Painel de configurações da Engine*

---

### Opções Disponíveis

#### Opção 1: Intervalo de Verificação

**O que é:** Define de quanto em quanto tempo a Engine verifica se há scripts para executar.

**Valor padrão:** 2000ms (2 segundos)

**Faixa permitida:** 500ms a 10000ms

**Quando aumentar:**
- Se você tem uma conexão de internet lenta
- Se o jogo está apresentando lentidão

**Quando diminuir:**
- Se você quer respostas mais rápidas
- Se você tem boa conexão e computador rápido

**[Imagem: config_intervalo_verificacao.png]**
*Configuração do intervalo de verificação*

---

#### Opção 2: Organização de Scripts (Prioridade)

**O que é:** Permite reorganizar a ordem de execução dos scripts.

**Como funciona:** Você verá duas colunas:

| Coluna | Nome | Significado |
|--------|------|-------------|
| Esquerda | 📊 Sequência | Scripts que rodam UM POR VEZ |
| Direita | 🔀 Paralelo | Scripts que rodam SIMULTANEAMENTE |

**[Imagem: colunas_organizacao.png]**
*Colunas de organização: Sequencial e Paralelo*

---

**Para reorganizar:**

1. Clique em um script e **ARRASTE** para a posição desejada
2. Você pode arrastar:
   - Para cima/baixo (mudar prioridade)
   - Para a outra coluna (mudar de sequencial para paralelo)

**[Imagem: arrastando_script.png]**
*Arrastando um script para reorganizar*

---

> **Atenção:** O script de **Cunhagem (BG)** tem um cadeado 🔒 e está travado na coluna "Paralelo". Isso porque ele foi projetado para SEMPRE rodar em paralelo e não pode ser movido.

---

#### Opção 3: Visibilidade de Scripts

**O que é:** Define quais scripts aparecem na barra lateral.

**Como usar:**
- ✅ **Marcado:** Script aparece na barra lateral
- ☐ **Desmarcado:** Script fica oculto

**Por que usar:**
- Para esconder scripts que você não usa
- Para ter uma barra lateral mais limpa

**[Imagem: config_visibilidade.png]**
*Configuração de visibilidade dos scripts*

> **Nota:** Scripts ativos não podem ser ocultados. Primeiro desative-os, depois oculte.

---

### Salvando as Configurações

Após fazer alterações:

1. Clique no botão **"Salvar"**
2. Aguarde a confirmação
3. As novas configurações entram em vigor imediatamente

**[Imagem: salvando_configuracoes.png]**
*Salvando as configurações da Engine*

---

## 3.5 Modo Sequencial vs Modo Paralelo

Esta é uma configuração avançada, mas importante de entender.

### Modo Sequencial (Padrão)

**Como funciona:**
- Scripts executam **UM DE CADA VEZ**
- Um script só começa quando o anterior termina
- É mais seguro e evita conflitos

**Exemplo:**
```
Tempo    0s     30s     60s     90s
         │       │       │       │
Script 1 ████████│       │       │
Script 2         ████████│       │
Script 3                 ████████│
```

**Quando usar:**
- Para a maioria dos scripts
- Quando você não tem certeza

---

### Modo Paralelo

**Como funciona:**
- Scripts executam **AO MESMO TEMPO**
- Mais rápido, mas pode causar conflitos
- Apenas para scripts que não interferem entre si

**Exemplo:**
```
Tempo    0s     30s     60s     90s
         │       │       │       │
Script 1 ████████│       │       │
Script 2 ████████│       │       │
Script 3 ████████│       │       │
```

**Quando usar:**
- Para scripts independentes (ex: Cunhagem não interfere com AutoColeta)
- Quando você precisa de máxima eficiência

---

### Recomendações de Modo

| Script | Modo Recomendado | Motivo |
|--------|------------------|--------|
| AutoFarm | Sequencial | Usa muitas requisições, pode conflitar |
| AutoColeta | Sequencial ou Paralelo | Relativamente independente |
| AutoGC | Sequencial | Faz muitas ações em sequência |
| Cunhagem (BG) | Paralelo (obrigatório) | Roda em background continuamente |
| AutoBalancer | Sequencial | Usa comerciantes, pode conflitar |
| AutoRecrutamento | Sequencial | Pode conflitar com outros scripts de recursos |

---

## 3.6 Detecção de Captcha

A Engine monitora constantemente se um captcha aparece no jogo.

### O Que Acontece Quando Um Captcha Aparece

1. A Engine **detecta** o captcha
2. **TODOS os scripts são pausados** imediatamente
3. Você é **notificado** (som ou alerta)
4. Você precisa **resolver o captcha** manualmente
5. Após resolver, os scripts **retomam automaticamente**

**[Imagem: captcha_detectado.png]**
*Notificação de captcha detectado*

---

### Como Resolver

1. Vá até a tela onde o captcha apareceu
2. Complete o desafio (geralmente um puzzle ou seleção de imagens)
3. Clique em confirmar
4. Aguarde alguns segundos
5. Os scripts retornarão automaticamente

> **Dica:** Se você usa o Agendador de Comandos, tente resolver o captcha rapidamente para não perder comandos agendados.

---

## 3.7 Prioridade Especial: O Agendador

O **Agendador de Comandos** tem uma prioridade especial sobre todos os outros scripts.

### Como Funciona

Quando há um comando agendado:
1. A Engine verifica se o horário do comando está próximo
2. **30 segundos antes**, ela **bloqueia todos os outros scripts**
3. O comando é enviado no horário exato
4. Os outros scripts são **liberados** para continuar

```
Exemplo: Comando agendado para 14:30:00

14:29:30 → Engine bloqueia outros scripts
14:29:30 a 14:30:00 → Nenhum outro script executa
14:30:00 → Comando é enviado
14:30:01 → Scripts são liberados
```

**[Imagem: prioridade_agendador.png]**
*Agendador bloqueando outros scripts*

---

> **Atenção:** Por isso, se você tem comandos agendados importantes, evite ativar muitos scripts pesados ao mesmo tempo. A Engine vai gerenciar, mas é bom evitar sobrecarga.

---

## 3.8 Dicas para Usar a Engine de Forma Eficiente

> **Dica 1:** Sempre verifique se você tem uma Aba Principal definida (indicador verde). Sem isso, nada funciona!

> **Dica 2:** Não ative mais scripts do que você realmente precisa. Menos scripts = menos chance de problemas.

> **Dica 3:** Se você usa o Agendador, não ative scripts pesados perto do horário dos comandos.

> **Dica 4:** Se algo estiver estranho, a primeira coisa a verificar é: "Estou na aba principal?"

> **Dica 5:** Mantenha a aba principal em foco (visível) para melhor desempenho, especialmente ao usar o Agendador.

---

## 3.9 Próximos Passos

Agora que você entende como a Engine funciona, está pronto para aprender sobre cada script individualmente!

Nos próximos capítulos, vamos detalhar cada script, suas configurações e como usá-los da melhor forma.

---

### Resumo do Capítulo

Neste capítulo você aprendeu:

| ✅ | Tarefa |
|----|--------|
| ✅ | O que é a Engine e por que ela é importante |
| ✅ | Como funciona o sistema de fila de execução |
| ✅ | O que é a Aba Principal e como configurá-la |
| ✅ | Como acessar as configurações da Engine |
| ✅ | Como reorganizar a prioridade dos scripts |
| ✅ | Diferença entre modo Sequencial e Paralelo |
| ✅ | Como a Engine lida com captchas |
| ✅ | A prioridade especial do Agendador |

---

[→ Próximo Capítulo: AutoFarm](./04_AUTOFARM.md)

[← Capítulo Anterior: Conhecendo a Interface](./02_INTERFACE.md) | [← Voltar ao Índice](./00_INDICE.md)
