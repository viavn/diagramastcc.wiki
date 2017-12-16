### Estruturação do Projeto.  
  
Para ajudar na organização do projeto, dentro da solução do Visual Studio, as classes foram separadas em pastas de acordo com as estruturas do modelo MVVM (_Model-View-ViewModel_), além da criação de pastas para conter as classes de serviços, que são as principais classes para mandar requisições e receber as respostas da API ou do banco de dados do Microsoft Azure. A Figura 35 mostra a organização do projeto no Visual Studio.  
  
**Figura 35 - Organização da solução.**  
![Figura 35 - Organização da solução.](https://github.com/viavn/diagramastcc/blob/master/imgs/Figura_35.jpg)  
**Fonte: Elaborado pelo autor.**  
  
### Mandando requisições a API.  
  
As requisições que são mandadas para a API, são muito simples de serem efetuadas. A classe "AzureHorarioService", recebe por parâmetros os valores do horário e o identificador do estabelecimento que será agendado, logo, serão encapsulados e serializados no formato JSON e por fim é executado um método assíncrono que mandará uma requisição de alteração do horário para a API, tendo o objetivo de agendar efetivamente o horário de um estabelecimento. A Figura 36 mostra a classe e os métodos utilizados. Lembrando que o valor da `Constants.AgendorApiUrl` é equivalente ao endereço da API, que é "http://societyagendorapi.azurewebsites.net/api/".  
  
**Figura 36 - Classe AzureHorarioService.**  
![Figura 36 - Classe AzureHorarioService.](https://github.com/viavn/diagramastcc/blob/master/imgs/Figura_36.jpg)  
**Fonte: Elaborado pelo autor.**  
  
Já a classe "AzureEstabelecimentoService" possui dois métodos importantes, onde o `Task<List<Estabelecimento>> GetAllEstelecimentosAsync()` retornará todos os estabelecimentos cadastrados no banco de dados, mas sem os seus horários. A Figura 37 pode-se conferir este método.  
  
**Figura 37 - Método GetAllEstelecimentosAsync.**  
![Figura 37 - Método GetAllEstelecimentosAsync.](https://github.com/viavn/diagramastcc/blob/master/imgs/Figura_37.jpg)  
**Fonte: Elaborado pelo autor.**  
  
E já o método `Task<List<Horario>> GetHorariosForEstabelecimentoAsync(string estabelecimentoId)` tem o dever de mandar uma requisição para a API, solicitando que ela retorne os horários do estabelecimento de acordo com o seu identificador, que vem através do parâmetro. É mandado então para a API uma requisição HTTP GET, onde se houver algum horário, ela retornará para o aplicativo no formato JSON (objeto está serializado), onde será "deserializado" e armazenado em uma lista da entidade Horário e pronto para utilização. A Figura 38 mostra o método citado.  
  
**Figura 38 - Método GetHorariosForEstabelecimentoAsync.**  
![Figura 38 - Método GetHorariosForEstabelecimentoAsync.](https://github.com/viavn/diagramastcc/blob/master/imgs/Figura_38.jpg)  
**Fonte: Elaborado pelo autor.**  
  
Estes são os meios por qual o projeto se comunica com a API. 
 
Veja as [referências utilizadas](https://github.com/viavn/diagramastcc/wiki/Refer%C3%AAncias).