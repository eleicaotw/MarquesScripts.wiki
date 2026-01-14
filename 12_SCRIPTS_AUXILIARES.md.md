# Capítulo 12: Scripts Auxiliares

[← Voltar ao Índice](./00_INDICE.md) | [← Capítulo Anterior](./11_AGENDADOR.md)

---

## Neste Capítulo Você Vai Aprender:

- Sobre os scripts auxiliares disponíveis
- Como usar cada um deles
- Quando cada script é útil

---

## 12.1 Visão Geral dos Scripts Auxiliares

Além dos scripts principais, o MarquesScripts oferece vários **scripts auxiliares** que complementam as funcionalidades:

| Script | Função |
|--------|--------|
| **AutoPuxarRecursos** | Puxa recursos para aldeias centrais |
| **Auto Enviar Recursos** | Envia recursos para aldeias específicas |
| **Auto Pacotes** | Coleta pacotes e recompensas |
| **Auto Pesquisa** | Automatiza pesquisas na Academia |
| **Upar Paladino** | Treina o paladino automaticamente |

---

## 12.2 AutoPuxarRecursos 📦

### O Que Faz

Puxa recursos de aldeias vizinhas para uma **aldeia central** (geralmente usada para cunhagem).

**[Imagem: autopuxarrecursos_conceito.png]**
*Conceito do AutoPuxarRecursos*

### Configurações Principais

| Configuração | Descrição |
|--------------|-----------|
| **Aldeia Base** | Coordenada da aldeia que RECEBE recursos |
| **Grupo** | Aldeias que ENVIAM recursos |
| **Distância Máxima** | Raio em campos |
| **Reserva** | % de recursos a manter nas aldeias doadoras |
| **Proporção Moedas** | Envia na proporção ideal para cunhar |

**[Imagem: painel_autopuxarrecursos.png]**
*Painel do AutoPuxarRecursos*

---

### Configurando Múltiplas Aldeias Base

Você pode ter várias aldeias recebendo recursos:

1. Clique em **"+ Adicionar aldeia base"**
2. Digite a coordenada
3. Selecione o grupo de aldeias doadoras
4. Defina a distância máxima
5. Repita para outras aldeias

**[Imagem: multiplas_aldeias_base.png]**
*Configurando múltiplas aldeias base*

---

### Proporção para Moedas

Quando ativado, os recursos são enviados na proporção ideal para cunhar:

| Recurso | Proporção |
|---------|-----------|
| Madeira | ~34% |
| Argila | ~36% |
| Ferro | ~30% |

Isso evita que um recurso sobre enquanto outros faltam.

**[Imagem: proporcao_moedas.png]**
*Opção de proporção para moedas*

---

### Dicas de Uso

> **Dica 1:** Use junto com a Cunhagem para um ciclo completo automatizado.

> **Dica 2:** Configure reserva de 10-20% para não esvaziar completamente as aldeias.

> **Dica 3:** Mantenha a distância máxima baixa (1-2 campos) para comerciantes rápidos.

---

## 12.3 Auto Enviar Recursos 🚚

### O Que Faz

Envia recursos automaticamente de uma aldeia para várias outras.

É o **oposto** do AutoPuxarRecursos:
- **AutoPuxar:** Muitas aldeias → Uma aldeia
- **Auto Enviar:** Uma aldeia → Muitas aldeias

**[Imagem: autoenviar_conceito.png]**
*Conceito do Auto Enviar*

---

### Quando Usar

- Distribuir recursos de uma aldeia produtora
- Enviar recursos para aldeias na fronteira
- Apoiar aldeias em construção

---

### Configurações

| Configuração | Descrição |
|--------------|-----------|
| **Aldeia Origem** | Aldeia que envia |
| **Aldeias Destino** | Grupo ou lista de aldeias |
| **Quantidade** | Quanto enviar para cada |
| **Intervalo** | Tempo entre envios |

**[Imagem: painel_autoenviar.png]**
*Painel do Auto Enviar*

---

## 12.4 Auto Pacotes 💥

### O Que Faz

Coleta automaticamente:
- Pacotes de recursos
- Baús de itens
- Recompensas de eventos
- Bônus diários

**[Imagem: autopacotes_conceito.png]**
*Conceito do Auto Pacotes*

---

### Configurações

| Configuração | Descrição |
|--------------|-----------|
| **Aldeia Base** | Aldeia que recebe os recursos |
| **Intervalo** | Tempo entre verificações |

**[Imagem: painel_autopacotes.png]**
*Painel do Auto Pacotes*

---

### Dicas

