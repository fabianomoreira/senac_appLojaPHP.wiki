Para implementação do carrinho de compras trabalhamos com PHP para todo o código de controle. Todas as <B>operações</B> estão
implementadas na seção PHP da página.

Também temos código PHP implementado na área de HTML. Esse código é responsável pela interação com o banco de dados
além, é claro, de ser a parte responsável por exibir os dados na página.

Para o carrinho o trabalho com variáveis de sessão é essencial. Através delas vamos receber o id do produto que deve ser
adicionado no carrinho, além da <b>operação</b> que deve ser executada.

Antes de detalhar mais o mecanismo de funcionamento do carrinho quero mostrar a vocês um desenho sobre como funciona o
fluxo de navegação entre as páginas envolvidas nesse processo.

![Fluxo de Navegação](https://github.com/fabianomoreira/appPHP_SENAC_loja/blob/master/docs/images/carrinho_001.png)

Agora, vou mostrar o código, passo a passo...

![](https://github.com/fabianomoreira/appPHP_SENAC_loja/blob/master/docs/images/carrinho_002.png)

A tag php marca o início do código php... A primeira coisa a fazer é verificar se existe uma sessão inicializada, caso não exista é
utilizada a função session_start() para inicializar uma sessão. Lembrem-se, só pode existir uma session_start por página.

![](https://github.com/fabianomoreira/appPHP_SENAC_loja/blob/master/docs/images/carrinho_003.png)

Verifica se existe um carrinho criado na sessão, ou seja, se já existe uma variável carrinho criada. Se não existir, uma variável de
sessão carrinho é criada, sendo inicializada como um array.

![](https://github.com/fabianomoreira/appPHP_SENAC_loja/blob/master/docs/images/carrinho_004.png)

Verifica se a variável acao foi passada por parâmetro.

![](https://github.com/fabianomoreira/appPHP_SENAC_loja/blob/master/docs/images/carrinho_005.png)

Esse é o código para a ação add (incluir um produto no carrinho). É criada uma variável id ($id) e nela é colocada o valor passado
por parâmetro ($_GET(‘id’)). É utilizada a função intval, que converte uma string para inteiro.
Em seguida é verificado se existe na varíavel carrinho (que é um array) o id recebido em $id. Se não existir é adicionado 1 a esse
elemento pois significa que é a primeira vez que o produto está sendo adicionado no carrinho.
Se já existir um elemento com o id recebido, então é somado mais 1 a esse elemento.

![](https://github.com/fabianomoreira/appPHP_SENAC_loja/blob/master/docs/images/carrinho_006.png)

O código para remover um item do carrinho é inicialmente parecido com o anterior. Perceba que é criada também a variável id
($id) para receber o id do produto que deve ser removido do carrinho. Caso exista o elemento passado no array carrinho, é
utilizada a função unset (remove um item).

![](https://github.com/fabianomoreira/appPHP_SENAC_loja/blob/master/docs/images/carrinho_007.png)

Finalmente chegamos a última ação do carrinho, a atualização do mesmo. Novamente primeiro é verificada a ação recebida, que
no caso da atualização é up. Veja que é verificado se uma variável produto é do tipo array. A variável produto foi passada via post
porque ela vem de um formulário (criado mais abaixo na parte html da página). Essa variável é um array contendo todos os
produtos que tiveram a sua quantidade alterada no formulário do carrinho. É feito um loop for para percorrer esse array de
produtos atualizados e as quantidades são alteradas na variável de sessão carrinho (que é quem representa nosso carrinho de
compras. A variável produto é um array temporário apenas para guardar as alterações que podem ser feitas na quantidade de um produto que já estava incluído no carrinho). Caso a quantidade passada seja vazia ou menor do que zero, o produto é removido
da variável carrinho.

![](https://github.com/fabianomoreira/appPHP_SENAC_loja/blob/master/docs/images/carrinho_008.png)

Aqui temos o ínicio do código html. A parte mais importante desse código é o valor da action do formulário, vejam que a action
faz uma requisição para a página carrinho.php com os parâmetros pagina e acao. Como se trata de um formulário, todos os
campos input deste formulário serão também passados nessa requisição.

![](https://github.com/fabianomoreira/appPHP_SENAC_loja/blob/master/docs/images/carrinho_009.png)

O código php acima faz a montagem da tabela que exibe o conteúdo do carrinho de compras. Primeiro é verificada a quantidade
de itens no carrinho. Se o mesmo estiver vazio é criada uma linha (<tr>) e uma coluna (<td>) e colocada uma mensagem indicando
que o carrinho está vazio.
Caso contrário é feito um loop para percorrer a variável carrinho. A cada iteração do loop for é feita uma consulta na tabela
produto com base no id corrente. ($sql = "SELECT * FROM produto WHERE id_produto='$id'";)
Após a execução da consulta são carregadas variáveis com os dados do produto (título e preço). Com base no preço recuperado
do banco é calculado o subtotal, multiplicando com o valor da qtd, que está guardada na variável carrinho.
Em seguida é criada uma linha (<tr>) com os dados do produto.
O ponto de atenção aqui é para a última coluna desta linha, ela tem um link para a própria página de carrinho onde é passada a
ação del, que quando for lida pelo código do ínicio da página fará a remoção do produto selecionado da variável carrinho.
Quando todos os produtos são lidos, o loop encerra e é criada uma última linha contendo o valor total.


![](https://github.com/fabianomoreira/appPHP_SENAC_loja/blob/master/docs/images/carrinho_010.png)

Fechando o código, temos o fim da tabela e a inclusão de um botão que aciona o formulário fazendo o submit.