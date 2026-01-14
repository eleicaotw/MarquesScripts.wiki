# Capítulo 14: Solução de Problemas

[← Voltar ao Índice](./00_INDICE.md)

---

## Neste Capítulo Você Vai Encontrar:

- Problemas mais comuns e suas soluções
- Verificações básicas que resolver 90% dos problemas
- Passo a passo para diagnóstico
- Quando e como contatar o suporte

---

## 14.1 Verificações Básicas (Faça Primeiro!)

Antes de procurar problemas específicos, faça estas verificações. Elas resolvem a maioria dos problemas:

### Checklist Rápido

| # | Verificação | Como Verificar |
|---|-------------|----------------|
| 1 | Tampermonkey está ativo? | Clique no ícone e veja se está verde |
| 2 | O loader está habilitado? | Painel do Tampermonkey → script verde |
| 3 | Você está na aba principal? | Indicador na barra lateral deve estar verde |
| 4 | Há captcha pendente? | Verifique se apareceu captcha em alguma tela |
| 5 | O script está ativado? | Toggle do script deve estar verde/ligado |
| 6 | Sua licença é válida? | Não há mensagem de erro ao carregar |

**[Imagem: checklist_verificacoes.png]**
*Checklist de verificações básicas*

---

## 14.2 Problemas de Carregamento

### Problema: O MarquesScripts não aparece no jogo

**Sintoma:** Você entra no jogo mas não vê o ícone ⚙️ do MarquesScripts.

**Soluções:**

**Solução 1: Verificar o Tampermonkey**

1. Clique no ícone do Tampermonkey na barra do navegador
2. Verifique se está "Habilitado" (verde)
3. Se não estiver, clique para habilitar

**[Imagem: tampermonkey_habilitado.png]**
*Tampermonkey deve estar habilitado*

---

**Solução 2: Verificar o script do loader**

1. Clique no ícone do Tampermonkey
2. Vá em "Painel de Controle" (Dashboard)
3. Encontre o script do MarquesScripts
4. Verifique se está habilitado (toggle verde)

**[Imagem: loader_habilitado.png]**
*Loader deve estar habilitado*

---

**Solução 3: Limpar cache e recarregar**

1. Pressione **Ctrl + Shift + Delete**
2. Selecione "Imagens e arquivos em cache"
3. Clique em "Limpar dados"
4. Pressione **Ctrl + F5** para recarregar a página

**[Imagem: limpar_cache.png]**
*Limpando o cache do navegador*

---

**Solução 4: Verificar conflitos com outras extensões**

1. Desabilite outras extensões temporariamente
2. Recarregue a página
3. Veja se o MarquesScripts aparece
4. Se aparecer, reative as extensões uma por uma para identificar o conflito

---

### Problema: Mensagem "Licença inválida ou erro no servidor"

**Sintoma:** Ao carregar o jogo, aparece um alerta com essa mensagem.

**Causas possíveis:**

| Causa | Solução |
|-------|---------|
| Licença expirada | Renove sua licença |
| ID do jogador incorreto | Verifique com o suporte |
| Problema temporário no servidor | Aguarde alguns minutos e tente novamente |
| Conexão com internet instável | Verifique sua conexão |

**Contato para licença:** +55 (51) 99482-3267

---

### Problema: Mensagem "Licença expirada!"

**Sintoma:** Alerta informando que a licença expirou.

**Solução:** Entre em contato para renovar sua licença.

**Contato:** +55 (51) 99482-3267

---

## 14.3 Problemas com Scripts Não Executando

### Problema: Script está ativo mas não faz nada

**Sintoma:** Você ativou um script, o toggle está verde, mas ele não executa.

**Soluções:**

**Solução 1: Verificar a Aba Principal**

Esta é a causa mais comum!

1. Olhe para o indicador "ABA ATIVA" na barra lateral
2. Se estiver **vermelho** ou **cinza**: esta aba não é a principal
3. Se vermelho: clique para ativar esta aba como principal
4. Se cinza: vá para a aba que está verde ou feche as outras abas

**[Imagem: verificar_aba_principal.png]**
*Verificando a aba principal*

---

**Solução 2: Verificar se há captcha**

1. Navegue pelas telas do jogo
2. Veja se apareceu um captcha em algum lugar
3. Se aparecer, resolva-o
4. Os scripts retornarão automaticamente

---

**Solução 3: Verificar a fila da Engine**

1. Abra a barra lateral
2. Veja se há outro script executando (indicador de progresso)
3. Se houver, aguarde ele terminar
4. Seu script executará em seguida

---

**Solução 4: Verificar configurações do script**

Alguns scripts precisam de configurações para funcionar:
- AutoFarm precisa de tropas disponíveis
- AutoColeta precisa de tropas e opções de coleta livres
- AutoGC precisa de modelos configurados no jogo

---

### Problema: Script executa mas para no meio

**Sintoma:** O script começa a executar mas para antes de terminar.

**Causas e soluções:**

| Causa | Solução |
|-------|---------|
| Captcha apareceu | Resolva o captcha |
| Erro de conexão | Verifique sua internet |
| Muitas requisições (erro 429) | Aguarde alguns minutos |
| Conflito com outro script | Desative outros scripts e teste |

---

## 14.4 Problemas de Desempenho

### Problema: Scripts estão lentos

**Sintoma:** Os scripts demoram muito para executar ou há atrasos.

**Soluções:**

**Solução 1: Reduzir scripts ativos**

1. Desative scripts que não está usando
2. Menos scripts = menos carga = mais velocidade

---

**Solução 2: Aumentar intervalos**

