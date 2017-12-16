### Estruturação do Projeto.  
  
Para ajudar na organização do projeto, dentro da solução do Visual Studio, as classes foram separadas em pastas de acordo com as estruturas do modelo MVVM (_Model-View-ViewModel_), além da criação de pastas para conter as classes de serviços, que são as principais classes para mandar requisições e receber as respostas da API ou do banco de dados do Microsoft Azure. A Figura 35 mostra a organização do projeto no Visual Studio.  
  
FIGURA 35 AQUI!!!  
  
### Mandando requisições a API.  
  
As requisições que são mandadas para a API, são muito simples de serem efetuadas. A classe "AzureHorarioService", recebe por parâmetros os valores do horário e o identificador do estabelecimento que será agendado, logo, serão encapsulados e serializados no formato JSON e por fim é executado um método assíncrono que mandará uma requisição de alteração do horário para a API, tendo o objetivo de agendar efetivamente o horário de um estabelecimento. A Figura 36 mostra a classe e os métodos utilizados. Lembrando que o valor da `Constants.AgendorApiUrl` é equivalente ao endereço da API, que é "http://societyagendorapi.azurewebsites.net/api/".  
  
FIGURA 36 AQUI!!!