# Capítulo 1: Primeiros Passos

[← Voltar ao Índice](./00_INDICE.md)

---

## Neste Capítulo Você Vai Aprender:

- O que é necessário para usar o MarquesScripts
- Como instalar a extensão Tampermonkey
- Como instalar o loader do MarquesScripts
- Como verificar se tudo está funcionando

---

## 1.1 O Que Você Precisa Ter

Antes de começar a instalação, certifique-se de que você tem tudo o que precisa:

### Requisitos Obrigatórios

| Item | Descrição | Como Verificar |
|------|-----------|----------------|
| **Navegador Compatível** | Google Chrome, Mozilla Firefox ou Microsoft Edge | Você já está usando um agora! |
| **Conta no Tribal Wars** | Uma conta ativa no Tribal Wars Brasil | Você consegue fazer login no jogo? |
| **Licença do MarquesScripts** | Código de acesso fornecido após a compra | Você recebeu por WhatsApp ou e-mail |

### Requisitos Recomendados

| Item | Por Que É Importante |
|------|----------------------|
| **Computador (não celular)** | O script funciona melhor em computadores |
| **Conexão estável de internet** | Evita erros e desconexões |
| **Navegador atualizado** | Garante compatibilidade com todas as funções |

> **Dica:** Recomendamos usar o Google Chrome, pois é o navegador onde o MarquesScripts foi mais testado.

---

## 1.2 Instalando o Tampermonkey

O **Tampermonkey** é uma extensão de navegador que permite executar scripts personalizados em sites. É através dele que o MarquesScripts funciona.

### Passo a Passo para Google Chrome

**Passo 1:** Abra a Chrome Web Store

Clique no link abaixo ou copie e cole no seu navegador:
```
https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo
```

**[Imagem: tampermonkey_chrome_store.png]**
*Página do Tampermonkey na Chrome Web Store*

---

**Passo 2:** Clique no botão "Usar no Chrome"

Você verá um botão azul no canto superior direito da página.

**[Imagem: botao_usar_no_chrome.png]**
*Localização do botão "Usar no Chrome"*

---

**Passo 3:** Confirme a instalação

Uma janela aparecerá pedindo confirmação. Clique em **"Adicionar extensão"**.

**[Imagem: confirmar_instalacao.png]**
*Janela de confirmação da instalação*

---

**Passo 4:** Verifique se foi instalado

Após a instalação, você verá um ícone preto com dois quadrados brancos na barra de extensões do Chrome (geralmente no canto superior direito).

**[Imagem: icone_tampermonkey.png]**
*Ícone do Tampermonkey na barra de extensões*

> **Não encontra o ícone?** Clique no ícone de quebra-cabeça (🧩) na barra do Chrome para ver todas as extensões instaladas.

---

### Passo a Passo para Mozilla Firefox

**Passo 1:** Abra a página de Add-ons do Firefox

Clique no link abaixo:
```
https://addons.mozilla.org/pt-BR/firefox/addon/tampermonkey/
```

**Passo 2:** Clique em "Adicionar ao Firefox"

**Passo 3:** Confirme clicando em "Adicionar"

**Passo 4:** Verifique o ícone na barra de ferramentas

---

### Passo a Passo para Microsoft Edge

**Passo 1:** Abra a Microsoft Edge Add-ons

Clique no link abaixo:
```
https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd
```

**Passo 2:** Clique em "Obter"

**Passo 3:** Confirme a instalação

**Passo 4:** Verifique o ícone na barra de ferramentas

---

## 1.3 Instalando o Loader do MarquesScripts

Agora que o Tampermonkey está instalado, vamos adicionar o MarquesScripts.

### O Que É o Loader?

O **Loader** é um pequeno script que carrega automaticamente o MarquesScripts quando você acessa o Tribal Wars. Pense nele como uma "ponte" que conecta o Tampermonkey ao sistema completo do MarquesScripts.

---

### Passo a Passo da Instalação

**Passo 1:** Clique no ícone do Tampermonkey

Localize o ícone do Tampermonkey na barra do navegador e clique nele.

**[Imagem: clicar_icone_tampermonkey.png]**
*Clicando no ícone do Tampermonkey*

---

**Passo 2:** Selecione "Criar novo script..."

No menu que aparecer, clique na opção **"Criar novo script..."** (ou "Create a new script..." se estiver em inglês).

**[Imagem: menu_tampermonkey.png]**
*Menu do Tampermonkey com a opção destacada*

---

**Passo 3:** Apague o conteúdo padrão

O Tampermonkey abrirá uma nova aba com um editor de código. Haverá um texto padrão que começa com `// ==UserScript==`.

**Selecione tudo** (Ctrl + A) e **apague** (Delete ou Backspace).

**[Imagem: editor_vazio.png]**
*Editor do Tampermonkey após apagar o conteúdo padrão*

---

**Passo 4:** Cole o código do Loader

Você recebeu o código do loader quando adquiriu sua licença. Ele foi enviado por WhatsApp ou e-mail.

