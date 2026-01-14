# Capítulo 9: AutoRecrutamento

[← Voltar ao Índice](./00_INDICE.md) | [← Capítulo Anterior](./08_AUTOBALANCER.md)

---

## Neste Capítulo Você Vai Aprender:

- O que é o AutoRecrutamento e como funciona
- Como criar modelos de tropas
- Como associar modelos às aldeias
- Configurações avançadas de recrutamento

---

## 9.1 O Que É o AutoRecrutamento?

O **AutoRecrutamento** recruta tropas automaticamente em suas aldeias seguindo **modelos** que você define.

### O Que Ele Faz

1. **Verifica** os recursos disponíveis em cada aldeia
2. **Compara** com o modelo de tropas definido
3. **Recruta** as unidades que faltam (se houver recursos)
4. **Repete** periodicamente

**[Imagem: autorecrutamento_conceito.png]**
*Conceito do AutoRecrutamento*

---

### Diferença para o AutoGC

| AutoGC | AutoRecrutamento |
|--------|------------------|
| Aplica modelos do JOGO | Usa modelos PRÓPRIOS do script |
| Menos controle | Controle total sobre quantidades |
| Mais simples | Mais configurável |

---

## 9.2 Abrindo o Painel do AutoRecrutamento

### Passo a Passo

**Passo 1:** Abra a barra lateral do MarquesScripts

**Passo 2:** Localize **⚔️ Auto Recrutamento** na lista

**Passo 3:** Clique no **nome** para abrir as configurações

**[Imagem: abrindo_autorecrutamento.png]**
*Abrindo o AutoRecrutamento*

---

## 9.3 Estrutura do Painel

```
┌─────────────────────────────────────────────────┐
│  ⚔️ Auto Recrutamento                      [X]  │
├─────────────────────────────────────────────────┤
│  [📊 Status] [📋 Modelos] [🏘️ Aldeias] [⚙️ Config] │
├─────────────────────────────────────────────────┤
│  (Conteúdo da aba selecionada)                  │
└─────────────────────────────────────────────────┘
```

**[Imagem: painel_autorecrutamento.png]**
*Painel do AutoRecrutamento*

---

## 9.4 Aba "Modelos" - Criando Modelos de Tropas

Esta é a aba mais importante. Aqui você define **quais tropas** e **quantas** cada tipo de aldeia deve ter.

**[Imagem: aba_modelos.png]**
*Aba de modelos*

---

### Passo a Passo: Criando um Modelo

**Passo 1:** Clique em **"+ Novo Modelo"**

**[Imagem: botao_novo_modelo.png]**
*Botão para criar novo modelo*

---

**Passo 2:** Dê um nome ao modelo

Escolha um nome descritivo, como:
- "Ofensivo Full"
- "Defensivo LC"
- "Farm Rápido"
- "Suporte"

**[Imagem: nome_modelo.png]**
*Campo para nome do modelo*

---

**Passo 3:** Defina a quantidade de cada tropa

Para cada tipo de unidade, digite a quantidade **máxima** desejada.

**[Imagem: quantidades_tropas.png]**
*Definindo quantidades de tropas*

**Unidades disponíveis:**

| Unidade | Ícone | Prédio |
|---------|-------|--------|
| Lanceiro | 🗡️ | Quartel |
| Espadachim | ⚔️ | Quartel |
| Bárbaro | 🪓 | Quartel |
| Arqueiro | 🏹 | Quartel |
| Explorador | 👁️ | Quartel |
| Cavalaria Leve | 🐎 | Estábulo |
| Arqueiro a Cavalo | 🏇 | Estábulo |
| Cavalaria Pesada | 🛡️ | Estábulo |
| Aríete | 🪵 | Oficina |
| Catapulta | 💣 | Oficina |

---

**Passo 4:** Clique em **"Salvar Modelo"**

**[Imagem: salvar_modelo.png]**
*Salvando o modelo*

---

### Exemplo de Modelos Comuns

