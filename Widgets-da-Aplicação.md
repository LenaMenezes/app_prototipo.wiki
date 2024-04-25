## Tela de Login 
1. MaterialApp: Configura funções específicas para aplicativos Flutter.
2. Scaffold: Fornece a estrutura visual básica da tela do aplicativo, como AppBar.
3. SafeArea: cria uma area de proteção para que seus "filhos" nao utrapassem
4. Center: Centralize seu os elementos na tela.
5. Colunas: Organize os elementos em colunas.
6. Container: Defina um container que pode conter outros widgets.
7. TextField: Exibe um campo de entrada de texto.
8. TextButton: Exibe um botão de texto que vai executar uma ação.
9. SizedBox: cria uma espaçamento entre os elementos.
10. Ícone: exibe o ícone do material design.
11. BoxDecoration: Defina a aparência do container com caixas decorativas, como cor de fundo e borda.
12. Explicao da logica do botao:

![image](https://github.com/LenaMenezes/app_prototipo/assets/127405481/5b6d8940-3997-4d73-82de-74c44eea47e7)


## Tela de Cadastro
1. Segue basicamente a mesma estrutura da tela de login, apenas duas coisas são adicionadas: primeiro, um novo TextField que receberá o nome do usuário; segundo, no TextButton, a ação, em vez de ser push, é utilizada a ação pop, que redireciona para a tela anterior.

## Tela Inicial e Tela de Detalhes
A tela inicial é definida pela classe TelaInicial, que é um widget StatelessWidget. Ela utiliza o widget MaterialApp para configurar a aplicação e define a tela inicial como a Bottombar, que é a barra inferior de navegação.

1. **barra Inferior de Navegação:**
A barra inferior de navegação é representada pela classe Bottombar, que é um widget StatefulWidget, ela utiliza o widget TabBar para exibir as abas de navegação, o TabBar contém duas abas representadas pelo widget Tab, uma para a página inicial e outra para os favoritos, cada aba é representada por um ícone correspondente.

2. **Gerenciamento das Abas:**
O gerenciamento das abas é feito pela classe BottomTabbarExampleState, que é o estado da Bottombar, ela utiliza o widget TabController para controlar as abas da barra de navegação, o TabController é inicializado com um comprimento de 2 (para as duas abas) e é sincronizado com as animações usando SingleTickerProviderStateMixin.

3. **Construção das Páginas:**
A construção das páginas é feita no método _buildTabPage, que recebe um índice como parâmetro e retorna o widget correspondente à página com base nesse índice, as páginas são construídas utilizando os widgets Inicial e Favoritos, que são as páginas inicial e de favoritos, respectivamente.

4. **Widget Inicial:**
A classe Inicial é um StatefulWidget que exibe todos os eventos disponíveis para o usuário em uma lista, cada evento é representado por uma imagem e seu nome, a construção da lista é feita no método _buildRowWithImages, que utiliza o widget GestureDetector para permitir que o usuário clique em um evento e seja redirecionado para os detalhes do evento.

5. **Widget de Favoritos:**
A classe Favoritos é um StatelessWidget que exibe uma lista de eventos marcados como favoritos pelo usuário. Atualmente, exibe apenas o texto "Favoritos", mas pode ser expandida para exibir uma lista dinâmica de eventos favoritos.(sera modificada em breve)

6. **Referencias:**
As referencias para a criacao dessa tela foi ultilizados: videos do you tube, um aplicativo chamado flutter catalog, a documentacao do flutter e varios foruns, a baixo tem os likes das referencias:
* FLutter Docs: https://docs.flutter.dev/
* Videos You Tube: "https://www.youtube.com/watch?v=lmArDnXxvtQ", "https://www.youtube.com/watch?v=AmsXazhGMQ0", "https://www.youtube.com/watch?v=tNwTpIt_SmM", "https://www.youtube.com/watch?v=Dh-cTQJgM-Q".
* Aplicativo Flutter Catalog: "https://play.google.com/store/apps/details?id=io.github.x_wei.flutter_catalog&hl=en_US"  

## Tela de Favoritos 
## Tela de Configurações de Usuario 