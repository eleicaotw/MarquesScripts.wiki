# Capítulo 5: AutoColeta (Mass Scavenge)

[← Voltar ao Índice](./00_INDICE.md) | [← Capítulo Anterior](./04_AUTOFARM.md)

---

## Neste Capítulo Você Vai Aprender:

- O que é o AutoColeta e como funciona
- Como configurar cada opção
- Como maximizar a eficiência da coleta
- Dicas e soluções de problemas

---

## 5.1 O Que É o AutoColeta?

O **AutoColeta** (também chamado de Mass Scavenge) automatiza o envio de tropas para as **opções de coleta** do jogo Tribal Wars.

### O Que São as Opções de Coleta?

No Tribal Wars, você pode enviar tropas para "coletar recursos" nos arredores da sua aldeia. Existem até **4 níveis** de coleta:

| Nível | Nome | Duração | Recursos | Requisito |
|-------|------|---------|----------|-----------|
| 1 | Coleta curta | ~1 hora | Poucos | Sempre disponível |
| 2 | Coleta média | ~3 horas | Médios | Desbloquear no jogo |
| 3 | Coleta longa | ~8 horas | Bons | Desbloquear no jogo |
| 4 | Coleta máxima | ~12 horas | Muitos | Desbloquear no jogo |

**[Imagem: opcoes_coleta_jogo.png]**
*As 4 opções de coleta no jogo*

### O Que o AutoColeta Faz

1. **Verifica** quais aldeias têm tropas disponíveis
2. **Envia** automaticamente para as opções de coleta
3. **Distribui** as tropas de forma otimizada
4. **Repete** quando as coletas terminam

---

## 5.2 Abrindo o Painel do AutoColeta

### Passo a Passo

**Passo 1:** Abra a barra lateral do MarquesScripts

**Passo 2:** Localize **🌿 AutoColeta** na lista

**Passo 3:** Clique no **nome** para abrir as configurações

**[Imagem: abrindo_autocoleta.png]**
*Abrindo o painel do AutoColeta*

---

## 5.3 Configurações do AutoColeta

### Configuração: Grupo de Aldeias

**O que é:** Define quais aldeias participarão da coleta automática.

**[Imagem: config_grupo_coleta.png]**
*Seleção do grupo de aldeias*

**Opções:**
- **Todas:** Usa todas as suas aldeias
- **Grupo específico:** Selecione um grupo criado no jogo

> **Dica:** Crie um grupo chamado "Coleta" e adicione apenas aldeias que você quer que coletem automaticamente.

---

### Configuração: Níveis de Coleta

**O que é:** Define quais níveis de coleta usar (1, 2, 3 e/ou 4).

**[Imagem: config_niveis_coleta.png]**
*Seleção dos níveis de coleta*

**Como configurar:**
- ✅ Marque os níveis que você quer usar
- ☐ Desmarque os níveis que quer ignorar

**Recomendação:**
- Se você tem muitas tropas: Use todos os 4 níveis
- Se você tem poucas tropas: Use apenas níveis 3 e 4 (mais eficientes)

---

### Configuração: Intervalo de Verificação

**O que é:** Define de quanto em quanto tempo o script verifica se há coletas para enviar.

**[Imagem: config_intervalo_coleta.png]**
*Configuração do intervalo*

**Valores recomendados:**
| Situação | Intervalo |
|----------|-----------|
| Poucos aldeias | 5-10 minutos |
| Muitas aldeias | 10-20 minutos |
| Jogo casual | 30-60 minutos |

---

### Configuração: Tropas de Reserva

**O que é:** Define quantas tropas manter em cada aldeia (não enviar para coleta).

**[Imagem: config_reserva_coleta.png]**
*Configuração de reserva de tropas*

**Por que usar:**
- Para manter defesa mínima
- Para ter tropas disponíveis para farm
- Para usar em ataques de emergência

**Como configurar:**
- Digite a quantidade de cada tipo de tropa a reservar
- Exemplo: Reservar 50 LC significa que o script sempre mantém 50 LC na aldeia

---

### Configuração: Desbloqueio Automático

**O que é:** Desbloqueia automaticamente novos níveis de coleta quando disponíveis.

**[Imagem: config_desbloqueio.png]**
*Opção de desbloqueio automático*

