# Alura Album - Copa do Mundo Tech

O Alura Album - Copa do Mundo Tech é um álbum de figurinhas digital, interativo e imersivo, desenvolvido durante a Imersão Arquitetura Web da Alura. A proposta do projeto é unir uma experiência visual premium de leitura de álbum com uma API em FastAPI para carregar as figurinhas de forma dinâmica.

## 🎯 Objetivo do projeto

Criar uma aplicação web com a sensação de folhear um álbum físico, combinando:

- uma interface visual sofisticada e futurista;
- interações de navegação realistas;
- integração com um backend para servir imagens e dados das figurinhas;
- uma experiência imersiva para o usuário.

---

## ✨ Funcionalidades

### FrontEnd

- Álbum interativo com efeito de página virando, inspirado em um livro físico.
- Navegação por botões laterais, teclado e gestos de arraste em dispositivos touchscreen.
- Controle de áudio para ligar ou desligar o som de virada de página.
- Carregamento assíncrono das figurinhas a partir da API backend.
- Preenchimento automático dos slots do álbum com imagens e nomes correspondentes.
- Interface visual com tema escuro, gradientes, brilho, glitch e acabamento premium.
- Layout responsivo e adaptado para diferentes tamanhos de tela.
- Páginas com cobertura, contracapa e categorias temáticas das figurinhas.

### BackEnd

- API REST construída com FastAPI.
- Endpoint para listar todas as figurinhas disponíveis em JSON.
- Endpoint para servir a imagem de uma figurinha específica por ID.
- Organização dos dados das figurinhas por categoria e identificação numérica.
- Suporte a requisições CORS para permitir integração com o frontend.
- Entrega das imagens a partir de arquivos salvos localmente na pasta de figurinhas.

---

## 🧰 Bibliotecas e tecnologias utilizadas

### FrontEnd

- HTML5 para estrutura da interface.
- CSS3 para estilização, animações e layout visual.
- JavaScript para lógica de interação e consumo da API.
- Page Flip / St.PageFlip para o efeito de virar páginas.
- Fetch API para comunicação com o backend.
- Web Audio API para geração do som de folhear páginas.
- Google Fonts: Inter e Outfit.

### BackEnd

- Python 3.
- FastAPI para criação da API REST.
- Uvicorn para execução do servidor local.
- Starlette/CORSMiddleware para suporte a CORS.
- Módulos nativos do Python: os e glob.

---

## 📁 Estrutura do projeto

- [FrontEnd/index.html](FrontEnd/index.html) — estrutura do álbum e das páginas.
- [FrontEnd/style.css](FrontEnd/style.css) — estilo visual, layout e animações.
- [FrontEnd/app.js](FrontEnd/app.js) — comportamento interativo, navegação e integração com a API.
- [BackEnd/main.py](BackEnd/main.py) — API FastAPI com os endpoints e lógica de arquivos.
- [BackEnd/figurinhas](BackEnd/figurinhas) — imagens das figurinhas usadas pelo backend.

---

## ▶️ Como executar

### 1. Backend

Entre na pasta do backend e instale as dependências:

```bash
cd BackEnd
pip install fastapi uvicorn
```

Em seguida, inicie o servidor:

```bash
uvicorn main:app --reload
```

O backend ficará disponível em:

- http://localhost:8000/figurinhas
- http://localhost:8000/figurinhas/{id}/imagem

### 2. FrontEnd

Abra o arquivo [FrontEnd/index.html](FrontEnd/index.html) em um navegador, ou use uma extensão como Live Server do VS Code.

Se o backend estiver rodando, as figurinhas serão carregadas automaticamente. Caso contrário, o álbum continuará visualmente funcional, mas as imagens aparecerão apenas como placeholders.

---

## 💡 Observações

- O projeto foi pensado como uma experiência de frontend altamente interativa, com backend simples e eficiente.
- O fluxo principal é: frontend exibe o álbum, consome a API e preenche os slots com as imagens correspondentes.
- O projeto é ideal para estudos de arquitetura web, integração frontend-backend e UI interativa.
