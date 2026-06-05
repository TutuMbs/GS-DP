# Orbital Guardian

Orbital Guardian e um projeto academico para rastreamento orbital e alerta de aproximacao entre satelites. A aplicacao usa dados publicos do CelesTrak, calcula posicoes orbitais aproximadas e mostra possiveis conjuncoes em uma interface web.

O projeto possui duas versoes:

- `app.py`: versao web principal, com painel visual, mapa orbital em canvas, alertas locais e consulta ao SOCRATES.
- `front_faculdade.py` + `projeto_faculdade.py`: versao simplificada para apresentacao em sala, destacando as estruturas de dados usadas.

## Funcionalidades

- Baixa elementos orbitais publicos GP/OMM do CelesTrak.
- Armazena dados em cache local dentro de `data/cache`.
- Calcula perigeu, apogeu, periodo orbital e posicao aproximada em 3D.
- Compara pares de satelites para encontrar aproximacoes abaixo de um limite em km.
- Classifica alertas por nivel de risco.
- Exibe satelites e alertas em uma interface web.
- Consulta conjuncoes publicas do CelesTrak SOCRATES como referencia.

## Tecnologias

- Python 3
- HTML
- CSS
- JavaScript
- Servidor HTTP nativo do Python
- Dados publicos do CelesTrak

Nao ha dependencias externas obrigatorias. O projeto usa apenas bibliotecas padrao do Python.

## Estrutura do projeto

```text
GS-DP/
|-- app.py                    # Servidor e API da versao web principal
|-- projeto_faculdade.py      # Logica didatica de analise orbital
|-- front_faculdade.py        # Servidor da versao simples para apresentacao
|-- static/
|   |-- index.html            # Interface principal
|   |-- app.js                # Logica do front principal
|   `-- styles.css            # Estilos do front principal
|-- front_faculdade/
|   |-- index.html            # Interface simples
|   |-- script.js             # Logica do front simples
|   `-- style.css             # Estilos do front simples
`-- data/cache/               # Cache dos dados baixados
```

## Como executar

Primeiro, tenha o Python instalado. Depois, no terminal, acesse a pasta do projeto:

```bash
cd GS-DP
```

### Versao principal

Execute:

```bash
python app.py
```

Abra no navegador:

```text
http://127.0.0.1:8000
```

Essa versao permite escolher grupo orbital, quantidade de satelites, horizonte de analise, passo da simulacao e limite de alerta em km.

### Versao simples para apresentacao

Execute:

```bash
python front_faculdade.py
```

Abra no navegador:

```text
http://127.0.0.1:8080
```

Essa versao mostra de forma mais direta as estruturas de dados usadas no trabalho.

### Versao pelo terminal

Tambem e possivel rodar a logica didatica diretamente:

```bash
python projeto_faculdade.py
```

## Fontes de dados

O projeto usa fontes publicas do CelesTrak:

- GP/OMM CSV: `https://celestrak.org/NORAD/elements/gp.php`
- SOCRATES: `https://celestrak.org/SOCRATES/table-socrates.php`

Os arquivos baixados ficam em cache em `data/cache`. Se a internet falhar, o sistema tenta usar os dados ja salvos.

## Endpoints da versao principal

Quando `app.py` esta rodando, os principais endpoints sao:

- `GET /api/groups`: lista os grupos orbitais disponiveis.
- `GET /api/satellites?group=starlink&limit=100`: retorna satelites de um grupo.
- `GET /api/positions?group=starlink&limit=220`: retorna posicoes 3D aproximadas.
- `GET /api/scan?group=starlink&limit=180&hours=12&step=10&threshold=20`: gera alertas locais de aproximacao.
- `GET /api/socrates?order=MINRANGE&max=50`: consulta registros publicos do SOCRATES.

## Estruturas de dados usadas

Na versao didatica (`projeto_faculdade.py`), o projeto usa:

- Lista: armazena os satelites carregados do CSV.
- Dicionario: permite buscar satelites rapidamente pelo NORAD ID.
- Tupla: representa posicoes 3D no formato `(x, y, z)`.
- Matriz/lista de listas: guarda posicoes calculadas em cada horario.
- Fila de prioridade: ordena os alertas pela menor distancia.