1. Copie todo o código do loader (Ctrl + C)
2. Cole no editor do Tampermonkey (Ctrl + V)

**[Imagem: editor_com_codigo.png]**
*Editor do Tampermonkey com o código do loader colado*

> **Atenção:** Cole o código COMPLETO. Não altere nenhuma parte do código, pois isso pode fazer o script parar de funcionar.

---

**Passo 5:** Salve o script

Pressione **Ctrl + S** no teclado ou clique no ícone de disquete para salvar.

**[Imagem: salvar_script.png]**
*Salvando o script no Tampermonkey*

Você verá uma mensagem confirmando que o script foi salvo.

---

**Passo 6:** Feche a aba do editor

Você pode fechar a aba do editor do Tampermonkey. O script já está instalado e ativo.

---

## 1.4 Verificando a Instalação

Agora vamos verificar se tudo foi instalado corretamente.

### Passo a Passo da Verificação

**Passo 1:** Abra o Tribal Wars Brasil

Acesse o site do Tribal Wars e faça login na sua conta:
```
https://www.tribalwars.com.br/
```

---

**Passo 2:** Entre em um mundo

Selecione um dos mundos onde você tem conta e clique para entrar.

---

**Passo 3:** Aguarde o carregamento

Quando a página do jogo carregar completamente, aguarde alguns segundos (geralmente 3 a 5 segundos).

---

**Passo 4:** Procure pelo ícone do MarquesScripts

Se tudo estiver funcionando, você verá um **ícone de engrenagem (⚙️)** no lado esquerdo da tela do jogo.

**[Imagem: icone_engine_no_jogo.png]**
*Ícone da Engine do MarquesScripts no jogo*

> **Parabéns!** Se você está vendo o ícone, a instalação foi um sucesso! 🎉

---

### O Que Fazer Se Não Aparecer o Ícone?

Se após 10 segundos o ícone não aparecer, siga estas verificações:

**Verificação 1: O Tampermonkey está ativo?**

1. Clique no ícone do Tampermonkey
2. Verifique se o interruptor está verde (ativado)

**[Imagem: tampermonkey_ativo.png]**
*Tampermonkey ativado*

---

**Verificação 2: O script do loader está habilitado?**

1. Clique no ícone do Tampermonkey
2. Clique em "Painel de Controle" (ou "Dashboard")
3. Procure pelo script do MarquesScripts na lista
4. Verifique se o botão ao lado está verde (ativo)

**[Imagem: script_ativo_painel.png]**
*Script ativo no painel de controle do Tampermonkey*

---

**Verificação 3: Você está no site correto?**

O MarquesScripts só funciona em:
- `https://www.tribalwars.com.br/*`
- `https://*.tribalwars.com.br/*`

Certifique-se de que você está no Tribal Wars Brasil, não em outra versão do jogo.

---

**Verificação 4: Limpe o cache do navegador**

1. Pressione **Ctrl + Shift + Delete**
2. Selecione "Imagens e arquivos em cache"
3. Clique em "Limpar dados"
4. Recarregue a página do jogo (F5)

---

**Ainda não funciona?**

Se após todas as verificações o script ainda não aparecer, entre em contato com o suporte:
- **WhatsApp:** +55 (51) 99482-3267

Tenha em mãos:
- Seu ID de jogador
- Qual navegador você está usando
- Print da tela mostrando o problema

---

## 1.5 Sua Licença

O MarquesScripts valida sua licença automaticamente quando você acessa o jogo.

### Como a Licença Funciona

1. Quando você entra no jogo, o loader se conecta ao servidor do MarquesScripts
2. O servidor verifica se seu ID de jogador tem uma licença válida
3. Se a licença for válida, todos os scripts são carregados
4. Se a licença for inválida ou expirada, você verá uma mensagem de erro

### Mensagens de Licença

| Mensagem | Significado | O Que Fazer |
|----------|-------------|-------------|
| *(Nenhuma mensagem, scripts carregam)* | Licença válida | Aproveite! |
| "Licença inválida ou erro no servidor" | Licença não reconhecida | Contate o suporte |
| "Licença expirada!" | Prazo da licença terminou | Renove sua licença |

---

## 1.6 Próximos Passos

Agora que você tem o MarquesScripts instalado, está pronto para começar a usar!

**Recomendamos que você leia o próximo capítulo** para conhecer a interface do script antes de começar a configurar qualquer função.

---

### Resumo do Capítulo

Neste capítulo você aprendeu:

| ✅ | Tarefa |
|----|--------|
| ✅ | Quais são os requisitos para usar o MarquesScripts |
| ✅ | Como instalar o Tampermonkey |
| ✅ | Como instalar o loader do MarquesScripts |
| ✅ | Como verificar se a instalação foi bem-sucedida |
| ✅ | Como funciona o sistema de licenças |

---

[→ Próximo Capítulo: Conhecendo a Interface](./02_INTERFACE.md)

[← Voltar ao Índice](./00_INDICE.md)
