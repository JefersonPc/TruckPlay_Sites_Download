# 📜 TruckPlay Desktop — Arquivos de Licença e Documentação do Instalador (v2.6.0)

> **Diretório Oficial de Documentação para o Instalador Inno Setup**  
> Desenvolvido por **JefersonPc** | Versão Atual: **2.6.0**

Este diretório contém os arquivos de texto (`.txt`) oficiais utilizados pelo assistente de compilação do **Inno Setup** para gerar o instalador executável oficial (`TruckPlay-Setup.exe`).

---

## 📂 Arquivos Disponíveis e Mapeamento no Inno Setup

| Arquivo | Campo no Inno Setup Wizard | Diretiva no Script `.iss` | Função no Instalador |
| :--- | :--- | :--- | :--- |
| **[`LICENSE.txt`](./LICENSE.txt)** | **License file** | `LicenseFile=licenses\LICENSE.txt` | Contrato de Licença de Usuário Final (EULA). Apresenta os termos legais de uso, isenção da SCS Software (ETS2/ATS), política de privacidade e regras dos planos. O usuário deve aceitar para prosseguir com a instalação. |
| **[`BEFORE_INSTALL.txt`](./BEFORE_INSTALL.txt)** | **Information file shown before installation** | `InfoBeforeFile=licenses\BEFORE_INSTALL.txt` | Guia pré-instalação exibido antes da escolha da pasta. Explica o que é o TruckPlay, Central CarPlay a 60 FPS, Copiloto AI em 49 idiomas, rádios ao vivo, como funcionam os planos e os requisitos mínimos de sistema. |
| **[`AFTER_INSTALL.txt`](./AFTER_INSTALL.txt)** | **Information file shown after installation** | `InfoAfterFile=licenses\AFTER_INSTALL.txt` | Guia pós-instalação exibido ao concluir os arquivos. Ensina o primeiro início, o novo carregamento independente de 7 etapas, login Google seguro (Desktop Auth Bridge), tecla de atalho (`Home`) para abrir no caminhão e links do Discord. |

---

## 🎯 Resumo das Modalidades de Planos

O ecossistema TruckPlay conta com 3 modalidades oficiais de acesso:

1. **TruckPlay Free (7 Dias de Degustação):**
   * Período de teste completo de 7 dias corridos liberado automaticamente ao criar a conta no aplicativo ou no site oficial.
   * Acesso irrestrito a todos os recursos de CarPlay, Copiloto AI e rádios online.
2. **TruckPlay Apoiador (Ciclo de 5 Dias por R$ 5,00 via PIX):**
   * Contribuição voluntária da comunidade para arcar com servidores de IA e tráfego de rádio.
   * Renovação manual facilitada de 5 em 5 dias via PIX no site oficial com aprovação imediata.
   * Concede Selo de Apoiador Oficial no aplicativo e cargo VIP exclusivo no servidor do Discord.
3. **Planos Comerciais & Chaves de Licença (Keys):**
   * Licenças estendidas ou definitivas adquiridas na Loja Oficial.
   * Ativação instantânea através de código de chave (Key) na aba "Contas" do aplicativo desktop com sincronização em nuvem pelo Firebase Firestore.

---

## ⚙️ Exemplo de Configuração no Script Inno Setup (`.iss`)

Se você estiver editando o script de instalação manualmente no Inno Setup Compiler, declare os arquivos na seção `[Setup]`:

```iss
[Setup]
AppName=TruckPlay Desktop
AppVersion=2.6.0
AppPublisher=JefersonPc
DefaultDirName={autopf}\TruckPlay
DefaultGroupName=TruckPlay
OutputDir=dist
OutputBaseFilename=TruckPlay-Setup

; === Documentação Oficial do Instalador ===
LicenseFile=licenses\LICENSE.txt
InfoBeforeFile=licenses\BEFORE_INSTALL.txt
InfoAfterFile=licenses\AFTER_INSTALL.txt
```

---

## 🚀 Novidades da Versão 2.6.0

* **Tela de Carregamento Independente em 7 Etapas:** Janela moderna separada da janela principal que valida arquivos, saves do ETS2/ATS, mapas 3D e contas antes de liberar a interface.
* **Desktop Auth Bridge:** Login seguro com Google abrindo diretamente no navegador padrão do usuário, sem digitação de senhas no app.
* **Injeção Automática de Plugins DLL:** Reconhecimento automático dos diretórios do jogo da Steam e instalação na pasta `bin\win_x64\plugins`.
* **Central CarPlay 60 FPS:** Visual realista inspirado em sistemas automotivos modernos com controle via tecla de atalho personalizável (`Home`).

---

**© 2026 TruckPlay. Todos os direitos reservados. Desenvolvido por JefersonPc.**
