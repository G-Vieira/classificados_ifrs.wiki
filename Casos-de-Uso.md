## ### Casos de uso CRUD usuário

****Cadastrar usuário
Fluxo principal
- Usuário deve fazer login no sistema e possuir um perfil de moderador/administrador.
- Usuário deve acessar a página inicial e clicar no ícone “cadastrar usuário”.
- O sistema irá direcionar o cliente para página de cadastro.
- Na página de cadastro o moderador irá inserir os dados do novo usuário.
- O sistema validará os dados e salvará o novo usuário no banco de dados.
- Uma mensagem será emitida dizendo que a operação foi concluída com sucesso.

****Fluxos alternativo.
- Caso o cliente esqueça um campo, o sistema não permitirá que o novo usuário seja salvo.
- Caso um campo exija um determinado formato de dados e os dados inseridos não forem de acordo, o sistema não permitirá que o usuário permaneça dos dados.

****Deletar usuário
Fluxo principal
-  Usuário deve fazer login no sistema e possuir um perfil de moderador/administrador.
- Usuário deve acessar a página inicial e clicar no ícone “deletar usuário”.
- O sistema irá direcionar o usuário para página que possui todos os usuários cadastrados.
- Para realizar a exclusão, o moderador deverá clicar no ícone “deletar” ao lado do usuário desejado.
-Uma mensagem aparecerá na tela dizendo que o usuário foi deletado com sucesso.
Fluxo alternativo
- Usuário deve fazer login no sistema e possuir um perfil de moderador/administrador.
- Usuário deve acessar a página inicial e clicar no ícone “deletar usuário”.
- Caso o usuário deseje deletar um outro usuário com um nível maior que o seu, uma mensagem será mostrada dizendo que não é possível a exclusão do usuário desejado.

****Alterar usuário
Fluxo principal
-  Usuário deve fazer login no sistema e possuir um perfil de moderador/administrador. 
- Usuário deve acessar a página inicial e clicar no ícone “alterar usuário”.
- O moderador deverá selecionar o usuário que deseja modificar.
-Após os dados serem alterados, o moderador deverá clicar no botão “submeter”.
-Uma mensagem será mostrada dizendo que os dados foram alterados com sucesso.

Fluxo alternativo
- Usuário deve fazer login no sistema e possuir um perfil de moderador/administrador. 
- Usuário deve acessar a página inicial e clicar no ícone “alterar usuário”.
- O moderador deverá selecionar o usuário que deseja modificar.
- Após os dados serem alterados, se um campo ficar em branco e o moderador clicar em submeter, uma mensagem será mostradas dizendo que os campos em branco devem ser preenchidos.

- Usuário deve fazer login no sistema e possuir um perfil de moderador/administrador. 
- Usuário deve acessar a página inicial e clicar no ícone “alterar usuário”.
- O moderador deverá selecionar o usuário que deseja modificar.
-Caso o usuário selecionado possua um nível maior que o do moderador que está tentando realizar a modificação, uma mensagem será mostrada dizendo que não é possível modificar os dados do usuário pois o seu nível é menor que o do usuário selecionado.


					
## Casos de uso registro de cliente

****Registro de cliente
Fluxo principal
- Cliente deverá acessar a página principal dos classificados e clicar em registrar-se.
- A página de registro abrirá com os campos de nome, endereço, telefone, email e senha.
- Os campos deverão ser preenchidos e após isso o usuário deverá clicar no botão “submeter”.
- Uma mensagem será mostrada dizendo que o usuário foi cadastrado com sucesso.

Fluxo alternativo
- Após preenchido o formulário, caso algum campo não tenha sido preenchido, o usuário receberá uma mensagem que deverá preencher todos os campos quando clicar no botão “submeter”.
- Cliente receberá uma mensagem de alerta caso possua um usuário com o mesmo nome já cadastrado, após clicar no botão “submeter”.



## Casos de uso CRUD anúncios
****Cadastrar  anúncios
Fluxo principal
- O usuário deve efetuar o login no sistema e clicar no ícone “meus anúncios”.
- O usuário deverá clicar no ícone “cadastrar anúncio”.
- O sistema irá direcionar o usuário para uma página que contém os campos do anúncio que deverão ser todos preenchidos.
- Após preencher os dados, o usuário deverá clicar no ícone “submeter anúncio”.
- O sistema mostrará uma mensagem dizendo que o anúncio foi cadastrado com sucesso.

Fluxo alternativo
- O usuário deve efetuar o login no sistema e clicar no ícone meus anúncios.
- O usuário deverá clicar no ícone “cadastrar anúncio”.
- O sistema irá direcionar o usuário para uma página que contém os campos do anúncio que deverão ser todos preenchidos.
- O sistema irá direcionar o usuário para uma página que contém os campos do anúncio que deverão ser todos preenchidos.
- Caso algum campo não tenha sido preenchido e o usuário clicar no ícone “submeter”, o sistema mostrará uma mensagem dizendo que todos os itens devem ser preenchidos e não permitirá que o usuário avance.

****Deletar anúncio
Fluxo principal
- O usuário deve efetuar o login no sistema e clicar no ícone meus anúncios.
- O usuário deverá clicar no ícone “deletar anúncio”.
- Uma lista com todos os anúncios será mostrado.
- O usuário deverá clicar no ícone “deletar” ao lado do anúncio.
- O sistema mostrará uma mensagem dizendo que o anúncio foi deletado com sucesso.

