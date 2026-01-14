# Capítulo 13: Configurações Avançadas

[← Voltar ao Índice](./00_INDICE.md) | [← Capítulo Anterior](./12_SCRIPTS_AUXILIARES.md)

---

## Neste Capítulo Você Vai Aprender:

- Como personalizar o sistema de prioridades
- Diferença detalhada entre modo Sequencial e Paralelo
- Como otimizar o desempenho
- Configurações avançadas da Engine
- Notificações e webhooks

---

## 13.1 Sistema de Prioridades

### O Que São Prioridades

Cada script tem um **número de prioridade** que determina a ordem de execução na fila.

**Regra:** Quanto **MENOR** o número, **MAIOR** a prioridade (executa primeiro).

---

### Prioridades Padrão

| Prioridade | Script |
|------------|--------|
| 1 | AutoFarm |
| 2 | AutoColeta |
| 3 | AutoGC |
| 4 | AutoBalancer |
| 5 | AutoPuxarRecursos |
| 6 | Cunhagem em Massa |
| 7 | Auto Enviar |
| 8 | Auto Pacotes |
| 9 | AutoRecrutamento |
| 10 | AutoConstrução |
| 11 | Auto Pesquisa |
| 12 | Upar Paladino |
| 99 | Cunhagem (BG) - Sempre paralelo |

---

### Como Alterar Prioridades

**Passo 1:** Abra as configurações da Engine

Clique em **⚙️ Configurações** na barra lateral.

**[Imagem: abrindo_config_engine.png]**
*Abrindo configurações da Engine*

---

**Passo 2:** Localize a seção de organização

Você verá duas colunas:
- **📊 Sequência** - Scripts em ordem de prioridade
- **🔀 Paralelo** - Scripts que rodam simultaneamente

**[Imagem: colunas_organizacao.png]**
*Colunas de organização*

---

**Passo 3:** Arraste os scripts para reorganizar

1. Clique e segure em um script
2. Arraste para cima ou para baixo
3. A posição na lista define a prioridade

**[Imagem: arrastando_scripts.png]**
*Arrastando para reorganizar*

---

**Passo 4:** Salve as alterações

Clique em **"Salvar"**.

---

## 13.2 Modo Sequencial vs Paralelo - Detalhado

### Modo Sequencial

**Como funciona:**
- Scripts executam **um de cada vez**
- Um script só começa quando o anterior **termina completamente**
- A fila é respeitada rigorosamente

**Vantagens:**
- ✅ Sem conflitos entre scripts
- ✅ Previsível e seguro
- ✅ Menos requisições simultâneas

**Desvantagens:**
- ❌ Mais lento (execução em série)
- ❌ Scripts podem esperar muito tempo

**[Imagem: diagrama_sequencial.png]**
*Diagrama do modo sequencial*

---

### Modo Paralelo

**Como funciona:**
- Scripts executam **ao mesmo tempo**
- Não esperam uns pelos outros
- Cada um faz sua tarefa independentemente

**Vantagens:**
- ✅ Mais rápido
- ✅ Scripts não ficam esperando

**Desvantagens:**
- ❌ Pode causar conflitos
- ❌ Mais requisições simultâneas
- ❌ Pode causar erro 429 (muitas requisições)

**[Imagem: diagrama_paralelo.png]**
*Diagrama do modo paralelo*

---

### Quais Scripts Podem Rodar em Paralelo?

**Podem rodar em paralelo (geralmente seguros):**

| Script 1 | Script 2 | Por que funciona |
|----------|----------|------------------|
| AutoFarm | Cunhagem | Ações diferentes |
| AutoColeta | Cunhagem | Ações diferentes |
| AutoRecrutamento | Cunhagem | Ações diferentes |

**NÃO devem rodar em paralelo (conflitos):**

| Script 1 | Script 2 | Por que conflita |
|----------|----------|------------------|
| AutoFarm | AutoFarm | Mesma ação |
| AutoBalancer | AutoPuxarRecursos | Ambos movem recursos |
| AutoGC | AutoRecrutamento | Ambos recrutam |

---

### Movendo Scripts para Paralelo

**Passo 1:** Abra as configurações da Engine

**Passo 2:** Arraste o script da coluna "Sequência" para "Paralelo"

**[Imagem: movendo_para_paralelo.png]**
*Movendo script para modo paralelo*

**Passo 3:** Salve

> **Atenção:** A Cunhagem (BG) está travada (🔒) no modo paralelo e não pode ser movida.

---

## 13.3 Otimização de Desempenho

### Dica 1: Reduza Scripts Ativos

Menos scripts = menos carga = melhor desempenho.

**Recomendação:** Ative apenas o que você realmente precisa.

---

### Dica 2: Aumente Intervalos

Intervalos maiores = menos requisições = menos chance de problemas.

| Script | Intervalo Mínimo Recomendado |
|--------|------------------------------|
| AutoFarm | 15-20 minutos |
| AutoColeta | 10-15 minutos |
| AutoBalancer | 2-4 horas |
| AutoRecrutamento | 15-30 minutos |
| AutoConstrução | 10-20 minutos |

---

### Dica 3: Use Paralelo com Cuidado

Só mova para paralelo scripts que você tem certeza que não conflitam.

**Combinação segura:**
- Cunhagem (BG) em paralelo
- Todos os outros em sequencial

---

### Dica 4: Reinicie o Navegador

Navegadores acumulam memória. Reinicie diariamente para melhor performance.

