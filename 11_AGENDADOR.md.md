# Capítulo 11: Agendador de Comandos

[← Voltar ao Índice](./00_INDICE.md)

---

## Neste Capítulo Você Vai Aprender:

- O que é o Agendador e para que serve
- Como agendar ataques e apoios
- Como configurar o horário com precisão
- O sistema de offset para ajuste fino
- Dicas para comandos críticos

---

## 11.1 O Que É o Agendador?

O **Agendador de Comandos** permite programar ataques e apoios para serem enviados em **horários específicos**, com **precisão de milissegundos**.

### Quando Usar

| Situação | Por Que Usar |
|----------|--------------|
| **Ataques coordenados** | Todos os ataques chegam no mesmo segundo |
| **Snipe de defesa** | Apoio chega no último momento possível |
| **Trens de nobres** | Sequência de nobres chegando em intervalos precisos |
| **Fake timing** | Fakes chegando em horários estratégicos |

**[Imagem: agendador_exemplo.png]**
*Exemplo de comandos agendados*

---

## 11.2 Abrindo o Agendador

### Passo a Passo

**Passo 1:** Abra a barra lateral do MarquesScripts

**Passo 2:** Localize **📅 Agendador** na lista

**Passo 3:** Clique para abrir o painel

**[Imagem: abrindo_agendador.png]**
*Abrindo o Agendador*

---

## 11.3 Conhecendo o Painel do Agendador

O painel do Agendador é mais complexo que os outros scripts:

```
┌─────────────────────────────────────────────────┐
│  📅 Agendador de Comandos                  [X]  │
├─────────────────────────────────────────────────┤
│  [Novo Comando] [Comandos Agendados] [Config]   │
├─────────────────────────────────────────────────┤
│                                                 │
│  Aldeia Origem: [_______________] [🔍]          │
│  Aldeia Destino: [_______________] [🔍]         │
│                                                 │
│  Tropas:                                        │
│  [img] Lanceiro: [____]  [img] Espada: [____]   │
│  [img] Bárbaro:  [____]  [img] Arqueiro:[____]  │
│  ...                                            │
│                                                 │
│  Horário de Chegada: [DD/MM/AAAA HH:MM:SS:mmm]  │
│                                                 │
│  Offset (ms): [____] (+/- ajuste fino)          │
│                                                 │
│  [▶️ AGENDAR COMANDO]                           │
│                                                 │
└─────────────────────────────────────────────────┘
```

**[Imagem: painel_agendador_completo.png]**
*Painel completo do Agendador*

---

## 11.4 Agendando um Comando - Passo a Passo

### Passo 1: Selecione a Aldeia de Origem

No campo **"Aldeia Origem"**, digite a coordenada da aldeia que enviará o comando.

**Formato:** `XXX|YYY`

**[Imagem: agendador_origem.png]**
*Campo de aldeia de origem*

> **Dica:** Você pode clicar no ícone 🔍 para selecionar de uma lista das suas aldeias.

---

### Passo 2: Selecione a Aldeia de Destino

No campo **"Aldeia Destino"**, digite a coordenada do alvo.

**Formato:** `XXX|YYY`

**[Imagem: agendador_destino.png]**
*Campo de aldeia de destino*

---

### Passo 3: Defina as Tropas

Nos campos de tropas, digite a quantidade de cada unidade que será enviada.

**[Imagem: agendador_tropas.png]**
*Campos de tropas*

**Deixe em branco** ou **0** as unidades que não serão enviadas.

---

### Passo 4: Defina o Horário de Chegada

Este é o campo mais importante. Digite o horário em que o comando deve **CHEGAR** ao destino.

**Formato:** `DD/MM/AAAA HH:MM:SS:mmm`

**Onde:**
- `DD` = Dia (01-31)
- `MM` = Mês (01-12)
- `AAAA` = Ano (ex: 2026)
- `HH` = Hora (00-23)
- `MM` = Minutos (00-59)
- `SS` = Segundos (00-59)
- `mmm` = Milissegundos (000-999)

