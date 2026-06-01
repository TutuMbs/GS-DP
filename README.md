# Orbital Guardian

Aplicacao educacional para rastreamento orbital e alertas de aproximacao entre satelites usando fontes publicas sem cadastro.

## Fontes usadas

- CelesTrak GP/OMM CSV: `https://celestrak.org/NORAD/elements/gp.php?GROUP=starlink&FORMAT=csv`
- CelesTrak SOCRATES: `https://celestrak.org/SOCRATES/table-socrates.php?NAME=,&ORDER=MINRANGE&MAX=50`

## Como rodar

Versao web:

```bash
python app.py
```

Depois abra:

```text
http://127.0.0.1:8000
```

Versao simples para apresentar em sala:

```bash
python projeto_faculdade.py
```

## O que o app faz

- Baixa dados orbitais publicos do CelesTrak.
- Mapeia satelites em uma visualizacao orbital 3D.
- Propaga orbitas com uma aproximacao Kepleriana a partir dos elementos GP/OMM.
- Compara pares de satelites e cria alertas por distancia minima.
- Consulta o SOCRATES para mostrar conjuncoes publicas reais como referencia.

## Estruturas de dados na versao simples

- Lista: guarda os satelites carregados do CSV.
- Dicionario: busca satelites pelo NORAD ID.
- Tupla: representa posicoes 3D no formato `(x, y, z)`.
- Matriz/lista de listas: guarda as posicoes em cada horario analisado.
- Fila de prioridade: ordena alertas pela menor distancia.

## Limite tecnico

Este projeto e para fins academicos. Operacoes reais de prevencao de colisao exigem SGP4 validado, covariancia, telemetria do operador e analise oficial de conjuncao.