## Como a analise funciona

1. O sistema baixa os dados orbitais do grupo escolhido.
2. Cada linha do CSV e convertida em um satelite com seus elementos orbitais.
3. A posicao de cada satelite e estimada para varios horarios futuros.
4. O sistema calcula a distancia entre pares de satelites.
5. Aproximacoes abaixo do limite configurado viram alertas.
6. Os alertas sao ordenados da menor para a maior distancia.

## Limites tecnicos

Este projeto e educacional. Ele usa uma propagacao Kepleriana simplificada a partir de elementos orbitais publicos. Para operacoes reais de prevencao de colisao seriam necessarios SGP4 validado, covariancia, telemetria do operador, avaliacao oficial de conjuncao e processos operacionais especializados.

## Desempenho das buscas
- 1. Busca por NORAD ID (Hash Map - O(1))
Estrutura: dicionário Python (hash map)
Complexidade: O(1) para buscar um satélite pelo ID

- 2. Busca de Conjunções (Força Bruta - O(n²))
Implementado em encontrar_alertas() / scan_conjunctions():
Para cada par, calcula a posição em vários intervalos de tempo (horas × passos)

- 3. Fila de Prioridade (Min Heap - O(log n))
Ordena alertas pela menor distância
Retorna os alertas em ordem crescente de proximidade

## Ordenação
#### Sort com Lambda
- Algoritmo: Timsort (algoritmo padrão do Python)
- Complexidade: O(n log n)
- Função: Ordena pares de satélites por distância
- Retorna: Top 250 pares com menor distância

### Sort para Chave de Conjunto
- Algoritmo: Timsort
- Complexidade: O(1) (apenas 2 elementos)
- Função: Normalizar identificadores de satélites para evitar duplicatas
- Garante que (A, B) e (B, A) gerem a mesma chave



## Alinhamento com Objetivos de Desenvolvimento Sustentavel (ODS)

O projeto Orbital Guardian contribui para diversos Objetivos de Desenvolvimento Sustentavel da Agenda 2030 da ONU:

### ODS 4: Educacao de Qualidade
- Projeto academico que ensina mecanica orbital, estruturas de dados e programacao
- Versao didatica para apresentacao em sala de aula, demonstrando conceitos complexos de forma acessivel
- Acesso livre aos codigos-fonte e documentacao para fins educacionais
- Promove compreensao sobre tecnologia espacial e sua relevancia pratica

### ODS 9: Industria, Inovacao e Infraestrutura
- Desenvolve competencias em tecnologia de rastreamento e monitoramento orbital
- Demonstra aplicacao de mecanica celeste e calculo cientifico
- Simula sistemas reais de prevencao de colisao entre satelites
- Contribui para a formacao de profissionais na area aeroespacial

### ODS 13: Acao Climatica
- Satélites sao ferramentas essenciais para monitoramento climatico e ambiental
- O projeto inclui satelites meteorologicos e permite analise de constelaçoes como Starlink
- Capacita profissionais a compreender o papel da tecnologia orbital no monitoramento ambiental
- Facilita o acesso a dados publicos sobre objetos orbitais utilizados em observacao da Terra

### ODS 17: Parcerias para os Objetivos
- Utiliza dados publicos e abertos do CelesTrak (orbits, elementos orbitais, informacoes SOCRATES)
- Promove colaboracao atraves do compartilhamento de dados nao proprietarios
- Integra padroes internacionais de notacao orbital (elementos Two-Line Element)
- Encoraja o desenvolvimento de solucoes baseadas em dados abertos

## Autores

- ***566337*** - Maria Eduarda Sousa Acyole De Oliveira

- ***563359*** - Arthur Marcio de Barros Silva

- ***562291*** - Gabriela Abdelnor Tavares

- ***566407*** - Matheus Goes Da Silva

- ***562680*** - Mayke Costa Santos

Projeto desenvolvido para fins academicos.
