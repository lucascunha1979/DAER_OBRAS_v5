
# Painel de Obras DAER com Coordenadas, Densidade e Bolhas

Este pacote contém um painel estático pronto para publicação no GitHub Pages.

## Arquivos principais

- `index.html`: painel principal.
- `obras_daer_tratadas.csv`: base tratada no nível da obra/contrato.
- `obras_daer_municipios_rateados.csv`: base expandida por município.
- `obras_sem_coordenadas.csv`: obras sem latitude/longitude.
- `rs_municipios.geojson`: malha municipal usada no mapa.
- `municipios_sem_correspondencia_no_geojson.csv`: diagnóstico de municípios sem correspondência no mapa.

## Metodologia

Contratos com mais de um município foram separados em linhas municipais individuais.
Para o mapa municipal foram criadas três métricas:

1. `valor_rateado_municipio`: divide o valor pelo número de municípios envolvidos.
2. `valor_integral_envolvido`: atribui o valor integral a cada município envolvido.
3. `qtd_obras`: conta o número de obras/contratos em que o município aparece.

Quando a obra possui latitude e longitude, ela pode aparecer como ponto simples, bolha proporcional ao valor ou camada de densidade por quantidade/valor.
Obras sem coordenada continuam aparecendo pelo município, mas não como ponto.

Data de geração: 15/06/2026 17:03
Data de referência: 15/06/2026
