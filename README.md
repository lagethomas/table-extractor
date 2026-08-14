![Table Extractor Icon](./icons/icon128.png)

# Table Extractor — Extensão Chrome para exportar tabelas para Excel

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![GitHub issues](https://img.shields.io/github/issues/lagethomas/table-extractor)](https://github.com/lagethomas/table-extractor/issues) [![Repo size](https://img.shields.io/github/repo-size/lagethomas/table-extractor)](https://github.com/lagethomas/table-extractor)

Uma extensão leve para Google Chrome (e navegadores baseados em Chromium) que detecta tabelas exibidas na página e permite exportá-las localmente em formato Excel (.xlsx) ou copiar para a área de transferência (CSV/TSV) pronto para colar no Excel.

Resumo

Table Extractor facilita a extração de dados de tabelas HTML diretamente do navegador, sem depender de serviços externos. Ideal para quem precisa exportar relatórios, tabelas de dashboards ou listas de dados em páginas web.

Demonstração rápida

- Abra samples/demo.html no navegador para testar um exemplo de tabela local.
- Instale a extensão em modo desenvolvedor e use-a em qualquer página com tabelas HTML.

Recursos principais

- Detecção automática de tabelas HTML presentes na página ativa.
- Exportação para arquivo Excel (.xlsx) usando SheetJS (processamento 100% local).
- Opção de copiar tabelas para a área de transferência em formatos compatíveis com Excel (CSV/TSV).
- Interface simples: selecione a tabela desejada no popup e exporte com um clique.
- Privacidade: nenhum dado é enviado a servidores externos — tudo roda no seu navegador.

Estrutura do repositório (hierarquia)

```
table-extractor/
├── README.md               # Documentação do projeto (este arquivo)
├── manifest.json           # Configuração da extensão (Manifest V3)
├── popup.html              # Interface do usuário (painel de controle da extensão)
├── css/
│   └── style.css           # Estilos do popup
├── icons/
│   └── icon128.png         # Ícones utilizados pela extensão (mostrado acima)
├── scripts/
│   ├── background.js       # Service worker em segundo plano
│   ├── popup.js            # Lógica de detecção e exportação de tabelas
│   └── xlsx.full.min.js    # SheetJS para conversão para XLSX
└── samples/
    └── demo.html           # Página de exemplo para testes locais
```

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

Exemplo de uso com JavaScript (API interna)

Se quiser ajustar o comportamento ou integrar em testes, consulte os scripts em scripts/ e teste com samples/demo.html.

Compatibilidade e limitações

- Funciona com tabelas HTML tradicionais. Pode não detectar tabelas que são renderizadas inteiramente por Canvas ou imagens.
- Em aplicações SPA (React, Vue, Angular), tabelas dinâmicas podem exigir recarregamento/injeção adicional para serem detectadas corretamente.

Contribuições

Contribuições são bem-vindas! Abra uma issue para reportar bugs ou sugerir melhorias, ou envie um pull request com correções/recursos.

Sugestões de tags (topics) para o GitHub

- chrome-extension
- table-extractor
- excel
- csv
- clipboard
- data-extraction
- web-scraping
- javascript
- productivity

Como adicionar as tags

1. Vá para a página do repositório no GitHub.
2. Clique no lápis (Edit) na área "About" e adicione os topics sugeridos.

Licença

Este projeto está licenciado sob a Licença MIT — veja o arquivo LICENSE para detalhes.

Autores

Desenvolvido por Thomas Marcelino (lagethomas) — Email: lage.thomas@gmail.com
