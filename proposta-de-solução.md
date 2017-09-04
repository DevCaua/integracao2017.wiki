## Contextualização do Problema  
Os cursos de graduação nas universidades brasileiras são definidos e detalhados por meio dos seus Projetos Pedagógicos de Curso (PPCs), sendo estes escritos por acadêmicos com termos e linguagem coerentes à ambientação da Academia, tornando-se uma problemática para o público que não pertence a tal ambiente. Apresentamos neste documento uma solução para “Como produzir uma presença na web que seja de fácil consumo pela sociedade correspondente ao Projeto Pedagógico do BES de 2017?”.  

## Apresentação da Proposta de Solução
![](https://github.com/Caua539/integracao2017/blob/master/Imagens/propostaSolucuaoIntegracao.PNG)


## Metodologia de Desenvolvimento
![](https://github.com/Caua539/integracao2017/blob/master/Imagens/MetodologiaDesenvolvimento.jpg)  
Um Website Desenhado foi criado pro John Furness da Simple Square © 2011 - Todos os direitos reservados.

Seguimos o modelo de desenvolvimento baseado na linha do tempo da imagem acima, significa que temos etapas bem definidas do processo de desenvolvimento da aplicação web, apresentando o desenvolvimento de cada página para recolher feedback e adequar o site às necessidades do patrocinador.  

As etapas são:  

1 – Reunião de Alinhamento.  
2 – Esboço do Site (Sitemap e Wireframes).  
3 – Estrutura de Conteúdo.  
4 – Layout (Página Principal e internas).  
5 – Publicação, testes e validação final.  
  


## Funcionalidades e Layout  
Acreditamos no potencial de páginas com layout simples e agradabilidade visual, apresentando layout home semelhante às landing pages, poucas cores, simples e que chame a atenção de quem visita para o conteúdo do curso.

Design a ser definido pela equipe de desenvolvimento:
- Menu Principal: Presente em todas as páginas do site, com link para a Home, O Curso, Estrutura Curricular, Disciplinas e Outras Informações, além de um campo de busca;
- Home: contendo apresentação do curso, uma mídia introdutória(texto, vídeo ou fotos);
- O Curso: página explicativa sobre o curso, com os motivos, objetivos, expectativas, princípios, NDE e TCC;
- Estrutura Curricular: página que apresenta a matriz curricular, fluxo sugerido, distribuição da carga horária;
- Disciplinas: página que apresenta as disciplinas, oferecendo buscar por termos específicos ou checar as disciplinas pelo fluxo sugerido;
- Outras Informações: página que trás informações a respeito de estágio não obrigatório, núcleo livre, atividades complementares, tabelas de equivalências com o PPC 2009 e download do PPC;

### Wireframe da Home:  
![Homepage](http://i.imgur.com/njU9r2o.png)

### Wireframe para as outras páginas do site:  
![Page](http://i.imgur.com/75fhi8Y.png)

## Protótipos  
Os protótipos estão contidos num arquivo separado:  
[Ver protótipos](https://github.com/Caua539/integracao2017/blob/master/Docs/Prot%C3%B3tipos.pdf)

## Estrutura de Dados para a busca:  
As páginas do site serão indexadas em um arquivo (até o momento, .json) com a seguinte estrutura:  
`[`  
    `{`  
      `"title": "page title",`  
      `"url": "/url/this/page.html",`  
      `"tags": [`  
        `"tag1",`  
        `"tag2"`  
    `],`  
    `"date": "2017-09-04T00:00:00Z"`  
  `},`  
  `//...`  
`]`  

## Cronograma
_Este cronograma é uma proposta, apenas. Ou seja, está passível de alteração conforme o projeto se delonga._ 
### Sprint 1 (15/08 a 04/09):  
Análise do Problema, Levantamento de Requisitos, Apresentação da Proposta, Construção do Site Map, Definição da Solução.  
### Sprint 2 (05/09 a 18/09):  
Definição e criação dos conteúdos e elementos dos tópicos: O Curso, Home, Equivalências com o PPC de 2009. Definição e criação dos conteúdos e elementos dos tópicos: Estrutura Curricular, Outras Informações;  
### Sprint 3 (19/09 a 02/10):  
Adaptação do tema escolhido com mudança de cores, tamanho de ícones, adaptação de header e footer, criação de elementos na página principal e término da primeira versão do site; Desenvolvimento parcial do mecanismo de busca  
### Sprint 4 (03/10 a 09/10):   
Desenvolvimento final do mecanismo de busca; Melhorias nos tópicos já desenvolvidos  
### Sprint 5 (10/10 a 16/10):  
Melhorias nos tópicos já desenvolvidos  
### Sprint 6 (17/10 a 23/10):  
Melhorias nos tópicos já desenvolvidos  
### Sprint 7 (24/10 a 30/10):  
Melhorias nos tópicos já desenvolvidos  
### Sprint 8 (31/10 a 06/11):  
Melhorias nos tópicos já desenvolvidos  
### Sprint 9 (07/11 a 13/11):  
Melhorias nos tópicos já desenvolvidos  
### Entrega final (14/11)
