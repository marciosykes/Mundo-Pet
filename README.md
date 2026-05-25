# Mundo Pet - Agendamento Inteligente

O **Mundo Pet** é uma aplicação web completa projetada para gerir agendamentos de serviços de pet shop de forma simples e eficiente. Permite aos utilizadores escolherem o dia, visualizar os horários disponíveis (manhã, tarde e noite) e registar novos serviços (como banho e tosa) para os seus animais, bem como cancelar horários já marcados. O projeto simula a comunicação com uma API REST utilizando `json-server` para persistência local de dados.

## 🚀 Funcionalidades

* **Agendamento Dinâmico:** Seleção de datas e horários, filtrando horários que já passaram no dia atual ou que já foram reservados.
* **Comunicação com API (Mock):** Utilização do `json-server` para simular requisições HTTP (`GET`, `POST`, `DELETE`) e armazenar os agendamentos no ficheiro `server.json`.
* **Organização por Períodos:** A interface divide os agendamentos visualmente em turnos de atendimento (Manhã, Tarde e Noite).
* **Gestão Completa de Estado:** O sistema valida os campos, sabe que horas estão ocupadas e impede agendamentos em horários passados.
* **Remoção de Agendamentos:** Capacidade de cancelar um agendamento clicando no ícone de exclusão, atualizando imediatamente a interface e o banco de dados (API).
* **Bundle Moderno:** Projeto configurado com **Webpack**, garantindo otimização e estruturação modular moderna (separação rigorosa entre `modules`, `services` e configurações).

## 🛠️ Tecnologias Utilizadas

* **HTML5:** Semântica avançada e formulários estruturados.
* **CSS3:** Organização modular dos estilos (`global.css`, `main.css`, e módulos de `form`).
* **JavaScript (Moderno/ES6+):** * Utilização extensiva da **Fetch API** assíncrona (`async`/`await`) para comunicação com o backend falso.
  * Manipulação profunda do DOM, delegação de eventos e programação modular (separação de responsabilidades).
* **Bibliotecas e Ferramentas:**
  * `dayjs`: Para manipulação, formatação e comparação avançada de datas e horas de forma leve.
  * `json-server`: Para criar rapidamente uma API REST simulada a partir de um ficheiro JSON.
  * `Webpack`: Para compilar e empacotar todos os ficheiros JS e CSS num bundle (`dist`).

## 📁 Estrutura do Projeto

* `src/`: O coração da aplicação.
  * `assets/`: Ícones e imagens SVG (ícones de períodos, utilizador, pet, etc.).
  * `libs/`: Configurações de bibliotecas de terceiros (ex: `dayjs.js`).
  * `modules/`: Lógica dividida por secções da interface (regras do formulário, modal, lógica de listagem e carregamento da página).
  * `services/`: Responsável pelas requisições diretas à API (`api-config.js`, fetches, posts, deletes).
  * `styles/`: Arquivos CSS modulares.
  * `main.js`: Ponto de entrada central, agregando estilos e módulos.
* `server.json`: O banco de dados (mock).
* `webpack.config.js`: Regras e "loaders" para construção da pasta `/dist`.

## 💻 Como Executar o Projeto

**Pré-requisitos:** É necessário ter o **Node.js** instalado para descarregar as dependências e rodar o Webpack/Servidor.

1. Faça o clone deste repositório para a sua máquina local (ou aceda à pasta do projeto).
2. Abra o terminal na pasta raiz do projeto (`Mundo-Pet`) e instale as dependências:
   ```bash
   npm install
3. O projeto precisa de dois terminais rodando simultaneamente. No primeiro terminal, inicie o servidor da API (json-server):
     ```bash
   npm run server
4. Abra um segundo terminal e inicie o servidor do frontend via Webpack:
  ```bash
   npm run dev
5.O seu navegador abrirá automaticamente na morada http://localhost:8080.