<div align="center">

# 🚛 TruckPlay Desktop — Documentação & Licenças do Instalador
### *A mais completa Central Multimídia CarPlay e Copiloto AI para Euro Truck Simulator 2 e American Truck Simulator*

[![Version](https://img.shields.io/badge/Versão-2.6.2-00d2ff.svg?style=for-the-badge&logo=tauri&logoColor=white)]()
[![Platform Nosso Site](https://img.shields.io/badge/Plataforma-Windows_10_%7C_11_(64--bit)-0078d7.svg?style=for-the-badge&logo=windows&logoColor=white)](https://truck-play-sites.vercel.app/)
[![Simulator Euro Truck Simulator 2](https://img.shields.io/badge/Simuladores-ETS2_%26_ATS-ff6b00.svg?style=for-the-badge&logo=steam&logoColor=white)](https://store.steampowered.com/app/227300/Euro_Truck_Simulator_2/)
[![Simulator American Truck Simulator](https://img.shields.io/badge/Simuladores-ETS2_%26_ATS-ff6b00.svg?style=for-the-badge&logo=steam&logoColor=white)](https://store.steampowered.com/app/270880/American_Truck_Simulator/)
[![Inno Setup](https://img.shields.io/badge/Inno_Setup-Pronto_p%2F_Build-2ea44f.svg?style=for-the-badge)](https://jrsoftware.org/isinfo.php)
[![License](https://img.shields.io/badge/Licença-EULA_Oficial-f59e0b.svg?style=for-the-badge)](./LICENSE.txt)

<p align="center">
  <a href="#-arquivos-de-documentação-do-inno-setup">Documentação</a> •
  <a href="#-resumo-dos-planos-e-acessos">Planos & Acessos</a> •
  <a href="#-configuração-no-inno-setup-iss">Configuração Inno Setup</a> •
  <a href="#-destaques-da-versão-260">Novidades v2.6.2</a> •
  <a href="#-suporte-e-comunidade">Comunidade</a>
</p>

---

</div>

## 📌 Visão Geral

Este diretório contém os arquivos de documentação oficiais exigidos pelo assistente de compilação do **Inno Setup** para empacotar o executável do instalador oficial (`TruckPlay-Setup.exe`).

Todos os arquivos foram redigidos com formatação compatível com caixas de texto de rolagem ANSI/UTF-8, apresentando termos de licença, apresentação do ecossistema e instruções pós-instalação para o motorista virtual.

> [!IMPORTANT]
> A partir da **Versão 2.6.2**, o TruckPlay inclui inicializador independente com **verificação em tempo real de 7 etapas**, injeção automatizada de DLLs de telemetria e login seguro via **Desktop Auth Bridge**.

---

## 📂 Arquivos de Documentação do Inno Setup

A tabela a seguir mapeia cada arquivo de texto para a etapa visual correspondente do assistente de instalação:

| Arquivo | Etapa no Wizard | Diretiva no Script `.iss` | Descrição & Finalidade |
| :--- | :--- | :--- | :--- |
| [`LICENSE.txt`](./LICENSE.txt) | **License file** | `LicenseFile=licenses\LICENSE.txt` | **Contrato de Licença de Usuário Final (EULA).** Contém termos legais, isenção da SCS Software, política de privacidade, regras de proteção de dados e diretrizes de uso do app. |
| [`BEFORE_INSTALL.txt`](./BEFORE_INSTALL.txt) | **Information file shown before installation** | `InfoBeforeFile=licenses\BEFORE_INSTALL.txt` | **Guia Pré-Instalação.** Apresentado antes da seleção da pasta de destino. Explica o ecossistema, CarPlay 60 FPS, Copiloto AI, como obter os planos e requisitos de sistema. |
| [`AFTER_INSTALL.txt`](./AFTER_INSTALL.txt) | **Information file shown after installation** | `InfoAfterFile=licenses\AFTER_INSTALL.txt` | **Guia Pós-Instalação.** Apresentado após a extração dos binários. Ensina o primeiro início, login com Google pelo navegador, tecla de atalho (`Home`) no jogo e suporte Discord. |

---

## 💎 Resumo dos Planos e Acessos

O aplicativo opera conectado em tempo real com a nuvem do **Firebase Firestore**, permitindo três níveis de acesso claros e transparentes:

```mermaid
flowchart LR
    A[Motorista] --> B{Conta Google}
    B -->|Novo Usuário| C[🟢 TruckPlay Free<br><b>7 Dias Grátis</b>]
    B -->|Pra Quem Quer Comprar| D[💎 TruckPlay Premium<br><b>R$ 15,00 / Mensal No (PIX)</b>]
    B -->|Pra Quem Quer Comprar| D[💎 TruckPlay Lifetime<br><b>R$ 35,00 / Vitalício No (PIX)</b>]
    B -->|Pra Quem Quer Ser Apoiador No Youtube| D[💎 TruckPlay YouTube<br><b>R$ Candidatura gratuita · Avaliação manual de 1 mês (participação mediante solicitação e aprovação administrativa com renovação a cada mês sob nova avaliação). / 1 mês</b>]
    B -->|Pra Quem Quer Comprar| D[💎 TruckPlay Apoiador<br><b>R$ 5,00 / 5 Dias No (PIX) 5 dias (aquisição via PIX no site com renovação manual de 5 em 5 dias). Atualizado nos serviços de pagamento, aprovação de faturas, modal da loja e tela de apoio do aplicativo.</b>]
    B -->|Pra Quem Quer Ser Booster No Discord| D[💎 TruckPlay Booster<br><b>Enquanto impulsionar o servidor · Verificação contínua automática (bot + site)</b>]
```

### 1. 🟢 TruckPlay Free — 7 Dias de Degustação
* **Duração:** 7 dias corridos a partir do primeiro login.
* **Ativação:** 100% automática ao conectar sua Conta email/senha ou conta Google no app ou site.
* **Recursos:** Acesso livre à Central CarPlay a 60 FPS, Copiloto AI por voz em 49 idiomas e rádios ao vivo.
* **Sem Pegadinhas:** Não requer cartão de crédito nem fidelidade.

### 2. 💎 TruckPlay Apoiador — Ciclo de 5 Dias (R$ 5,00 via PIX)
* **Duração:** 5 dias por ciclo, com renovação manual simplificada.
* **Finalidade:** Contribuição voluntária da comunidade para custear servidores de IA neural e streams de áudio.
* **Vantagens:** Selo Oficial de Apoiador no perfil, cargo exclusivo no Discord e suporte comunitário prioritário.

### 3. 🔑 Licenças Comerciais & Chaves (Keys)
* **Duração:** Planos mensais ou vitalícios adquiridos na Loja Oficial.
* **Ativação:** Inserção da chave na aba "Contas" do aplicativo com validação instantânea em nuvem.

---

## ⚙️ Configuração no Inno Setup (`.iss`)

Para compilar o instalador utilizando o script `.iss`, adicione as diretivas na seção `[Setup]`:

```iss
[Setup]
AppName=TruckPlay Desktop
AppVersion=2.6.2
AppPublisher=JefersonPc
AppPublisherURL=https://truck-play-sites.vercel.app/
DefaultDirName={autopf}\TruckPlay
DefaultGroupName=TruckPlay
OutputDir=dist
OutputBaseFilename=TruckPlay-Setup
SetupIconFile=..\ui\public\favicon.ico
Compression=lzma2/ultra64
SolidCompression=yes

; === Documentação Oficial do Instalador ===
LicenseFile=licenses\LICENSE.txt
InfoBeforeFile=licenses\BEFORE_INSTALL.txt
InfoAfterFile=licenses\AFTER_INSTALL.txt
```

<details>
<summary><b>🔍 Clique aqui para ver como preencher via assistente gráfico (Wizard)</b></summary>
<br>

1. Abra o **Inno Setup Script Wizard**.
2. Prossiga até a tela **Application Documentation**.
3. No campo **License file**, selecione:
   ```text
   C:\Users\jefer\Downloads\TruckPlay-main\licenses\LICENSE.txt
   ```
4. No campo **Information file shown before installation**, selecione:
   ```text
   C:\Users\jefer\Downloads\TruckPlay-main\licenses\BEFORE_INSTALL.txt
   ```
5. No campo **Information file shown after installation**, selecione:
   ```text
   C:\Users\jefer\Downloads\TruckPlay-main\licenses\AFTER_INSTALL.txt
   ```
6. Conclua o assistente e clique em **Compile** (F9).
</details>

---

## 🚀 Destaques da Versão 2.6.2

> [!TIP]
> A versão 2.6.2 foi desenvolvida com foco total em estabilidade, elegância visual e facilidade de instalação.

* 🖥️ **Tela de Inicialização Independente em 7 Etapas:** Janela sem bordas antigas (`780x430`), que valida arquivos, saves, mapas 3D e contas antes de liberar a interface principal.
* 🔐 **Desktop Auth Bridge:** Login seguro com Google abrindo no navegador padrão do motorista, transmitindo token seguro sem expor senhas.
* 🔌 **Injeção Inteligente de DLL:** Auto-detecção de diretórios da Steam e instalação na pasta `bin\win_x64\plugins` do ETS2 e ATS.
* 🎙️ **Copiloto TruckPlay AI Neural:** Voz natural ultra-realista que orienta você nas curvas, postos de combustível e limites de velocidade.
* 📻 **Rádios Online ao Vivo:** Rádios brasileiras e internacionais tocando direto no painel com controle de volume.

---

## 👥 Suporte e Comunidade

<div align="center">

[![Discord](https://img.shields.io/badge/Discord-Comunidade_Oficial-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/exsFjPrkYr)
[![Website](https://img.shields.io/badge/Portal_Web-truck--play--sites.vercel.app-00d2ff?style=for-the-badge&logo=googlechrome&logoColor=white)](https://truck-play-sites.vercel.app/)

**Desenvolvido com dedicação por [JefersonPc](https://github.com/JefersonPc) & Comunidade TruckPlay**  
*Euro Truck Simulator 2 e American Truck Simulator são marcas registradas da SCS Software s.r.o.*

</div>