**Exemplo:** `15/01/2026 14:30:00:000`

**[Imagem: agendador_horario.png]**
*Campo de horário de chegada*

> **Atenção:** O Agendador calcula automaticamente o horário de **envio** baseado no tempo de viagem das tropas.

---

### Passo 5: Configure o Offset (Opcional)

O **Offset** é um ajuste fino em milissegundos para compensar a latência da sua conexão.

**[Imagem: agendador_offset.png]**
*Campo de offset*

**Como funciona:**
- `+100` = Atrasa o envio em 100ms (comando chega 100ms depois)
- `-100` = Adianta o envio em 100ms (comando chega 100ms antes)
- `0` = Sem ajuste

**Quando usar:**
- Se seus comandos estão chegando **antes** do esperado: use offset **positivo**
- Se seus comandos estão chegando **depois** do esperado: use offset **negativo**

---

### Passo 6: Agende o Comando

Clique no botão **"▶️ AGENDAR COMANDO"**.

**[Imagem: agendador_botao_agendar.png]**
*Botão de agendar*

**Resultado:**

O comando será adicionado à lista de comandos agendados.

**[Imagem: comando_agendado.png]**
*Comando adicionado à lista*

---

## 11.5 Visualizando Comandos Agendados

Clique na aba **"Comandos Agendados"** para ver todos os comandos programados.

**[Imagem: lista_comandos_agendados.png]**
*Lista de comandos agendados*

### Informações Exibidas

Para cada comando, você verá:

| Campo | Descrição |
|-------|-----------|
| **Origem** | Coordenada de onde sai |
| **Destino** | Coordenada do alvo |
| **Tropas** | Resumo das unidades |
| **Chegada** | Horário previsto de chegada |
| **Envio** | Horário em que será enviado |
| **Status** | Pendente, Enviando, Enviado, Erro |

### Cancelando um Comando

Para cancelar um comando antes de ser enviado:

1. Localize o comando na lista
2. Clique no botão **"✕"** ou **"Cancelar"**

**[Imagem: cancelando_comando.png]**
*Cancelando um comando agendado*

> **Atenção:** Você só pode cancelar comandos que ainda não foram enviados.

---

## 11.6 Como o Agendador Funciona Internamente

Entender o funcionamento interno ajuda a usar melhor o Agendador.

### O Cálculo do Horário de Envio

```
Horário de Chegada desejado: 14:30:00:000
Tempo de viagem das tropas:  00:45:00:000 (45 minutos)
                             ─────────────
Horário de Envio calculado:  13:45:00:000
```

O Agendador calcula automaticamente quando enviar para que chegue no horário desejado.

---

### A Prioridade do Agendador

O Agendador tem **prioridade absoluta** sobre todos os outros scripts.

**O que acontece:**

1. 30 segundos antes do horário de envio, a Engine **bloqueia** todos os outros scripts
2. O Agendador fica "de prontidão"
3. No momento exato, o comando é enviado
4. Após o envio, os outros scripts são **liberados**

**[Imagem: prioridade_agendador.png]**
*Agendador bloqueando outros scripts*

> **Importante:** Por isso, mantenha a aba do jogo aberta e em foco quando tiver comandos críticos agendados.

---

## 11.7 Dicas para Precisão Máxima

### Dica 1: Mantenha a Aba em Foco

Navegadores reduzem a prioridade de abas em segundo plano. Para máxima precisão:
- Mantenha a aba do Tribal Wars **visível**
- Não minimize o navegador
- Evite trocar de aba perto do horário de envio

---

### Dica 2: Calibre seu Offset

Faça testes para descobrir o offset ideal da sua conexão:

1. Agende um comando de **apoio** (não ataque) para uma aldeia sua
2. Anote o horário de chegada esperado
3. Verifique o horário real de chegada
4. A diferença é seu offset

