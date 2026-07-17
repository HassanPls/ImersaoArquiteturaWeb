# Alura Album - Copa do Mundo Tech

O **Alura Album - Copa do Mundo Tech** é um álbum de figurinhas digital, interativo e imersivo, desenvolvido como parte da **Imersão Arquitetura Web** da **Alura**. O projeto presta uma homenagem às mentes brilhantes e tecnologias revolucionárias que moldaram e continuam moldando o mundo da tecnologia, divididas em categorias como Inteligência Artificial, Linguagens de Programação, Sistemas Operacionais e Personalidades Dev do Brasil.

---

## 🎯 Objetivo do Projeto

O objetivo principal do projeto é construir uma aplicação frontend altamente interativa e de estética premium, capaz de simular a experiência física de folhear um álbum de figurinhas real, integrada de forma dinâmica a um backend em FastAPI para carregar e preencher as figurinhas de maneira programática.

---

## ⚙️ Funcionalidades Principais

*   **Efeito Leaflet Tridimensional (Page Flip):** Transição realista ao virar páginas, permitindo arrastar os cantos das páginas ou usar navegação por botões/teclado.
*   **Síntese de Som em Tempo Real (Web Audio API):** Gera dinamicamente um efeito sonoro de papel sendo folheado (usando ruído branco filtrado com varredura de frequência) ao virar de página.
*   **Carregamento Dinâmico via API:** Integração assíncrona com API REST para buscar as imagens das figurinhas (`/figurinhas`) e preencher os slots corretos baseado nos IDs correspondentes.
*   **Controle de Áudio:** Opção de habilitar/desabilitar som com feedback visual no botão de controle.
*   **Design Premium & Futurista:** Estilo visual inspirado em interfaces modernas, com temática escura, gradientes suaves, tipografia expressiva e efeitos de brilho (glow) e glitch.

---

## 📂 Estrutura e Funcionalidade dos Arquivos

O projeto no frontend é composto por três arquivos principais:

### 1. 📄 [index.html](file:///c:/Users/plmvf/OneDrive/Documentos/Github/ImersaoArquiteturaWeb/index.html)
*   **Função:** Estruturação semântica de todo o conteúdo do álbum.
*   **Detalhes:**
    *   Contém a marcação de todas as páginas (da Capa até a Contracapa), dividindo as categorias de figurinhas.
    *   Define os slots individuais (`.sticker-slot`) com números identificadores (`#01`, `#02`, etc.) que serão preenchidos dinamicamente pela API.
    *   Importa fontes externas do **Google Fonts** (`Inter` e `Outfit`) para a identidade visual.
    *   Carrega a biblioteca **St.PageFlip** via CDN e a lógica do frontend em [app.js](file:///c:/Users/plmvf/OneDrive/Documentos/Github/ImersaoArquiteturaWeb/app.js).

### 2. 🎨 [style.css](file:///c:/Users/plmvf/OneDrive/Documentos/Github/ImersaoArquiteturaWeb/style.css)
*   **Função:** Estilização, layout responsivo e design visual da aplicação.
*   **Detalhes:**
    *   Usa variáveis CSS (`:root`) para gerenciar a paleta de cores tecnológica (tons de azul espacial, neon e preto profundo).
    *   Cria efeitos de profundidade com sombras realistas de dobra de página (`drawShadow`) e gradiente radial no plano de fundo do body.
    *   Estiliza os slots das figurinhas, efeitos holográficos nas figurinhas especiais, e animação de glitch no título principal.
    *   Posiciona e estiliza os botões de navegação lateral (anterior/próxima) e o botão flutuante de mutar/desmutar.

### 3. ⚡ [app.js](file:///c:/Users/plmvf/OneDrive/Documentos/Github/ImersaoArquiteturaWeb/app.js)
*   **Função:** Lógica de comportamento, interatividade e integração de dados.
*   **Detalhes:**
    *   **Consumo da API:** A função `preencherFigurinhas()` consome a API backend (`http://localhost:8000/figurinhas`) para baixar as informações das figurinhas e renderizar as imagens correspondentes nos slots correspondentes do HTML. Caso a API não esteja acessível, a aplicação exibe um aviso amigável no console.
    *   **Inicialização do PageFlip:** Configura os limites de escala da biblioteca de dobra de página para garantir responsividade no mobile e no desktop.
    *   **Controles de Navegação:** Gerencia os cliques nos botões de seta física, gestos de arrastar com toque/mouse e eventos de teclado (setas esquerda/direita).
    *   **Síntese Sonora (Web Audio API):** A função `playPaperTurnSound()` cria dinamicamente o som de folheada utilizando osciladores, filtros passa-faixa/passa-baixa e envelopes de áudio sem depender de arquivos de áudio externos estáticos.

---

## 🚀 Como Executar o Projeto

1.  **Visualizar apenas o Frontend (Modo Estático):**
    *   Abra o arquivo [index.html](file:///c:/Users/plmvf/OneDrive/Documentos/Github/ImersaoArquiteturaWeb/index.html) diretamente em qualquer navegador, ou use uma extensão de servidor local como o *Live Server* do VS Code.
    *   *Nota: Nesse modo, os slots do álbum ficarão cinzas com a numeração original, servindo como placeholders das figurinhas até que a API esteja online.*

2.  **Visualizar Integrado com o Backend:**
    *   Certifique-se de ter o backend da API configurado e em execução.
    *   Inicie o servidor de desenvolvimento do backend (por padrão na porta `8000`) utilizando:
        ```bash
        uvicorn main:app --reload
        ```
    *   Abra o frontend. A função `preencherFigurinhas()` carregará as imagens automaticamente a partir do servidor FastAPI local.
