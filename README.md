# Minha Carteira

## Uso local
Extraia o ZIP inteiro. Abra index.html em um navegador moderno. Para armazenamento mais confiável e testar PWA, use um servidor local: na pasta, execute `python -m http.server 8000` e abra http://localhost:8000. A importação requer navegador com suporte a DecompressionStream (deflate-raw), como Chrome/Edge recentes.

## Dados
Importe seu Investimentos.xlsx (abas FII_Cadastro e FII_Movimentacoes). A importação substitui os registros locais após confirmação. Clique em fatias/legendas para filtrar a tabela, ou use Limpar filtros. O gráfico esquerdo detalha ativos; o direito agrupa classes. Os três modos mostram cadastro, rendimentos e compras/vendas. Clique numa linha para expandir o histórico. Use Gerenciar dados para criar, editar ou excluir registros. Exportar Excel gera um arquivo com as mesmas colunas e duas abas, em formato simples (valores, sem reproduzir estilos/validações/fórmulas originais). As porcentagens são frações decimais no arquivo exportado. Guarde backups. Não há sincronização automática.

O custo da posição usa compras registradas e custo médio nas vendas; saldo e total aplicado informados em rendimentos são exibidos separadamente, sem estimar compras faltantes. Não há cotação atual nem retorno total de mercado. Corrija datas inválidas e tickers sem cadastro pelo gerenciador ou Excel. Valores com data inválida ainda são incluídos quando o cálculo não depende da ordem; rendimentos sem data não entram no agrupamento mensal. Vendas com histórico insuficiente ficam sem custo calculável. A classe FIAGRO permanece separada, como na planilha. Categorias sem compras não têm fatias. Não publique o Excel preenchido.

## GitHub Pages / PWA
Crie um repositório público exclusivo. Envie os arquivos desta pasta (index.html na raiz). Em Settings > Pages, selecione Deploy from a branch, main e / (root). Acesse o link HTTPS gerado. No Chrome/Edge, use a opção Instalar aplicativo; no iOS Safari, Compartilhar > Adicionar à Tela de Início. O service worker armazena os arquivos do aplicativo para uso offline após o primeiro acesso online bem-sucedido. Dados ficam no IndexedDB do navegador, independentes em cada dispositivo. Para atualizar o código, altere também a versão do CACHE em sw.js. O armazenamento não é criptografado pelo app.
