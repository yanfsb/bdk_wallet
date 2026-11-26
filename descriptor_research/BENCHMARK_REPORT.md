# Descriptor metadata: resultados da run release-aligned

## Metodologia e proveniência

Run no port baseado em `bdk_wallet 3.2.1` (`1e3fedf6111cca5c8f6c350294832661c4e0b6ed`) e `bdk_chain 0.23.4` (`5dc6e959379982a1661e8f57c3ee7af334627ca5`). Código da run: wallet `782ece5dbf1e0e314f3760bff5a458ed40d2bf14`, chain `8ce24550f48f3818fa33cc73780c67e730b34f97`.

- Data/run ID: `20261126T011956Z`.
- Host observado: Apple M4 Pro, macOS ARM64 (`aarch64-apple-darwin`).
- Toolchain: rustc/cargo 1.96.0.
- Perfil: `bench` otimizado.
- Criterion: 0.5.1; warm-up 5 s, alvo de medição 300 s, 10 amostras.
- Lockfile SHA-256: `eaf6e6232c3b0306e793896dd6baf2fe82027de95b5ff21a5c5529b3d67d9143`.
- Comando usado:

```sh
CRITERION_HOME="$PWD/descriptor_research/target/runs/20261126T011956Z/criterion" \
  cargo bench --manifest-path descriptor_research/Cargo.toml \
  --bench descriptor_metadata -- \
  --warm-up-time 5 --measurement-time 300 --sample-size 10
cp descriptor_research/target/recovery-density-structure.csv \
  descriptor_research/target/runs/20261126T011956Z/
```

Criterion emitiu estimates para os 36 casos. Em alguns casos caros avisou que o alvo de 10 amostras demandaria mais de 300 s; ainda assim escreveu os resultados desses casos. As tabelas abaixo usam o `mean.point_estimate` e intervalos de confiança de 95% gravados nos arquivos Criterion. Os resultados completos por caso, inclusive intervalos, estão em `results/20261126T011956Z/comparison.csv` (versionado). O Criterion bruto fica localmente em `target/runs/20261126T011956Z/criterion/`.

## Experimento `restore/tail`

O timer exclui a criação do indexer e mede somente a restauração. A tabela compara a média histórica e a média do port, mantendo as unidades apresentadas.

| `LR` | Sparse histórico | Sparse port | Dense histórico | Dense port |
|---:|---:|---:|---:|---:|
| 100 | 80,4 µs | 87,9 µs | 5,61 ms | 8,65 ms |
| 500 | 55,4 µs | 87,0 µs | 27,74 ms | 42,94 ms |
| 1.000 | 54,9 µs | 86,2 µs | 55,72 ms | 87,44 ms |
| 5.000 | 55,8 µs | 87,7 µs | 279,97 ms | 436,03 ms |
| 10.000 | 55,8 µs | 87,6 µs | 558,11 ms | 877,46 ms |
| 50.000 | 56,0 µs | 87,3 µs | 2,804 s | 4,443 s |

A materialização estrutural sparse/dense foi preservada: a restauração sparse permanece praticamente independente de `LR` para cardinalidade fixa; a operação dense cresce com o intervalo revelado. Isso mede tempo de restauração, não tamanho em bytes nem número de derivações criptográficas instrumentadas.

## Experimento `recovery/density`

O timer inclui wallet nova, aplicação de metadata ou discovery sequencial, consultas ao history sintético e aplicação dos outputs. Ambos os métodos recuperam todos os outputs nos casos `gap_bounded` medidos.

| Densidade bounded | Metadata histórico → port | Stop-gap histórico → port | Stop-gap / metadata histórico → port |
|---:|---:|---:|---:|
| 10% | 0,575 → 0,894 s | 10,048 → 15,643 s | 17,46× → 17,50× |
| 25% | 1,412 → 2,254 s | 10,013 → 16,119 s | 7,09× → 7,15× |
| 50% | 2,913 → 4,480 s | 10,211 → 15,674 s | 3,51× → 3,50× |
| 75% | 4,283 → 6,647 s | 10,204 → 15,757 s | 2,38× → 2,37× |
| 100% | 5,783 → 8,882 s | 10,254 → 16,091 s | 1,77× → 1,81× |

Na run do port, metadata examinou respectivamente 10.001, 25.001, 50.001, 75.001 e 100.001 scripts em 10–100%; stop-gap examinou 100.011 em cada caso. Os CSVs estruturais histórico e release-port são **byte idênticos**, SHA-256 `151a64ea612c5942924138d84984bac65f0d53029b0bc16ad8a1ccd7155296a2`.

`gap_unconstrained` continua sendo um teste de comportamento parcial: metadata recupera os índices explicitamente listados, enquanto stop-gap encerra antes do último índice usado para densidades 1–75%. Esses tempos não são speedups equivalentes. A 100%, os perfis têm a mesma distribuição e não são experimentos independentes.

## Comparação com a run histórica

Os estimates do release-port são aproximadamente 1,5–1,6× mais lentos em tempo absoluto para ambas as estratégias. Em contrapartida, as razões stop-gap/metadata permanecem muito próximas nos casos bounded completos. Isso é consistente com um deslocamento comum de ambiente/toolchain/dependências, mas **não demonstra sua causa**.

Os resultados históricos estão preservados em `../../../old-unpinned/bdk_wallet/descriptor_research/target/runs/20261014T211640Z/criterion`. Há 36 IDs com estimates `base` e `new`; os `mean.point_estimate` desses dois conjuntos coincidem nos 36 casos. O relatório histórico diz que houve uma rodada de 5/300/10. Porém, a documentação do pipeline identifica o código `ff60f57d`, commit de 2026-10-17, enquanto os arquivos da run são datados de 2026-10-14. A origem exata do código e da execução histórica, portanto, não é verificável. Use a comparação como **histórica e direcional**, não como prova causal ou comparação rigidamente controlada antes/depois.

## Conclusão e limites

Neste workload sintético, a restauração via metadata continua substancialmente mais rápida que discovery stop-gap quando ambos recuperam todo o conjunto: cerca de 17,5× a 10% até 1,8× a 100%. A preservação dessas razões após o port é o resultado comparativo mais útil; a diferença nas escalas absolutas não deve ser atribuída ao port sem uma run histórica com proveniência equivalente.

Isto demonstra o custo de **restaurar o snapshot fornecido** e de consultar um histórico local sintético. Não demonstra recuperação geral, descoberta de atividade omitida do snapshot, full scan em backend real, custo de transporte/produção da metadata, uso de uma wallet real, nem desempenho de rede. O resumo CSV versionado fica em `results/20261126T011956Z/`; samples/plots brutos do Criterion permanecem localmente sob `target/runs/20261126T011956Z/`. A árvore histórica não foi modificada.
