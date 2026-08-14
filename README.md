# Table Extractor — Extensão Chrome para exportar tabelas para Excel

Uma extensão leve para Google Chrome (e navegadores baseados em Chromium) que detecta tabelas exibidas na página e permite exportá-las localmente em formato Excel (.xlsx) ou copiar para a área de transferência (CSV/TSV) pronto para colar no Excel.

Resumo

Table Extractor facilita a extração de dados de tabelas HTML diretamente do navegador, sem depender de serviços externos. Ideal para quem precisa exportar relatórios, tabelas de dashboards ou listas de dados em páginas web.

Principais recursos

- Detecção automática de tabelas HTML presentes na página ativa.
- Exportação para arquivo Excel (.xlsx) usando SheetJS (processamento 100% local).
- Opção de copiar tabelas para a área de transferência em formatos compatíveis com Excel (CSV/TSV).
- Interface simples: selecione a tabela desejada no popup e exporte com um clique.
- Nenhum dado é enviado a servidores externos — todo o processamento ocorre localmente no navegador.

Instalação (Modo Desenvolvedor)

1. Clone o repositório:

   git clone https://github.com/lagethomas/table-extractor.git

2. Abra o Chrome (ou navegador baseado em Chromium) e acesse chrome://extensions/.
3. Ative o "Modo do desenvolvedor" (Developer mode).
4. Clique em "Carregar sem compactação" (Load unpacked) e selecione a pasta do repositório.

Uso

1. Navegue até a página que contém a tabela que deseja exportar.
2. Abra o ícone da extensão na barra do navegador.
3. Selecione a tabela desejada na lista exibida.
4. Clique em "Exportar para Excel" ou "Copiar".

Compatibilidade e limitações

- Funciona com tabelas HTML tradicionais. Pode não detectar tabelas que são renderizadas inteiramente por Canvas ou imagens.
- Em aplicações SPA (React, Vue, Angular), tabelas dinâmicas podem exigir recarregamento/injeção adicional para serem detectadas corretamente.

Estrutura do repositório

- manifest.json — configuração da extensão (Manifest V3)
- popup.html, popup.js — interface e lógica da extensão
- background.js — service worker para abrir/janela e gerenciamento (se aplicável)
- scripts/xlsx.full.min.js — biblioteca SheetJS para gerar arquivos .xlsx localmente
- css/ — estilos do popup
- icons/ — ícones da extensão

Contribuições

Contribuições são bem-vindas! Abra uma issue para reportar bugs ou sugerir melhorias, ou envie um pull request com correções/recursos.

Contato

Desenvolvido por Thomas Marcelino (lagethomas)
- Email: lage.thomas@gmail.com

Sugestões de título e descrição para o repositório (Configurações do GitHub)

- Título sugerido: Table Extractor — Extensão Chrome para exportar tabelas para Excel
- Descrição (curta): Extensão Chrome para detectar tabelas em páginas e exportá-las diretamente para Excel (.xlsx) ou copiar para a área de transferência.

Sugestões de tags (topics) para melhorar visibilidade

- chrome-extension
- table-extractor
- excel
- csv
- clipboard
- data-extraction
- web-scraping
- javascript
- productivity

Como adicionar essas tags (pela interface do GitHub)

1. Na página do repositório, clique no nome do repositório para ir à página principal.
2. Abaixo do título do repositório há uma área "About" (Sobre) com "Add topics" ou um ícone de lápis; clique nela.
3. Digite as tags separadas e pressione Enter para cada uma.

O que eu fiz

- Atualizei o arquivo README.md com uma descrição mais clara, instruções de uso e sugestões de tags/título.

Próximo passo (opcional)

- Posso também abrir um pull request com melhorias no código, adicionar exemplos de uso, ou tentar atualizar as topics via API se você autorizar credenciais/um token com permissões adequadas.
