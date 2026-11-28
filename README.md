🖥️ Monte Seu PC — Laboratório Interativo de Hardware

🚧 Status do Projeto: Em desenvolvimento ativo (MVP funcional publicado; novas peças, imagens reais e modos de desafio serão adicionados em breve).

Simulador visual e interativo de montagem de computadores no navegador, desenvolvido para ajudar iniciantes e entusiastas a compreenderem tanto a prática visual quanto a lógica técnica de como cada componente e cabo se conecta em uma placa-mãe.

🔗 Acesse a versão interativa no navegador: Clique aqui para abrir o simulador (substitua pelo seu link do GitHub Pages)

✨ Funcionalidades Principais

Interação Híbrida (Arrastar ou Clicar): Suporte completo para arrastar e soltar (Drag-and-Drop com mouse ou toque na tela) ou clicar para selecionar e encaixar.

Mecânicas Físicas Realistas:

Travinhas Articuladas nas Memórias RAM: Abertura e fechamento das travas laterais dos slots A1, A2, B1 e B2, com detecção automática de configuração Dual Channel.

Alavanca de Retenção da CPU: Abertura da moldura metálica do socket LGA1700 e alinhamento do triângulo guia antes do travamento.

Validação de Compatibilidade Real: Bloqueio educativo ao tentar encaixar peças incompatíveis (como processadores AM4 em placa LGA1700 ou memórias DDR3 em slots DDR4), explicando o motivo físico.

Guia Didático com Analogias + Modo Avançado: Explicações acessíveis sobre a função de cada peça e como encaixá-la sem danos, com painel recolhível de especificações técnicas.

Diagnóstico de Inicialização (POST): Teste final ao clicar em Ligar Computador, verificando energia (ATX 24P, EPS, PCIe), refrigeração (CPU_FAN), armazenamento (NVMe M.2) e painel frontal (F_PANEL).

🚀 Como Executar Localmente

Por ser uma aplicação web estática autocontida, não requer instalação de dependências ou servidor:

Baixe ou clone este repositório.

Abra o arquivo index.html diretamente em qualquer navegador moderno (Chrome, Edge, Firefox, Safari).

🛠️ Tecnologias Utilizadas

HTML5 & SVG Interativo: Ilustração vetorial da placa-mãe, trilhas, capacitores, dissipadores e miniaturas dos componentes.

Tailwind CSS: Estilização responsiva e interface escura inspirada em bancadas técnicas.

JavaScript (Vanilla ES6+): Gerenciamento de estado da bancada, física de arrasto universal (Pointer Events) e regras de validação de hardware.

📌 Próximos Passos (Roadmap)

[ ] Substituir/complementar miniaturas com imagens reais recortadas dos componentes e conectores.

[ ] Expandir catálogo com mais opções de placas-mãe (ATX, mATX, Mini-ITX), fontes e refrigeração líquida (Water Cooler).

[ ] Adicionar Modo Desafio / Falhas (diagnosticar um PC pré-montado que não dá vídeo).

[ ] Incluir cálculo de consumo energético em Watts (TDP) em tempo real.
