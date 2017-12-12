| Campo          | Significado                                        |
| -------------- | -------------------------------------------------- |
| tconst         | Identificador único alfanumérico do titulo         |
| titleType      | Tipo do titulo (filme, serie, curta-metragem, etc) |
| primaryTitle   | Nome popular do titulo                             |
| originalTitle  | Nome original do filme (no idioma original)        |
| isAdult        | Classificação (0 para não adulto e 1 para adulto)  |
| startYear      | Ano de lançamento                                  |
| endYear        | Ano de termino para series e ’N’ para outros       |
| runtimeMinutes | Duração                                            |
| genres         | Gênero do filme (máximo três gêneros)              |

_Tabela 1: Campos do arquivo “title.basics.tsv”_

O gestor Zeroum disponibilizou os dados do IMDb para o desenvolvimento do trabalho e informou que os dados não podem ser redistribuídos para terceiros para não violar os termos de uso do IMDB. Ele reforçou que caso queiram seu próprio acesso aos dados, vocês podem seguir as orientações disponibilizadas em http://www.imdb.com/interfaces/.
 
Os dados estão contidos em dois arquivos: “title.basics.tsv” (basics) e “title.ratings.tsv” (ratings). O formato “tsv” (tab-separated values) significa que o arquivo possui diversos campos separados pelo caractere “tab”. O arquivo basics informações básicas sobre os filmes e o arquivo ratings contém a avaliação dos filmes pelos usuários conforme especificado pelas tabelas 1 e 2, respectivamente.

| Campo          | Significado                                        |
| -------------- | -------------------------------------------------- |
| tconst         | Identificador único alfanumérico do titulo         |
| averageRating  | Media das avaliações dos usuários                  |
| numVotes       | Numero de votos que o titulo recebeu               |

_Tabela 2: Campos do arquivo “title.ratings.tsv”_