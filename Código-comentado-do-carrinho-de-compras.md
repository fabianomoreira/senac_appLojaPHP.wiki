Para implementação do carrinho de compras trabalhamos com PHP para todo o código de controle. Todas as <p style="color:red;"><B>operações</B></p> estão
implementadas na seção PHP da página.

Também temos código PHP implementado na área de HTML. Esse código é responsável pela interação com o banco de dados
além, é claro, de ser a parte responsável por exibir os dados na página.

Para o carrinho o trabalho com variáveis de sessão é essencial. Através delas vamos receber o id do produto que deve ser
adicionado no carrinho, além da <b>operação</b> que deve ser executada.

Antes de detalhar mais o mecanismo de funcionamento do carrinho quero mostrar a vocês um desenho sobre como funciona o
fluxo de navegação entre as páginas envolvidas nesse processo.

![Fluxo de Navegação](https://github.com/fabianomoreira/appPHP_SENAC_loja/blob/master/docs/images/carrinho_001.png)