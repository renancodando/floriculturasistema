# Casa em Flor | RNCWEB

Frontend independente de uma loja de floricultura e central de gestão. HTML, CSS e JavaScript nativos, sem dependências externas.

## Executar

Sirva a raiz com um servidor HTTP estático, por exemplo `python -m http.server 8080`, e abra `http://localhost:8080`. Em Vercel, selecione Other e a raiz como diretório de saída, sem comando de build.

## Rotas

- `#loja`: catálogo com compra direta, busca, categorias, ordenação e sacola.
- `#checkout`: dados da entrega, retirada, horário, cartão de mensagem, frete e seleção de pagamento demonstrativo.
- `#acompanhar`: acompanhamento por código e histórico de etapas.
- `#gestao`: pedidos, produtos, clientes, resumo financeiro e configurações.

## Teste demonstrativo

Use somente informações fictícias. Adicione produtos, finalize o pedido, abra a gestão em outra aba, ative o som e altere as etapas. A consulta de pedidos é atualizada nas abas da mesma origem pelo evento storage. O botão de impressão abre a caixa de impressão do navegador.

## Limites e integração futura

LocalStorage é usado somente para demonstração. Não é um banco de dados compartilhado ou seguro. O painel está aberto e não possui autenticação. Não há pagamentos reais, geração de QR Code Pix, envio de mensagens, compartilhamento de pedidos entre dispositivos, upload de fotos nem impressão silenciosa. As imagens são ilustrações SVG locais. Para produção, implementar backend com validação de valores/estoque, banco de dados, autenticação e autorização, links de acompanhamento com tokens seguros, integração financeira e agente local de impressão. Não use dados reais neste demonstrativo.

Desenvolvido por RNCWEB.