1. Aumente o intervalo entre ciclos dos scripts
2. Exemplo: de 15 para 30 minutos

---

**Solução 3: Verificar o computador**

1. Feche programas desnecessários
2. Verifique uso de memória RAM
3. Reinicie o navegador se estiver usando há muito tempo

---

### Problema: Navegador fica lento

**Sintoma:** O navegador trava ou fica lento quando os scripts estão ativos.

**Soluções:**

1. **Reinicie o navegador** periodicamente
2. **Limpe o cache** semanalmente
3. **Reduza abas abertas** do jogo
4. **Desative scripts** que não precisa

---

## 14.5 Problemas com Comandos/Ações

### Problema: Comandos duplicados

**Sintoma:** O mesmo ataque/farm é enviado mais de uma vez.

**Causa:** Múltiplas abas tentando executar scripts.

**Solução:**
1. Feche todas as abas do jogo exceto uma
2. Defina essa aba como Aba Principal
3. Use apenas essa aba para o MarquesScripts

---

### Problema: Farm não envia ataques

**Verificações:**
1. Há tropas disponíveis nas aldeias?
2. A lista de farm está vazia no Assistente de Saque?
3. Os filtros estão muito restritivos (muralha muito baixa, distância muito curta)?
4. Todas as aldeias estão na blacklist?

**Soluções:**
- Adicione aldeias à lista de farm no jogo
- Relaxe os filtros
- Limpe a blacklist se necessário

---

### Problema: Agendador não envia no horário

**Verificações:**
1. A aba estava em foco no horário de envio?
2. Esta aba era a Aba Principal?
3. O horário de envio não era no passado?
4. Havia tropas disponíveis?

**Soluções:**
- Mantenha a aba em foco para comandos críticos
- Verifique e calibre o offset
- Certifique-se de que as tropas estarão disponíveis

---

## 14.6 Erros Comuns e Mensagens

### Erro: "429 - Too Many Requests"

**O que significa:** Você fez muitas requisições em pouco tempo. O servidor está te bloqueando temporariamente.

**Solução:**
1. Aguarde 2-5 minutos
2. Não recarregue a página repetidamente
3. Aumente os intervalos dos scripts

---

### Erro: "Captcha detectado"

**O que significa:** Um captcha apareceu e os scripts foram pausados.

**Solução:**
1. Encontre onde o captcha apareceu
2. Resolva-o
3. Os scripts voltarão automaticamente

---

### Erro: "Não é possível encontrar a aldeia"

**O que significa:** A coordenada digitada não corresponde a uma aldeia válida.

**Solução:**
1. Verifique se a coordenada está correta (XXX|YYY)
2. Verifique se a aldeia existe
3. Verifique se a aldeia é sua (para algumas funções)

---

## 14.7 Diagnóstico Avançado

Se as soluções acima não funcionaram, siga este diagnóstico:

### Passo 1: Colete Informações

Anote:
- Qual navegador você usa (Chrome, Firefox, Edge)
- Qual versão do navegador
- Qual script está com problema
- Que mensagem de erro aparece (se houver)
- O que você estava tentando fazer

---

### Passo 2: Teste em Modo Limpo

1. Abra uma **janela anônima/privada** do navegador
2. Acesse o Tribal Wars
3. Instale o loader novamente (temporariamente)
4. Veja se o problema persiste

Se funcionar na janela anônima: o problema é algo na sua instalação normal (extensões, cache, etc.)

---

### Passo 3: Verifique o Console

1. Pressione **F12** para abrir as ferramentas de desenvolvedor
2. Vá na aba **Console**
3. Veja se há mensagens de erro em vermelho
4. Tire um print dessas mensagens

**[Imagem: console_erros.png]**
*Console mostrando erros*

---

## 14.8 Contato com Suporte

Se você não conseguiu resolver o problema, entre em contato:

### Informações para o Suporte

Ao contatar, tenha em mãos:

| Informação | Exemplo |
|------------|---------|
| **Seu ID de jogador** | 12345678 |
| **Mundo** | br123 |
| **Navegador** | Chrome 120 |
| **Descrição do problema** | "O AutoFarm não envia ataques" |
| **O que você já tentou** | "Verifiquei a aba principal, está verde" |
| **Prints** | Capturas de tela do erro |

### Canal de Suporte

**WhatsApp:** +55 (51) 99482-3267

**Horário:** Segunda a Sexta, 9h às 18h

---

## 14.9 Prevenção de Problemas

Algumas práticas que evitam a maioria dos problemas:

> **1. Reinicie o navegador diariamente** - Evita acúmulo de memória

> **2. Limpe o cache semanalmente** - Evita arquivos corrompidos

> **3. Use apenas uma aba para scripts** - Evita conflitos

> **4. Mantenha intervalos razoáveis** - Evita bloqueios (429)

> **5. Não ative mais scripts do que precisa** - Menos carga, menos problemas

> **6. Verifique a Aba Principal regularmente** - Evita scripts parados

---

### Resumo do Capítulo

| ✅ | Tarefa |
|----|--------|
| ✅ | Checklist de verificações básicas |
| ✅ | Como resolver problemas de carregamento |
| ✅ | Como resolver scripts não executando |
| ✅ | Como resolver problemas de desempenho |
| ✅ | Significado dos erros comuns |
| ✅ | Como fazer diagnóstico avançado |
| ✅ | Quando e como contatar o suporte |
| ✅ | Práticas de prevenção |

---

[→ Próximo Capítulo: Perguntas Frequentes](./15_FAQ.md)

[← Voltar ao Índice](./00_INDICE.md)