**Como funciona:**
- Quando ativado, o script verifica se há níveis bloqueados
- Se o desbloqueio estiver disponível, ele desbloqueia automaticamente
- Economiza tempo de verificação manual

> **Dica:** Mantenha sempre ativado para não perder oportunidades de desbloquear níveis melhores.

---

## 5.4 Ativando o AutoColeta

### Passo a Passo

**Passo 1:** Configure todas as opções conforme desejado

**Passo 2:** Ative o toggle no painel

**[Imagem: ativando_autocoleta.png]**
*Ativando o AutoColeta*

**Passo 3:** Feche o painel (opcional)

O script funcionará mesmo com o painel fechado.

---

## 5.5 Como o AutoColeta Funciona na Prática

Quando você ativa o AutoColeta, ele segue este fluxo:

```
1. Verifica todas as aldeias do grupo selecionado
              ↓
2. Para cada aldeia, verifica:
   - Há tropas disponíveis?
   - Há opções de coleta livres?
              ↓
3. Se SIM para ambas:
   - Calcula a melhor distribuição de tropas
   - Envia para as opções de coleta
              ↓
4. Aguarda o intervalo configurado
              ↓
5. Repete o processo
```

**[Imagem: fluxo_autocoleta.png]**
*Fluxo de funcionamento do AutoColeta*

---

## 5.6 Distribuição Inteligente de Tropas

O AutoColeta distribui as tropas de forma otimizada entre os níveis de coleta.

### Como Funciona a Distribuição

O script prioriza:
1. **Níveis mais altos primeiro** (mais eficientes)
2. **Preencher completamente** antes de ir para o próximo
3. **Respeitar a reserva** configurada

**Exemplo:**
```
Você tem: 200 Cavalaria Leve
Reserva configurada: 50 LC

Disponível para coleta: 150 LC

Distribuição:
- Nível 4: 60 LC (máximo)
- Nível 3: 50 LC (máximo)
- Nível 2: 30 LC (máximo)
- Nível 1: 10 LC (restante)
```

---

## 5.7 Dicas para Maximizar a Coleta

> **Dica 1:** Use todas as opções de coleta desbloqueadas. Quanto mais níveis, mais recursos.

> **Dica 2:** Combine com o AutoFarm. Tropas retornando do farm podem ir direto para coleta.

> **Dica 3:** Configure uma reserva pequena se você não precisa de defesa.

> **Dica 4:** Crie um grupo só com aldeias seguras (longe de inimigos) para coleta sem reserva.

> **Dica 5:** Desbloqueie os níveis superiores o mais rápido possível - eles dão muito mais recursos.

---

## 5.8 Solução de Problemas

### Problema: AutoColeta não envia tropas

**Verificações:**
1. Você tem tropas disponíveis nas aldeias?
2. As opções de coleta estão livres (não em uso)?
3. O grupo selecionado tem aldeias?
4. Esta aba é a aba principal?

---

### Problema: Algumas aldeias não coletam

**Verificações:**
1. A aldeia está no grupo selecionado?
2. A aldeia tem os níveis de coleta desbloqueados?
3. Todas as tropas estão reservadas?

---

### Problema: Coleta demora para iniciar

**Verificações:**
1. O AutoColeta está ativo (toggle verde)?
2. Há outros scripts na fila antes dele?
3. O intervalo configurado é muito longo?

---

## 5.9 Resumo das Configurações

| Configuração | Valor Recomendado |
|--------------|-------------------|
| Grupo | Aldeias de coleta |
| Níveis | Todos (1, 2, 3, 4) |
| Intervalo | 10-15 minutos |
| Reserva | 20-50 tropas (ou 0 se seguro) |
| Desbloqueio | Ativado |

---

### Resumo do Capítulo

| ✅ | Tarefa |
|----|--------|
| ✅ | O que é o AutoColeta e como funciona |
| ✅ | Como configurar cada opção |
| ✅ | Como a distribuição de tropas funciona |
| ✅ | Dicas para maximizar a eficiência |
| ✅ | Como resolver problemas comuns |

---

[→ Próximo Capítulo: AutoGC](./06_AUTOGC.md)

[← Capítulo Anterior: AutoFarm](./04_AUTOFARM.md) | [← Voltar ao Índice](./00_INDICE.md)
