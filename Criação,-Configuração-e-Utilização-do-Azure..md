### Considerações Iniciais

Será levado em consideração que uma API foi desenvolvida nos princípios da tecnologia ASP.NET Core Web API em conjunto com Entity Framework, SQL Server e um aplicativo Xamarin.Forms com PCL, além de que o desenvolvedor já possua uma conta no Microsoft Azure.

### Primeiros Passos

Primeiramente, é preciso criar o serviço que irá hospedar a API e logo então, ir ao ambiente de desenvolvimento (Visual Studio) e subir a aplicação. Para criar o serviço, acesse o Portal do Azure e efetue seu login. A Figura 28 ilustra os primeiros passos para a criação do serviço de “Web App”.
  
**Figura 28 - Primeiros passos para criação do Web App.**  
![Figura 28 - Primeiros passos para criação do Web App.](https://github.com/viavn/diagramastcc/blob/master/imgs/Figura_28.jpg)  
**Fonte: Elaborado pelo autor.**  
  
A Figura 29 ilustra como configurar este serviço para ser criado corretamente.  

**Figura 29 - Criando o Aplicativo Web.**  
![Figura 29 - Criando o Aplicativo Web.](https://github.com/viavn/diagramastcc/blob/master/imgs/Figura_29.jpg)  
**Fonte: Elaborado pelo autor.**  

Aguarde um momento para que o aplicativo seja implantado. Após implantado ele abrirá a tela de configurações, caso não aconteça isso, acesse o serviço que acabou de ser criado.  

Antes de publicar a API, vamos criar e configurar o banco de dados. Lembrando que o nome do banco de dados deverá ser igual ao que já está criado pelo Entity FrameWork. Siga os números para a criação do banco de dados como mostra a Figura 30 e aguarde a sua implantação.  
  
**Figura 30 - Criação do banco de dados.**  
![Figura 30 - Criação do banco de dados.](https://github.com/viavn/diagramastcc/blob/master/imgs/Figura_30.jpg)  
**Fonte: Elaborado pelo autor.**  
  
Após criado o serviço de banco de dados, o Azure abrirá a tela de visão geral, onde precisa-se “Definir firewall do servidor”, onde será adicionado o IP do cliente para que ele possa ter permissões de acesso ao banco de dados criado.  

Efetuado estes processos de criação dos serviços, abra a solução da API no Visual Studio, clique com o botão direito do mouse e clique em "_Publish_", como mostra a Figura 31.  
  
**Figura 31 - Iniciando a publicação.**  
![Figura 31 - Iniciando a publicação.](https://github.com/viavn/diagramastcc/blob/master/imgs/Figura_31.jpg)  
**Fonte: Elaborado pelo autor.**  
  
Uma tela de publicação aparecerá, clique na opção de “_Select Existing_” e escolha os serviços criados nos passos anteriores. Uma janela como a Figura 32 será aberta, selecione os serviços que foram criados anteriormente.  
  
**Figura 32 - Selecionando o serviço criado.**  
![Figura 32 - Selecionando o serviço criado.](https://github.com/viavn/diagramastcc/blob/master/imgs/Figura_32.jpg)  
**Fonte: Elaborado pelo autor.**  
