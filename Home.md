Alunos: Lucas Forli Cardoso e Isabelli Cunha de Melo

1.Introdução

No processo de desenvolvimento de sistemas, garantir a qualidade do software entregue ao usuário final é uma etapa essencial. Para isso, são utilizadas diversas técnicas de teste que têm como objetivo identificar falhas, validar funcionalidades e assegurar que o sistema atenda tanto às necessidades funcionais quanto aos requisitos de qualidade esperados. Dentro desse contexto, destacam-se duas grandes categorias de teste: os testes funcionais e os testes não funcionais.

Os testes funcionais verificam se o sistema realiza corretamente as funções para as quais foi projetado, enquanto os testes não funcionais avaliam características como desempenho, segurança, usabilidade e demais atributos de qualidade que não estão diretamente relacionados a uma função específica, mas que impactam diretamente na experiência do usuário e na confiabilidade do sistema.
O presente trabalho tem como objetivo apresentar os principais conceitos relacionados a essas duas categorias de teste, destacando suas definições, objetivos, características, exemplos e tipos, de modo a evidenciar a importância da aplicação conjunta dessas práticas dentro do desenvolvimento de sistemas.

 
2.Conceito de Teste de Software

O teste de software pode ser definido como o processo de avaliação de um sistema ou de seus componentes com o objetivo de verificar se os requisitos especificados estão sendo atendidos, além de identificar possíveis falhas, defeitos ou comportamentos inesperados antes que o sistema seja disponibilizado para o usuário final.
Esse processo é fundamental dentro da engenharia de software, pois contribui para a redução de custos com correções tardias, aumenta a confiabilidade do sistema e melhora a experiência do usuário. De maneira geral, o teste de software pode ser dividido em duas grandes frentes: os testes funcionais, voltados à verificação do comportamento do sistema, e os testes não funcionais, voltados à avaliação de atributos de qualidade, como desempenho e segurança.
Além dessa divisão, os testes também podem ser classificados de acordo com o nível em que são aplicados durante o ciclo de desenvolvimento, como testes de unidade, de integração, de sistema e de aceitação, os quais serão detalhados ao longo deste trabalho.

 
3.Testes Funcionais

3.1 O que são Testes Funcionais

Os testes funcionais são um tipo de teste de software cujo propósito é verificar se as funcionalidades do sistema estão de acordo com os requisitos definidos na fase de especificação. Esse tipo de teste analisa diretamente as entradas fornecidas ao sistema e as saídas geradas, sem se preocupar com a forma como o código foi implementado internamente, caracterizando-se, portanto, como uma abordagem de caixa-preta.

3.2 Objetivo dos Testes Funcionais

O principal objetivo dos testes funcionais é assegurar que cada funcionalidade do sistema opere exatamente como foi especificada, validando regras de negócio, fluxos de navegação, cálculos, integrações entre telas e demais comportamentos esperados pelo usuário. Dessa forma, busca-se garantir que o sistema cumpra corretamente o propósito para o qual foi desenvolvido.

3.3 Principais Características

•	Baseiam-se nos requisitos funcionais definidos para o sistema;
•	Geralmente são executados por meio da técnica de caixa-preta, sem necessidade de conhecimento do código-fonte;
•	Podem ser realizados de forma manual ou automatizada;
•	Verificam entradas e saídas do sistema, comparando o resultado obtido com o resultado esperado;
•	São aplicados em diferentes níveis do desenvolvimento, desde componentes isolados até o sistema completo.

3.4 Exemplos de Testes Funcionais

A seguir, são apresentados exemplos práticos de testes funcionais que podem ser aplicados no desenvolvimento de sistemas:
•	Verificar se o login do sistema autentica corretamente usuários com credenciais válidas e bloqueia o acesso de credenciais inválidas;
•	Testar se um formulário de cadastro salva corretamente os dados inseridos pelo usuário no banco de dados;
•	Validar se um botão de "Comprar" em um e-commerce adiciona corretamente o produto ao carrinho de compras;
•	Conferir se o cálculo de valores em um sistema financeiro (como juros ou descontos) apresenta o resultado correto;
•	Testar se a funcionalidade de recuperação de senha envia o e-mail de redefinição corretamente ao usuário.

3.5 Tipos de Testes Funcionais

Entre os principais tipos de testes funcionais que podem ser utilizados no desenvolvimento de sistemas, destacam-se:
•	Teste de Unidade: verifica isoladamente pequenas partes do código, como funções ou métodos;
•	Teste de Integração: avalia se diferentes módulos do sistema funcionam corretamente quando combinados;
•	Teste de Sistema: verifica o funcionamento do sistema como um todo, de forma integrada;
•	Teste de Aceitação: realizado geralmente pelo cliente ou usuário final, verifica se o sistema atende aos requisitos de negócio antes da entrega;
•	Teste de Regressão: garante que novas alterações no sistema não afetem funcionalidades que já estavam funcionando corretamente;
•	Teste de Fumaça (Smoke Test): verificação rápida e superficial para confirmar se as principais funcionalidades do sistema estão operando antes de testes mais aprofundados.

 
4.Testes Não Funcionais

