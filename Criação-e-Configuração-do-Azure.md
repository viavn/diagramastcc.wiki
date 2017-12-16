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

Antes de publicar a API, vamos criar e configurar o banco de dados. Lembrando que o nome do banco de dados deverá ser igual ao que já está criado pelo Entity Framework. Siga os números para a criação do banco de dados como mostra a Figura 30 e aguarde a sua implantação.  
  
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
  
Logo em seguida a publicação da API começará. Finalizado este processo, resta a configuração do banco de dados da aplicação.  

Volte para a aba “Publicação” e clique em “Configurações” ou “_Settings_”. Antes de configurar a conexão com o banco de dados, deve-se copiar a cadeia de conexão, localizada no serviço de banco de dados do SQL Server criado anteriormente. A Figura 33 mostra onde está localizada a cadeia de conexão.  
  
**Figura 33 - Cadeia de Conexão.**  
![Figura 33 - Cadeia de Conexão.](https://github.com/viavn/diagramastcc/blob/master/imgs/Figura_33.jpg)  
**Fonte: Elaborado pelo autor.**  
  
Após copiado a cadeia de conexão, deve-se configurar e publicar a API novamente, mas com o banco de dados configurado devidamente. A Figura 34 mostra o passo a passo para a configuração da Cadeia de Conexão.  
  
**Figura 34 - Configuração de cadeia de conexão.**  
![Figura 34 - Configuração de cadeia de conexão.](https://github.com/viavn/diagramastcc/blob/master/imgs/Figura_34.jpg)  
**Fonte: Elaborado pelo autor.**  
  
Finalizado o processo de publicação da API e do banco de dados para o Azure, o programador poderá agora, acessar os dados a partir das requisições HTTP que serão enviadas através da programação.  
  
Clique aqui para ler o tópico de [Requisições à API no Xamarin.Forms](https://github.com/viavn/diagramastcc/wiki/Requisi%C3%A7%C3%B5es-%C3%A0-API-no-Xamarin.Forms).