****Alterar anúncio
Fluxo principal
- O usuário deve efetuar o login no sistema e clicar no ícone “meus anúncios”.
- O usuário deverá clicar no ícone “alterar anúncio”.
-  Uma lista com todos anúncios será mostrada.
- Para alterar um dos anúncios, o usuário deverá clicar no anúncio desejado.
- Quando acessado, o anúncio mostrará todos seus campos para que sejam alterados conforme a vontade do usuário.
- O usuário realizará as alterações desejadas.
- O usuário deverá clicar no ícone “alterar” para que as alterações sejam salvas.
- Uma mensagem aparecerá na tela dizendo que a mensagem foi cadastrada com sucesso.

Fluxo alternativo
- O usuário deve efetuar o login no sistema e clicar no ícone “meus anúncios”.
- O usuário deverá clicar no ícone “alterar anúncio”.
-  Uma lista com todos anúncios será mostrada.
- Para alterar um dos anúncios, o usuário deverá clicar no anúncio desejado.
- Quando acessado, o anúncio mostrará todos seus campos para que sejam alterados conforme a vontade do usuário.
- Se um campo de preenchimento obrigatório ficar em branco e o usuário clicar no ícone “submeter”, uma mensagem será mostrada dizendo que o campo deve ser preenchido.

## Casos de Uso CRUD Categorias

O usuário administrador irá se logar no sistema.
Ele entrará na pagina de administração do sistema e na pagina de categorias.
Ele verá as categorias.

****Criação de categorias
Ele poderá adicionar uma nova categoria, clicando em “Nova”
Ele preencherá os dados
O sistema irá validar os dados e irá criar ou rejeitar a categoria
Caso a categoria seja rejeita, o sistema mostrará o porquê.

****Alterar Categoria
O administrador irá escolher uma categoria, e clicar nela.
Uma página se abrirá com os campos preenchidos com as informações atuais.
O administrador irá alterar as informações que deseja e irá clicar em salvar.
O sistema validará as informações e irá gravar ou rejeitar as alterações
Caso as alterações sejam rejeitadas, o sistema mostrará o porquê.

****Deletar Categoria
O administrador irá escolher a categoria
Ele irá escolher a opção deletar categoria.
O sistema irá mover os produtos daquela categoria para uma categoria temporária.
O sistema irá então deletar a categoria.

## Casos de uso CRUD de Comentários

O usuário irá logar no sistema.
O usuário irá escolher um produto
O usuário poderá ver todos os comentários daquele produto
O usuário irá escolher se deseja adicionar um novo comentário ou responder à um comentário.
Em ambas opções, uma caixa de texto irá se abrir para o usuário digitar seu comentário.
O usuário irá clicar no botão enviar para cadastrar o comentário ou em cancelar para cancelar o comentário.
Se o comentário não estiver em branco, o sistema irá gravá-lo, senão o sistema irá informar ao usuário que o comentário está em branco.

## Casos de uso Lista de Favoritos

O usuário irá se logar no sistema.
O usuário irá se dirigir para a página de categorias
O usuário irá clicar no botão com símbolo de estrela da lado da categoria que deseja favoritar. O símbolo ficará iluminado.
O usuário irá clicar no botão iluminado de estrela, caso deseje desfavoritar aquela categoria.
Quando o usuário estiver na página de categorias, ele poderá clicar no botão com o símbolo de uma estrela para favoritar aquela categoria.


## Casos de uso Vitrine baseada em desejos

Fluxo principal
-Quando o usuário estiver logado, a página inicial do sistema irá buscar as suas categorias de produtos favoritas, e mostrar os produtos dessas categorias na página.
Fluxo alternativo
Caso o usuário não tenha uma lista de favoritos, ou não exista nenhum produto desta categoria no sistema, então será mostrado produtos aleatórios.


## Sistema de Busca

Fluxo principal
O usuário deverá efetuar login na página principal.
O usuário deverá digitar o item que deseja procurar na barra de busca ou seleciona a categoria do item que está procurando.
O sistema realizará a busca pelo nome ou pela categoria do produto.
Conforme o refinamento da busca os anúncios serão mostrados na tela.


Fluxo alternativo
O usuário deverá efetuar login na página principal.
O usuário deverá digitar o item que deseja procurar na barra de busca ou seleciona a categoria do item que está procurando.
Caso o item buscado não estiver cadastrado, o sistema mostrará uma mensagem dizendo que o item não está cadastrado.

## Prazo de validade de anúncios
Fluxo principal
Após a criação do anuncio no sistema uma data de expiração será gerada caso o item não seja negociado neste intervalo de tempo para que o anúncio seja deletado do sistema.
O usuário será informado por meio de e-mail caso a data expire.
Fluxo alternativo
Caso o anúncio seja negociado ou retirado do sistema este caso de uso não se aplica.

## Casos de comparar produtos

Fluxo principal
- O usuário deverá efetuar o login na página principal.
- O usuário será direcionado para a sua página pessoal.
- O usuário deverá clicar no ícone “comparar produtos”.
- O sistema mostrará a tela para comparar produtos.
- Os produtos que serão comparados devem ser selecionados pelo usuário.
- A página mostrará os campos dos produtos comparados.

Fluxo alternativo
- O usuário deverá efetuar o login na página principal.
- O usuário será direcionado para a sua página pessoal.
- O usuário deverá clicar no ícone “comparar produtos”.
- O sistema mostrará a tela para comparar produtos.
- Os produtos que serão comparados devem ser selecionados pelo usuário.
- Caso os produtos não possuam a mesma categoria, o sistema mostrará uma mensagem dizendo que os produtos comparados devem possuir a mesma categoria.
