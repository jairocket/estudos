A adoção da arquitetura de microsserviços no desenvolvimento de software pode trazer muitas vantagens. Resiliência, desacoplamento das capacidades de negócio, flexibilidade para escolher a tecnologia correta para cada problema são apenas alguns exemplos de benefícios que este _estilo arquitetural_ proporciona. No entanto, para entender (e criticar) o hype observado nos microsserviços nas últimas décadas é preciso compreender o problema que ele pretende resolver. Para isso, precisamos conhecer o funcionamento da arquitetura monolítica. 

## Monólitos

Para cumprir seus objetivos, as empresas precisam desenvolver a habilidade de encontrar soluções para o problemas inerentes aos seus modelos de negócio. Uma transportadora, por exemplo, precisa ser capaz de receber uma ordem de serviço, de calcular rotas, prazos e custos para transportar uma carga de um ponto A ao ponto B, precisa ser capaz de cobrar seus clientes, recolher impostos, e muito mais. Transferindo esta ideia para o desenvolvimento de software, nos monólitos, a implementação do código que permite realizar, controlar ou validar essas capacidades de negócio é compilada em uma única base de código, com um único banco de dados associado. Isso não é necessariamente ruim. Pequenas empresas e startups podem se beneficiar da economia de custos com capacidade computacional e baixa complexidade arquitetural. Além disso, é muito mais fácil adicionar testes integrados. Isolando os contextos e responsabilidades, o monolito pode atender as necessidades da organização.

## Quando o problema começa?

Imagine que o time comercial precisa exibir os prazo de entrega e o preço do frete contratado na ordem de serviço. Essas informações são de responsabilidade do time de logística. Ainda não existe uma interface e um contrato estabelecido entre o módulo comercial e de logística, então os desenvolvedores, fazem uma query diretamente no banco de dados para preencher a ordem de serviço. Tudo funciona como um relógio. Algum tempo depois, o time de logística altera o método de cálculo e cria um nova coluna para persistir o prazo de entrega e decide apagar a coluna antiga. A aplicação toda quebra. 

Um outro problema similar é a dependência de códigos de contextos distintos de implementações comuns. Adicionar uma funcionalidade para a logística não deveria quebrar a emissão de notas fiscais, mas implementações dependem de uma implementação do cálculo de rota, formando um (não tão) delicioso espaguete de código.

Imagine que a empresa está crescendo e contratando rotas mais longas e foi detectada a necessidade de mais capacidade computacional para o algoritmo de cálculo de rota. Não é possível escalar apenas o cálculo de rota, de forma eficiente. Será necessário executar uma segunda instância da aplicação inteira.

O base de código cresceu tanto que o código demora de compilar e os suites de testes demoram para executar. Desenvolvedores não conseguem dominar todo o contexto e frequentemente consultam outros sobre o risco de adicionar novas funcionalidades.

Falta de flexibilidade na adoção de tecnologias. O gerenciador de pedidos pode ser mais eficiente se escrito em Java, o de cobranças em python e o otimizador de rotas se beneficiar de um banco não relacional. Todavia, o monolito foi construído em Rust e possui um banco de dados relacional.

## Como microsserviços resolvem esses problemas?

Na arquitetura de microsserviços, a solução é decomposta em aplicações pequenas e autônomas, especializadas em uma capacidade de negócio. Cada um desses serviços possui um banco de dados próprio e são geridos por times multidisciplinares. Para utilizarmos o mesmo exemplo, o monolito da transportadora poderia ser decomposto em:
- *freight-order*: responsável por gerenciar os pedidos dos clientes;
- *freight-optimizer*: responsável por calcular a rota e prazos de entrega, além de alocar o motorista;
- *freight-billing*: especializado em gerenciar a cobrança das rotas contratadas
- e assim por diante.