#### Modelo "Ofensivo Full"

| Unidade | Quantidade |
|---------|------------|
| Bárbaro | 7.000 |
| Cavalaria Leve | 3.000 |
| Aríete | 300 |
| Catapulta | 100 |

---

#### Modelo "Defensivo Full"

| Unidade | Quantidade |
|---------|------------|
| Lanceiro | 5.000 |
| Espadachim | 5.000 |
| Arqueiro | 2.000 |
| Cavalaria Pesada | 500 |

---

#### Modelo "Farm LC"

| Unidade | Quantidade |
|---------|------------|
| Cavalaria Leve | 2.000 |
| Explorador | 50 |

---

### Editando um Modelo

1. Localize o modelo na lista
2. Clique no ícone de **editar** (✏️)
3. Faça as alterações
4. Clique em **"Salvar"**

**[Imagem: editando_modelo.png]**
*Editando um modelo existente*

---

### Excluindo um Modelo

1. Localize o modelo na lista
2. Clique no ícone de **excluir** (🗑️)
3. Confirme a exclusão

> **Atenção:** Se o modelo estiver sendo usado por alguma aldeia, você precisará reassociar essa aldeia a outro modelo.

---

## 9.5 Aba "Aldeias" - Associando Modelos

Aqui você define **qual modelo** cada aldeia deve usar.

**[Imagem: aba_aldeias.png]**
*Aba de aldeias*

---

### Passo a Passo: Associando uma Aldeia

**Passo 1:** Localize a aldeia na lista

As aldeias são listadas com:
- Coordenada
- Nome
- Modelo atual (se houver)

**[Imagem: lista_aldeias.png]**
*Lista de aldeias*

---

**Passo 2:** Selecione o modelo no dropdown

Clique no dropdown ao lado da aldeia e escolha o modelo desejado.

**[Imagem: selecionando_modelo_aldeia.png]**
*Selecionando modelo para uma aldeia*

---

**Passo 3:** Repita para outras aldeias

Cada aldeia pode ter um modelo diferente.

---

### Associação em Massa

Se você tem muitas aldeias, pode associar por **grupo**:

1. Selecione um grupo no topo da lista
2. Escolha um modelo
3. Clique em **"Aplicar a todo o grupo"**

**[Imagem: associacao_massa.png]**
*Associando modelo a um grupo inteiro*

---

## 9.6 Aba "Config" - Configurações Gerais

**[Imagem: aba_config_recrutamento.png]**
*Aba de configurações*

---

### Configuração: Intervalo de Verificação

**O que é:** De quanto em quanto tempo o script verifica e recruta.

**Formato:** Minutos

**Valores recomendados:**
| Situação | Intervalo |
|----------|-----------|
| Crescimento rápido | 5-10 minutos |
| Manutenção | 15-30 minutos |
| Economia de recursos | 30-60 minutos |

**[Imagem: config_intervalo_recrutamento.png]**
*Configuração de intervalo*

---

### Configuração: Reserva de Recursos

**O que é:** Recursos mínimos a manter nas aldeias (não usar para recrutar).

**Modos disponíveis:**

| Modo | Descrição |
|------|-----------|
| **Quantidade fixa** | Reserva X de cada recurso |
| **Porcentagem** | Reserva X% do armazém |

**[Imagem: config_reserva_recursos.png]**
*Configuração de reserva*

**Por que usar:**
- Manter recursos para construções
- Manter recursos para cunhagem
- Evitar zerar o armazém

---

### Configuração: Máximo por Fila

**O que é:** Quantidade máxima de unidades a recrutar por vez.

**[Imagem: config_maximo_fila.png]**
*Configuração de máximo por fila*

**Por que usar:**
- Limita o tempo de recrutamento por ação
- Distribui melhor os recursos ao longo do tempo

**Exemplo:**
- Máximo por fila: 50
- Se faltam 200 lanceiros, recruta 50 por vez (4 ciclos)

---

### Configuração: Filas por Prédio

