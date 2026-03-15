# Reflexão — Roteiro 03: Comunicação entre Processos: RPC, REST e gRPC na Prática

**Disciplina:** Laboratório de Desenvolvimento de Aplicações Móveis e Distribuídas  
**Curso:** Engenharia de Software — PUC Minas

---

**1. Stubs e skeletons:**
Observando a execução da tarefa 2, percebi que os stubs no lado do cliente e os skeletons no servidor funcionam como entregadores ou tradutores de mensagens. Eles existem para esconder do programador toda a parte chata de transformar variáveis de código em bytes e enviar pela rede. Sem esses dois, nós teríamos que fazer o processo manual de marshalling tempo todo. Também teríamos que abrir conexões e controlar o envio de dados na mão para cada função nova do sistema, deixando o código gigante.

**2. REST não é RPC:**
A lógica de projetar os sistemas muda completamente entre essas duas tecnologias. No RPC nós focamos nas ações e comandos diretos, como visto no cliente da tarefa 1 onde chamamos direto a função `proxy.calcular("soma", 10.0, 3.0)`. Já no REST o foco são as entidades e recursos oferecidos pelo sistema. Na tarefa 3, para criar um produto nós usamos o conceito de interface uniforme e enviamos dados através do método HTTP POST para a rota `/produtos`, focando sempre no que o recurso significa e não em uma função de criar.

**3. Evolução de contrato:**
O gRPC costuma usar o arquivo Protobuf para criar sua serialização binária com muita eficiência usando numeração. Se precisarmos adicionar um campo novo no nosso arquivo `.proto`, os clientes antigos que não conhecem esse campo vão apenas ignorar a numeração nova e continuar rodando sem tela de erro. No caso do modelo REST, o formato principal é o JSON em texto que não possui esquemas rigorosos de antemão. O cliente novo até conseguiria enviar um corpo com algo a mais, mas aí vai depender muito se a aplicação lá no servidor foi programada para aceitar chaves desconhecidas ou se vai gerar bloqueios.

**4. Escolha de tecnologia:**
Para os aplicativos externos abertos ao público eu usaria o modelo REST sem ter muitas dúvidas. A comunicação feita por rotas web normais e dados em formato JSON é excelente e fácil para parceiros se integrarem usando praticamente qualquer ferramenta básica. Em contrapartida, para os 10 microsserviços rodando na parte interna da empresa, eu recomendaria o gRPC. A tipagem forte e sólida em conjunto com os envios e recebimentos binários deixam a troca de dados absurdamente mais veloz, algo essencial para poupar processamento local.

**5. Conexão com Labs anteriores:**
Fazer algo distante pela internet parecer que está rodando de forma local no seu próprio computador pode ser uma ilusão bastante perigosa. Com toda essa transparência do modelo RPC é muito natural que um desenvolvedor mais distraído esqueça dos problemas de conexão. Uma situação clássica de erro de design seria alguém colocar uma chamada RPC escondida dentro de um loop e rodar mil vezes seguidas. O programador não vai se lembrar da taxa de latência da rede e vai acabar parando o programa inteiro esperando respostas demoradas.
