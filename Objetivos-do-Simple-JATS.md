O padrão Simple-JATS atende a dois objetivos principais:

* Oferecer uma versão de formato menos trabalhosa, mais simples que o JATS;

* Oferecer níveis de "maturidade da estrutura" num processo de *reconhecimento de blocos* ou de _marcação_;

* Estabelecer opções consistentes de mapeamento para HTML5.

## NOTAS
Os níveis básicos (ex. Simple-JATS-level0 e -level1) se destinam apenas a organizar os padrões de template e as partes mais gerais, deixando qualquer outra decisão sobre estrutura delegada para um refinamento posterior, com níveis maiores. Esses níveis básicos são comuns a outros formatos simplificados, tais como Simple-LexML e Simple-ISOSTS.

No nível0 é reconhecida apenas a massa amorfa de uma revista, separando um artigo do outro ou artigos dos seus anexos, apêndices ou materiais suplementares. No níveil1 pode-se destacar dentro do artigo seu front do body+back, e alguns elementos intermediários, tais como caixas flutuantes. No nível3 

Como no versionamento do CSS, a "versão 2.1" na verdade é "nível 2 versão 1"... O "nível 2" não é uma correção do nível 1, é uma segunda convenção, mais completa e mais complexa que a primeira. 

A relação entre o Simple JATS e o versionamento JATS (1.0, 1.1, etc.) pode ser explicitada nos rótulos canônicos. Exemplos: "simple-JATSv1-level2", "simple-JATSv1.1-level3". Com eventual versionamento do próprio Simple JATS (a "versão 1.0" ou "v1" pode ser omitida)  acrescenta-se a letra "v", por ex. "simple-JATSv1-level2-v4", "simple-JATSv1.1-level3-v2".

## Containers e tradições
O formato JATS tem como elemento raiz o `article`, que tipicamente encapsula os conteúdos de um artigo científico. Um conjunto de artigos, por sua vez, pode fazer parte de uma revista (*scholar journal*), mas junto com os artigos científicos podem estar presentes também anúncios, entrevistas, e outros blocos de conteúdo que não são considerados artigos científicos. Esse conteúdo de contexto é encapsulado pela tag `<content>`, e serve de meio para o transporte de artigos ainda não recortados de seu meio original, onde por exemplo o apêndice ou material suplementar do artigo pode ser confundido com outras partes da revistas.

Apenas os níveis 0 e 1 fazem uso das tags `content` e `undefined`, para garantir o transporte do contexto dos artigos quando as suas fronteiras ainda não foram totalmente reconhecidas.
 
Tanto nos containers de conteúdo quanto nos prórprios artigos, o principal indicador de tipo esperado de conteúdo é o atributo `@tradition`  que pode designar "scholar journal", "science", "technical standard", "standard", "government gazette", "justice" ou "legislation"... Eventualmente com um modificador de localidade ("legislation BR", "justice US", "science BR", "science biotechnology", etc.) e o atributo `@template-family`, especificando tipo de *template* do container (ex. com ou sem resumos) e grau de totalidade ou não dos artigos (só resumos por exemplo).

## Sabores

XML ou HTML5; Microformat, Microdata ou RDFa Lite, etc. As convenções do Simple-JATS também estabelecem os mapeamentos para formatos intercambiáveis (isomórficos) a cada nível. Para não confundir ainda mais o rótulo de versão, deve-se indicar a DTD adotada num outro atributo, o @simplejats-dtd, onde são convencionados rótulos para cada um dos "sabores" válidos: "xml", "html5-mf", "html5-rdfa", "html5-mf-rdfa", "html5-microdata", ou "html5-mf-microdata". Atualmente apenas "xml" e "html5-mf".

## Estatísticas e decisões de projeto

Algumas decisões, por exemplo de qual nível do XPath JATS interromper o detalhamento, são consensuais por não haverem alternativas. Os elementos básicos do "simpleJATS-level1" em diante são o `front`, `body` e `back`. Outras, um pouco mais complexas mas igualmente únicas, como a equivalencia entre as tags "article" no XML e no HTML5, ou a correspondência entre "sec" no XML e "section" no HTML5.

Outras requerem estatísticas de uso e uma série de considerações metodológicas e de curadoria. Tais como apreciar as decisões do SchemaOrg, do JATS4r, e dar preferência para o HTML5 quando houver ambiguidade. 



 
