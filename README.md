# Projeto: Arquitetura de NLP para Automação Residencial (Azure AI-900)

Este projeto apresenta a modelagem conceitual de um sistema de IA Conversacional para Smart Homes, baseado nos conceitos do Azure AI Language Studio (serviço de Conversational Language Understanding - CLU).

A estrutura foi desenvolvida com foco na lógica de Processamento de Linguagem Natural (NLP) aplicada à nuvem Microsoft Azure.

## 📐 Modelagem do Sistema

### 1. Intenções (Intents)
Representam o que o usuário deseja que aconteça no ambiente residencial.
* **Controlar_Iluminacao**: Comandos relacionados a acender, apagar ou regular luzes.
* **Controlar_Climatizacao**: Comandos relacionados a temperatura, ar-condicionado e aquecedores.
* **Seguranca_Casa**: Comandos sobre trancas, alarmes, portões e câmeras.

### 2. Entidades (Entities)
São os objetos e variáveis específicos dentro da frase que sofrerão a ação.
* **Dispositivo**: `lâmpada`, `ar-condicionado`, `aquecedor`, `porta`, `alarme`, `luzes`, `portão`, `câmeras`.
* **Local**: `sala`, `quarto`, `cozinha`, `quintal`, `garagem`, `casa toda`.
* **Acao**: `ligar`, `desligar`, `trancar`, `abrir`, `aumente`, `desative`, `verificar`, `apagar`.

### 3. Matriz de Enunciados de Treino (Utterances)
Exemplos de frases que o usuário diria para treinar a Inteligência Artificial a reconhecer as intenções corretamente e extrair as entidades:

| Frase do Usuário (Utterance) | Intenção Alvo | Entidades Extraídas |
| :--- | :--- | :--- |
| "Ligue o ar-condicionado do quarto" | Controlar_Climatizacao | Dispositivo: ar-condicionado / Local: quarto / Ação: ligue |
| "Está muito escuro na sala" | Controlar_Iluminacao | Local: sala (A IA interpreta o contexto para acender a luz) |
| "Tranque a porta da frente" | Seguranca_Casa | Dispositivo: porta / Ação: tranque |
| "Desative o alarme do quintal" | Seguranca_Casa | Dispositivo: alarme / Local: quintal / Ação: desative |
| "Aumente a temperatura do aquecedor" | Controlar_Climatizacao | Dispositivo: aquecedor / Ação: aumente |
| "Desligue todas as luzes da cozinha" | Controlar_Iluminacao | Dispositivo: luzes / Local: cozinha / Ação: desligue |
| "Sinal de emergência, tranque tudo!" | Seguranca_Casa | Local: casa toda (A IA ativa o bloqueio geral por contexto de perigo) |
| "Abra o portão da garagem por favor" | Seguranca_Casa | Dispositivo: portão / Local: garagem / Ação: abra |
| "Apague a lâmpada do corredor" | Controlar_Iluminacao | Dispositivo: lâmpada / Local: corredor / Ação: apagar |
| "Estou com muito frio aqui na sala" | Controlar_Climatizacao | Local: sala (A IA interpreta o contexto para ligar ou aumentar o aquecedor) |
| "Mostre as imagens das câmeras do quintal" | Seguranca_Casa | Dispositivo: câmeras / Local: quintal / Ação: mostre (visualizar) |
| "Vou sair, desligue a casa toda" | Controlar_Iluminacao | Local: casa toda / Ação: desligue (A IA apaga todas as luzes ativas) |

---
*Projeto conceitual desenvolvido como portfólio de estudos do curso Azure AI Fundamentals (AI-900) via Fundação Bradesco.*