> **Dica:** Configure a aldeia base como sua principal aldeia de cunhagem para maximizar recursos.

> **Dica:** Intervalos curtos (5-10 min) garantem que você não perca pacotes temporários.

---

## 12.5 Auto Pesquisa 🔬

### O Que Faz

Pesquisa tecnologias automaticamente no Ferreiro.

**[Imagem: autopesquisa_conceito.png]**
*Conceito do Auto Pesquisa*

---

### Configurações

1. Selecione as **pesquisas desejadas** em ordem de prioridade
2. Associe às **aldeias ou grupos**
3. Defina o **intervalo** de verificação

**[Imagem: painel_autopesquisa.png]**
*Painel do Auto Pesquisa*

---

### Pesquisas Disponíveis

| Pesquisa | Afeta |
|----------|-------|
| Ataque (Infantaria) | Lanceiros, Espadachins, Bárbaros |
| Defesa (Infantaria) | Lanceiros, Espadachins |
| Ataque (Cavalaria) | Cavalarias |
| Defesa (Cavalaria) | Cavalarias |
| Arqueiros | Arqueiros, Arq. Cavalo |

---

### Dicas

> **Dica:** Priorize pesquisas para as unidades que você mais usa.

> **Dica:** Aldeias ofensivas devem pesquisar ataque. Defensivas devem pesquisar defesa.

---

## 12.6 Upar Paladino 🏇

### O Que Faz

Treina automaticamente seu paladino em aldeias onde ele está disponível.

**[Imagem: uparpala_conceito.png]**
*Conceito do Upar Paladino*

---

### Como Funciona

1. O script verifica onde o paladino está
2. Se a aldeia tem a Estátua e recursos
3. Inicia o treinamento automaticamente
4. Repete quando o treinamento termina

---

### Configurações

| Configuração | Descrição |
|--------------|-----------|
| **Aldeias** | Onde treinar o paladino |
| **Intervalo** | Tempo entre verificações |

**[Imagem: painel_uparpala.png]**
*Painel do Upar Paladino*

---

### Dicas

> **Dica:** Treine o paladino em aldeias seguras (longe da fronteira).

> **Dica:** O paladino precisa estar na aldeia para ser treinado.

---

## 12.7 Combinando Scripts Auxiliares

Os scripts auxiliares funcionam melhor quando combinados:

### Exemplo: Ciclo Completo de Cunhagem

```
┌─────────────────────────────────────────┐
│  1. AutoFarm coleta recursos            │
│              ↓                          │
│  2. AutoPuxarRecursos concentra         │
│     recursos na aldeia de cunhagem      │
│              ↓                          │
│  3. Cunhagem (BG) produz moedas         │
│              ↓                          │
│  4. Auto Pacotes coleta bônus           │
│              ↓                          │
│  5. Recursos extras vão para cunhagem   │
└─────────────────────────────────────────┘
```

**[Imagem: ciclo_completo.png]**
*Ciclo completo de automação*

---

### Exemplo: Crescimento de Aldeias

```
┌─────────────────────────────────────────┐
│  1. Auto Enviar distribui recursos      │
│     para aldeias novas                  │
│              ↓                          │
│  2. AutoConstrução constrói prédios     │
│              ↓                          │
│  3. AutoRecrutamento recruta tropas     │
│              ↓                          │
│  4. Auto Pesquisa melhora tropas        │
└─────────────────────────────────────────┘
```

---

## 12.8 Resumo dos Scripts Auxiliares

| Script | Função Principal | Frequência Recomendada |
|--------|------------------|------------------------|
| AutoPuxarRecursos | Concentrar recursos | 30-60 min |
| Auto Enviar | Distribuir recursos | 60-120 min |
| Auto Pacotes | Coletar bônus | 5-15 min |
| Auto Pesquisa | Pesquisar tecnologias | 30-60 min |
| Upar Paladino | Treinar paladino | 15-30 min |

---

### Resumo do Capítulo

| ✅ | Tarefa |
|----|--------|
| ✅ | Para que serve o AutoPuxarRecursos |
| ✅ | Para que serve o Auto Enviar |
| ✅ | Para que serve o Auto Pacotes |
| ✅ | Para que serve o Auto Pesquisa |
| ✅ | Para que serve o Upar Paladino |
| ✅ | Como combinar scripts para máxima eficiência |

---

[→ Próximo Capítulo: Configurações Avançadas](./13_CONFIGURACOES_AVANCADAS.md)

[← Capítulo Anterior: Agendador](./11_AGENDADOR.md) | [← Voltar ao Índice](./00_INDICE.md)
