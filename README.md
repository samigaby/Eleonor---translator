# Eleonor - Translator

> Um bot de tradução para Discord, criado para quebrar a barreira do idioma em comunidades multilíngues.

## 👁️ Demonstração Visual

**Demonstração: Configurando os Canais (`/link`)**
*(O usuário utiliza o comando `/link` para iniciar um assistente de configuração. O processo é feito em etapas: 1. Selecionar o canal de origem; 2. Definir o idioma principal desse canal; 3. Atribuir o canal a um "cluster" (grupo) de tradução.)*
![Demonstração do comando /link](assets/teste-linkar-canal.gif)


**Demonstração: Tradução em Tempo Real**
*(Quando configurado, o usuário digita uma mensagem e ela é traduzida instantaneamente para os idiomas configurados nos canais sincronizados, garantindo comunicação fluida entre todos.)*
![Demonstração da tradução em tempo real](assets/teste-bot.gif)



## 🎯 O Problema

Eu e meus amigos jogamos muitos jogos online, especialmente um RPG onde temos contato com pessoas de várias nacionalidades (falantes de inglês, português e espanhol). Nosso contato não se restringe apenas ao jogo, então criamos um servidor no Discord para nossa comunidade.

Rapidamente, a barreira do idioma se tornou um problema. Como fazer com que todos conseguissem se entender nos chats de texto sem prejudicar a fluidez da conversa?

## ✨ A Solução

Tive a ideia de criar meu próprio bot de tradução. As soluções existentes eram, muitas vezes, pagas (e caras) ou tinham funcionalidades complicadas de usar.

Ao desenvolver e manter um bot próprio, nossa comunidade pôde economizar e ter um bot customizado exatamente com as funcionalidades que precisávamos, tornando a comunicação simples e acessível para todos.

---

## 🚀 Funcionalidades Principais

O foco principal do bot é a **Tradução em Tempo Real** entre canais, postagens (threads) e clusters configurados. Para gerenciar essa funcionalidade, o bot utiliza os seguintes comandos:

* **Tradução em Tempo Real:** (Esta é a funcionalidade principal) Uma vez que os canais são "linkados", o usuário digita uma mensagem em seu idioma, e ela é enviada já traduzida para todos os outros canais sincronizados no "cluster".
* **`/link`**: Adiciona um canal ou postagem (thread) a um cluster de tradução.
* **`/unlink`**: Remove um canal ou postagem (thread) de um cluster de tradução.
* **`/viewlinks`**: Mostra todos os clusters e canais configurados neste servidor.

## 🛠️ Tecnologias Utilizadas

* **Linguagem:** Python
* **Biblioteca:** discord.py
* **API de Tradução:** Google Translate APIl
* **Banco de Dados:** JSON (para armazenar configurações de canais e preferências de idioma)
* **Hospedagem:** Square Cloud

## 🟢 Status do Projeto

**Ativo e Hospedado:** Este bot está online e rodando 24/7 na plataforma [Square Cloud](https://squarecloud.app/).

---

## 🔒 Nota sobre o Código-Fonte

Como este é um bot privado e proprietário, seu código-fonte não é público e é mantido em um repositório privado separado.

Este repositório serve como uma vitrine (showcase) para demonstrar as funcionalidades do projeto, as tecnologias utilizadas e o problema que ele resolve.