**O que é:** Quantas filas de recrutamento usar simultaneamente em cada prédio.

**[Imagem: config_filas_predio.png]**
*Configuração de filas por prédio*

| Prédio | Recomendado |
|--------|-------------|
| Quartel | 3-5 filas |
| Estábulo | 2-3 filas |
| Oficina | 1-2 filas |

> **Nota:** O número máximo de filas depende do nível do prédio no jogo.

---

## 9.7 Ativando o AutoRecrutamento

### Passo a Passo

**Passo 1:** Crie pelo menos um modelo

**Passo 2:** Associe o modelo às aldeias desejadas

**Passo 3:** Configure as opções gerais

**Passo 4:** Ative o toggle na aba Status

**[Imagem: ativando_autorecrutamento.png]**
*Ativando o AutoRecrutamento*

---

## 9.8 Como o Script Decide o Que Recrutar

O AutoRecrutamento usa esta lógica:

```
Para cada aldeia:
1. Verificar tropas atuais
2. Comparar com o modelo
3. Calcular o que falta
4. Verificar recursos disponíveis (menos reserva)
5. Recrutar o máximo possível (respeitando limite por fila)
```

**Exemplo:**

```
Modelo: 5.000 Lanceiros
Tropas atuais: 3.000 Lanceiros
Faltam: 2.000 Lanceiros

Recursos disponíveis: 100.000 de cada
Reserva: 10.000 de cada
Disponível para recrutar: 90.000 de cada

Custo por Lanceiro: 50 madeira, 30 argila, 10 ferro
Máximo possível: ~1.800 Lanceiros

Máximo por fila: 50
Recruta: 50 Lanceiros neste ciclo
Próximo ciclo: recruta mais 50
...até atingir 5.000
```

---

## 9.9 Dicas de Uso

> **Dica 1:** Crie modelos específicos para cada função (off, def, farm, suporte).

> **Dica 2:** Use reserva de recursos se você também está construindo ou cunhando.

> **Dica 3:** Comece com máximo por fila baixo (25-50) para não consumir todos os recursos de uma vez.

> **Dica 4:** Revise os modelos periodicamente conforme sua estratégia muda.

> **Dica 5:** Para aldeias novas, crie um modelo "Starter" com menos tropas.

---

## 9.10 Solução de Problemas

### Problema: Não está recrutando

**Verificações:**
1. Há modelo associado à aldeia?
2. Há recursos suficientes (após reserva)?
3. A aldeia tem os prédios necessários (quartel, estábulo, oficina)?
4. As tropas atuais já atingiram o modelo?

---

### Problema: Recrutando errado

**Verificações:**
1. O modelo está correto?
2. A aldeia está associada ao modelo certo?
3. Houve conflito com outro script (AutoGC)?

---

### Problema: Recursos acabando

**Soluções:**
1. Aumente a reserva de recursos
2. Reduza o máximo por fila
3. Aumente o intervalo entre ciclos

---

## 9.11 Resumo das Configurações

| Configuração | Valor Recomendado |
|--------------|-------------------|
| Intervalo | 15-30 minutos |
| Reserva | 10.000-20.000 ou 10-20% |
| Máximo por fila | 25-50 |
| Filas Quartel | 3-5 |
| Filas Estábulo | 2-3 |
| Filas Oficina | 1-2 |

---

### Resumo do Capítulo

| ✅ | Tarefa |
|----|--------|
| ✅ | O que é o AutoRecrutamento |
| ✅ | Como criar modelos de tropas |
| ✅ | Como associar modelos às aldeias |
| ✅ | Configurações de reserva e filas |
| ✅ | Como o script decide o que recrutar |
| ✅ | Dicas e solução de problemas |

---

[→ Próximo Capítulo: AutoConstrução](./10_AUTOCONSTRUCAO.md)

[← Capítulo Anterior: AutoBalancer](./08_AUTOBALANCER.md) | [← Voltar ao Índice](./00_INDICE.md)
