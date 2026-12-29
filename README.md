# mapa-mental-2027

Mapa mental de planejamento anual — site estático em um arquivo (HTML/CSS/JS), estilo janela de sistema de jogo: fundo escuro, painéis translúcidos e bordas ciano.

## Como funciona

- **Front-end:** apenas `index.html` (HTML/CSS/JS em um arquivo, sem bibliotecas externas), publicado via GitHub Pages a partir da branch `main`, raiz do repositório.
- **Dados exibidos:** somente dados de exemplo, editáveis no próprio código (objetivo, ramos, metas e indicadores).
- **Marcações e notas de revisão:** salvas apenas no navegador do visitante (`localStorage`), sem envio para servidor.

## Arquitetura e segurança

- **Código público, sem segredos:** este repositório é público e contém somente código de front-end. Nunca incluir aqui dados pessoais, senhas, chaves de API, tokens ou qualquer credencial — tudo que está no front-end é visível para qualquer pessoa.
- **Back-end (quando existir):** dados reais e pessoais só devem ficar atrás de login, em um back-end separado, com autenticação e autorização no servidor. O front-end nunca deve guardar segredos nem confiar em validações feitas só no navegador.
- **HTTPS:** o site é servido via HTTPS pelo GitHub Pages; qualquer futuro back-end/API também deve usar somente HTTPS.
- **Sem dados pessoais:** não publicar nomes de clientes, valores de carteira, documentos ou informações privadas neste repositório nem no site.