**Exemplo:**
```
Chegada esperada: 14:30:00:000
Chegada real:     14:30:00:150 (150ms de atraso)
Offset a usar:    -150 (para compensar)
```

---

### Dica 3: Evite Muitos Comandos no Mesmo Segundo

Se você tem vários comandos programados para o mesmo segundo:
- O Agendador enviará em sequência rápida
- Pode haver pequenos atrasos entre eles
- Para trens de nobres, adicione intervalos mínimos (ex: 50-100ms entre cada)

---

### Dica 4: Verifique a Aba Principal

O Agendador só funciona se esta aba for a **Aba Principal**.

Verifique o indicador na barra lateral antes de agendar comandos críticos.

---

### Dica 5: Feche Programas Pesados

Para máxima precisão, feche outros programas que consomem recursos:
- Jogos
- Streams de vídeo
- Downloads grandes

---

## 11.8 Agendando Trens de Nobres

Um uso comum do Agendador é criar "trens" de nobres que chegam em sequência.

### O Que É um Trem de Nobres

Um **trem** é uma sequência de ataques que chegam em intervalos muito curtos:

```
Ataque 1 (Nobre 1): Chega às 14:30:00:000
Ataque 2 (Nobre 2): Chega às 14:30:00:200
Ataque 3 (Nobre 3): Chega às 14:30:00:400
Ataque 4 (Nobre 4): Chega às 14:30:00:600
```

### Como Configurar

**Passo 1:** Agende o primeiro ataque normalmente

**Passo 2:** Para cada ataque seguinte, adicione o intervalo desejado

| Ataque | Horário |
|--------|---------|
| 1 | 14:30:00:000 |
| 2 | 14:30:00:200 |
| 3 | 14:30:00:400 |
| 4 | 14:30:00:600 |

**[Imagem: trem_nobres.png]**
*Trem de nobres configurado*

> **Dica:** Intervalos de 150-250ms são bons para trens. Muito próximos podem causar problemas.

---

## 11.9 Solução de Problemas

### Problema: Comando não foi enviado

**Verificações:**
1. A aba estava em foco no horário de envio?
2. Esta aba era a aba principal?
3. O navegador não estava travado/lento?
4. O horário de envio não era no passado?

---

### Problema: Comando chegou fora do horário

**Verificações:**
1. O offset está configurado corretamente?
2. A aba estava em foco?
3. A conexão de internet estava estável?

**Solução:** Calibre o offset fazendo testes com apoios.

---

### Problema: "Erro ao enviar comando"

**Causas possíveis:**
1. Tropas não disponíveis (estavam em outro comando)
2. Aldeia de origem não é sua
3. Aldeia de destino não existe
4. Captcha apareceu

**Solução:** Verifique os pré-requisitos e tente novamente.

---

## 11.10 Resumo das Configurações

| Campo | Descrição | Exemplo |
|-------|-----------|---------|
| Origem | Sua aldeia | 500\|500 |
| Destino | Alvo | 510\|510 |
| Tropas | Unidades a enviar | 100 LC |
| Horário | Quando deve CHEGAR | 15/01/2026 14:30:00:000 |
| Offset | Ajuste em ms | -100 |

---

### Resumo do Capítulo

| ✅ | Tarefa |
|----|--------|
| ✅ | O que é o Agendador e para que serve |
| ✅ | Como agendar um comando passo a passo |
| ✅ | Como funciona o sistema de offset |
| ✅ | Como a prioridade do Agendador funciona |
| ✅ | Dicas para máxima precisão |
| ✅ | Como criar trens de nobres |
| ✅ | Solução de problemas comuns |

---

[→ Próximo Capítulo: Scripts Auxiliares](./12_SCRIPTS_AUXILIARES.md)

[← Voltar ao Índice](./00_INDICE.md)