Agora, cada uma dessas aplicações possui seu banco de dados dedicado e gerencia o próprio estado. Se o *freight-order* precisa de dados do domínio de freight-optimizer, precisará consultar a informação através de uma api. Isso dá a autonomia necessária para o freight-optimizer fazer alterações no banco de dados, sem quebrar nada. Basta não quebrar o contrato da api. Também não há risco da alteração de uma implementação comum quebrar códigos de contextos diferentes.

O *freight-optimizer* pode escalar de forma independente, trazendo eficiência de recursos. serviços que demandem menos recursos computacionais podem ser implantados em máquinas mais simples e, portanto mais baratas. 

Os deploys se tornam menores e o uso de orquestradores de contêineres como o _kubernetes_ permitem automatizar processos de implantação, favorecendo o desenvolvimento de fluxos de melhoria contínua.

Em teoria, cada microsserviço poderia ser construído utilizando a stack de tecnologia mais adequadda. Além disso, cada time precisa aprofundar apenas o contexto do serviço que gerencia.  

## Então por que não abandonar os monólitos?

- *Por que muitos dos problemas podem ser resolvidos mesmo numa arquitetura monolítica*: Existem padrões de projeto que proporcionam o isolamento dos contextos, provendo autonomia necessária.

- *Por que a flexibilidade tecnológica pode se tornar um pesadelo*: Imagine dezenas de microsserviços interagindo, o utilizando diversas tecnologias diferentes. É necessário achar no mercado especialistas em cada uma dessas tecnologias ou investir em treinamento. Por isso as empresas, geralmente, limitam a stack que utilizam em seu ecossistema.

- *Dificuldade de testar funcionalidades* No monólito, todo o código está compilado na mesma base de código. Numa arquitetura de microsserviços, o algoritmo que compõe uma solução pode estar distribuído em vários serviços, tornando dificultando a testabilidade do fluxo completo.

- *Complexidade para implementar novas funcionalidades*: É muito mais simples adicionar uma nova funcionalidade em um monólito, especialmente nas fases iniciais do projeto. Compare

  - Monolito
    - Criar um endpoint que recebe os dados da ordem
    - Chamar a interface da implementação do cálculo de rota
    - Chamar a interface da implementação da emissão de nota fiscal e cobrança ao cliente
    - Salvar no banco de dados
    - É preciso garantir o isolamento de responsabilidades.
  - Microsserviço
    - Criar um endpoint que recebe os dados da ordem no *freight-order*
    - Publicar um evento em um message broker 
    - Salvar no banco de dados
    - Garantir que o evento seja publicado se os a ordem for salva no banco e vice-versa
    - Criar um listener no *freight-optimizer* para calcular a rota, salvar no banco e publicar um segundo evento para que o *freight-billing* emite a nota fiscal e a cobrança pelo serviço.
    - Todos os consumidores de eventos precisam garantir a idempotência do fluxo para evitar duplicidade de cobrança.
    - Todos os produtores de eventos precisam mitigar o risco de problema escrita dupla para evitar inconsistência de dados
    - Testar a integração entre os microsserviços

Enquanto um desenvolvedor é capaz de fazer a implementação no monólito, a implementação via microsserviço potencialmente envolve três times diferentes. Será necessário alinhar contrato de API, se a comunicação será síncrona ou assíncrona e muito mais, gerando maior custo de pessoal. As discussões e a implementação leva mais tempo para conclusão da mesma entrega, trazendo, custo de oportunidade de adiar as potenciais receitas obtidas pela funcionalidade nova. Pequenas empresas e start-ups podem preferir adotar um monólito para evitar esses custos.

## Conclusão

Os microsserviços proporcionam vantagens inegáveis ao isolar serviços por capacidade de negócio, reduzir a carga cognitiva dos times, aumentar a escalabilidade. Mais também dificulta testes automatizados e aumenta os custos. Qual escolher? É preciso analizar caso a caso, mas uma pista pode estar no estágio de desenvolvimento do software. Pode fazer sentido criar um monólito durante as fases iniciais e, quando for necessário, o decompor em microsserviços. 