---

### Dica 5: Limpe o Cache

Semanalmente, limpe o cache do navegador:
1. Ctrl + Shift + Delete
2. Selecione "Imagens e arquivos em cache"
3. Clique em "Limpar"

---

## 13.4 Intervalo de Verificação da Engine

### O Que É

Define de quanto em quanto tempo a Engine verifica a fila de scripts.

**Localização:** Configurações da Engine → "Intervalo de Verificação"

**[Imagem: intervalo_verificacao.png]**
*Configuração do intervalo de verificação*

---

### Valores e Impactos

| Valor | Efeito |
|-------|--------|
| 500ms | Muito rápido, mais responsivo, mais carga |
| 2000ms (padrão) | Equilibrado |
| 5000ms | Mais lento, menos carga |
| 10000ms | Muito lento, economia máxima |

---

### Quando Alterar

- **Reduzir** (ex: 1000ms): Se você precisa de resposta mais rápida
- **Aumentar** (ex: 5000ms): Se você está tendo problemas de performance

---

## 13.5 Visibilidade de Scripts

Você pode **ocultar** scripts que não usa da barra lateral.

### Como Ocultar

**Passo 1:** Abra as configurações da Engine

**Passo 2:** Localize a seção "Visibilidade"

**Passo 3:** Desmarque os scripts que quer ocultar

**[Imagem: visibilidade_scripts.png]**
*Configuração de visibilidade*

**Passo 4:** Salve

---

### Regras de Visibilidade

- Scripts **ativos** não podem ser ocultados
- Primeiro desative, depois oculte
- Scripts ocultos continuam disponíveis, apenas não aparecem

---

## 13.6 Notificações e Webhooks

### Notificações do Navegador

O MarquesScripts pode enviar notificações do navegador para eventos importantes:

- Captcha detectado
- Script finalizado
- Erro crítico

**Para ativar:**
1. Permita notificações do site do Tribal Wars no navegador
2. As notificações funcionarão automaticamente

**[Imagem: notificacao_navegador.png]**
*Exemplo de notificação*

---

### Webhooks Discord

Você pode receber notificações no Discord através de webhooks.

**Passo 1:** Crie um webhook no seu servidor Discord

1. Abra as configurações do canal
2. Vá em "Integrações" → "Webhooks"
3. Clique em "Novo Webhook"
4. Copie a URL do webhook

**[Imagem: criando_webhook.png]**
*Criando webhook no Discord*

---

**Passo 2:** Configure no MarquesScripts

1. Abra as configurações do script que deseja notificar
2. Cole a URL do webhook no campo apropriado
3. Salve

**[Imagem: configurando_webhook.png]**
*Configurando webhook no script*

---

**Passo 3:** Teste

Ative o script e verifique se a notificação chega no Discord.

---

### Eventos que Podem Notificar

| Evento | Descrição |
|--------|-----------|
| Captcha detectado | Alerta imediato |
| Ciclo completo | Quando um script termina |
| Erro | Quando algo dá errado |
| Comando enviado | Para o Agendador |

---

## 13.7 Backup de Configurações

### Exportando Configurações

Atualmente, as configurações são salvas no navegador (localStorage).

**Para fazer backup:**

1. Abra as ferramentas de desenvolvedor (F12)
2. Vá na aba "Application" ou "Armazenamento"
3. Expanda "Local Storage"
4. Encontre as chaves do MarquesScripts
5. Copie os valores importantes

**[Imagem: exportando_config.png]**
*Exportando configurações*

---

### Restaurando Configurações

1. Abra as ferramentas de desenvolvedor (F12)
2. Vá na aba "Application" ou "Armazenamento"
3. Cole os valores salvos nas mesmas chaves
4. Recarregue a página

---

## 13.8 Dicas Avançadas

> **Dica 1:** Monitore o console (F12 → Console) para ver logs dos scripts. Útil para diagnóstico.

> **Dica 2:** Se algo parecer errado, verifique primeiro a Aba Principal. 90% dos problemas são isso.

> **Dica 3:** Não altere configurações enquanto scripts críticos estão rodando (especialmente o Agendador).

> **Dica 4:** Use intervalos maiores durante a noite/madrugada quando você não está monitorando.

> **Dica 5:** Teste novas configurações em um mundo secundário antes de usar no principal.

---

## 13.9 Resumo das Configurações Avançadas

| Configuração | Onde Fica | Valor Padrão |
|--------------|-----------|--------------|
| Prioridades | Config Engine | 1-12 |
| Modo Paralelo | Config Engine | Apenas Cunhagem |
| Intervalo Engine | Config Engine | 2000ms |
| Visibilidade | Config Engine | Todos visíveis |
| Webhooks | Cada script | Não configurado |

---

### Resumo do Capítulo

| ✅ | Tarefa |
|----|--------|
| ✅ | Como funciona o sistema de prioridades |
| ✅ | Diferença detalhada Sequencial vs Paralelo |
| ✅ | Como otimizar o desempenho |
| ✅ | Como configurar intervalo da Engine |
| ✅ | Como ocultar scripts |
| ✅ | Como configurar notificações e webhooks |
| ✅ | Como fazer backup de configurações |

---

[→ Próximo Capítulo: Solução de Problemas](./14_SOLUCAO_PROBLEMAS.md)

[← Capítulo Anterior: Scripts Auxiliares](./12_SCRIPTS_AUXILIARES.md) | [← Voltar ao Índice](./00_INDICE.md)