4.1 O que são Testes Não Funcionais

Os testes não funcionais são responsáveis por avaliar aspectos do sistema que não estão diretamente relacionados a uma funcionalidade específica, mas sim à forma como o sistema se comporta em diferentes condições de uso. Esses testes analisam atributos de qualidade do software, como desempenho, segurança, usabilidade e confiabilidade, sendo fundamentais para garantir uma boa experiência ao usuário.

4.2 Objetivo dos Testes Não Funcionais

O objetivo principal dos testes não funcionais é avaliar a qualidade geral do sistema, verificando se ele se comporta de maneira adequada em situações como alta demanda de usuários, tentativas de ataques externos, uso em diferentes dispositivos e navegadores, além de garantir que o sistema seja de fácil utilização e esteja disponível de forma estável ao longo do tempo.

4.3 Principais Características

•	Não avaliam uma função específica, mas sim atributos de qualidade do sistema como um todo;
•	Costumam exigir ferramentas específicas, como softwares de simulação de carga e de segurança;
•	Podem impactar diretamente a experiência e a satisfação do usuário;
•	Geralmente são mais difíceis de mensurar do que os testes funcionais, pois envolvem critérios subjetivos e técnicos combinados;
•	São essenciais para sistemas que exigem alta disponibilidade, segurança e desempenho, como sistemas bancários e plataformas de grande porte.

4.4 Exemplos de Testes Não Funcionais

A seguir, são apresentados exemplos práticos de testes não funcionais aplicáveis a sistemas digitais:
•	Testar o tempo de resposta do sistema ao processar um grande número de requisições simultâneas;
•	Verificar se o sistema resiste a tentativas de invasão, como ataques de injeção de código (SQL Injection);
•	Avaliar se a interface do sistema é intuitiva e de fácil utilização para usuários que a acessam pela primeira vez;
•	Testar se o sistema funciona corretamente em diferentes navegadores e dispositivos, como computadores e celulares;
•	Verificar se o sistema permanece estável e sem falhas ao operar continuamente por longos períodos.

4.5 Principais Categorias

Dentro dos testes não funcionais, é possível identificar diversas categorias, entre as quais se destacam:

Desempenho
Avalia a velocidade, a estabilidade e a capacidade de resposta do sistema sob diferentes condições de carga e volume de dados, incluindo testes de carga, estresse e picos de acesso.

Segurança
Verifica a proteção do sistema contra acessos não autorizados, vazamento de dados e vulnerabilidades que possam ser exploradas por invasores.

Usabilidade
Analisa a facilidade de uso do sistema, considerando a experiência do usuário, a clareza da interface e a curva de aprendizado necessária para utilizá-lo.

Compatibilidade
Verifica se o sistema funciona corretamente em diferentes ambientes, como sistemas operacionais, navegadores, dispositivos e resoluções de tela distintas.

Confiabilidade
Avalia a capacidade do sistema de operar sem falhas durante um período determinado, mantendo a consistência dos dados e a estabilidade das funcionalidades.

Escalabilidade
Mede a capacidade do sistema de suportar o crescimento no número de usuários, na quantidade de dados processados ou na demanda de acessos, sem perda significativa de desempenho.

 
5.Conclusão

A partir do exposto, é possível concluir que os testes funcionais e os testes não funcionais desempenham papéis complementares dentro do processo de desenvolvimento de sistemas. Enquanto os testes funcionais garantem que o sistema execute corretamente as funcionalidades para as quais foi projetado, os testes não funcionais asseguram que o sistema apresente qualidade em aspectos como desempenho, segurança, usabilidade, compatibilidade, confiabilidade e escalabilidade.
A aplicação conjunta dessas duas categorias de teste é essencial para a entrega de sistemas confiáveis, seguros e capazes de proporcionar uma boa experiência ao usuário final. Dessa forma, entende-se que negligenciar qualquer uma dessas frentes pode comprometer significativamente a qualidade do produto final, reforçando a importância do planejamento e da execução adequada de testes ao longo de todo o ciclo de desenvolvimento de software.

 
REFERÊNCIAS

https://www-virtuosoqa-com.translate.goog/post/functional-vs-non-functional-testing?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc
https://www.loadview-testing.com/pt-br/blog/tipos-de-testes-de-software-diferencas-e-exemplos/
https://www.atlassian.com/br/continuous-delivery/software-testing/types-of-software-testing.
https://www-inflectra-com.translate.goog/Ideas/Topic/Functional-vs-Non-Functional-Testing.aspx?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc
https://auditeste.com.br/testes-funcionais-n
