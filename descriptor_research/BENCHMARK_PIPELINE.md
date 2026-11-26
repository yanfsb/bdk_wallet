# Pipeline do benchmark de descriptor metadata — releases estáveis

> Este documento acompanha a run release-aligned do branch `research/spk-benchmark-v2-wallet-3.2.1`. O código dos benchmarks e os limites de medição foram transplantados sem alterar as perguntas do experimento. Release pins e proveniência da run: [PORTING_REPORT.md](PORTING_REPORT.md).

## Escopo

O experimento mede dois custos diferentes:

1. **`restore/tail`** — restauração sparse versus dense de um `KeychainTxOutIndex`, quando a fronteira lógica e os índices com histórico de outputs já são conhecidos.
2. **`recovery/density`** — caminho existente de metadata versus descoberta sequencial stop-gap, sobre um histórico sintético em memória. O nome `recovery` é legado do harness: isto não mede recuperação genérica, reconciliação após o snapshot, sincronização de rede ou o custo de produzir/transportar metadata.

A metadata representa exatamente:

- `last_revealed`: maior índice de derivação logicamente revelado;
- `used_indexes`: índices cujos scripts receberam outputs em transações historicamente observadas.

`used_indexes` não significa UTXOs ainda não gastos e não inclui reservas temporárias criadas por `mark_used()`. A aplicação sparse restaura a fronteira, materializa o lookahead configurado e os scripts explicitamente conhecidos como usados. O contrato termina nesse snapshot; descobrir atividade omitida pelo snapshot é outro experimento.

## Releases e fontes

| Componente | Release / commit |
|---|---|
| `bdk_chain` | `chain-0.23.4`, `5dc6e959379982a1661e8f57c3ee7af334627ca5` |
| `bdk_wallet` | `wallet-3.2.1`, `1e3fedf6111cca5c8f6c350294832661c4e0b6ed` |
| `bdk_chain` port + sparse snapshot | `8ce24550f48f3818fa33cc73780c67e730b34f97` |
| `bdk_wallet` port source usado na run | `782ece5dbf1e0e314f3760bff5a458ed40d2bf14` |

`descriptor_research/Cargo.toml` aplica o `bdk_chain` e `bdk_core` locais do port release-based. O `Cargo.lock` fixa, entre outros, `bdk_chain 0.23.4`, `bdk_core 0.6.4`, `bdk_wallet 3.2.1`, `bitcoin 0.32.102`, `miniscript 12.3.8`, `criterion 0.5.1`, `rusqlite 0.31.0` e `sux 0.14.0`. Para a resolução local esperada, os worktrees `pinned/wallet-3.2.1` e `pinned/chain-0.23.4` ficam lado a lado. O segundo é o monorepo `bitcoindevkit/bdk`, não um repositório separado de `bdk_chain`; nele, `bdk_chain` e `bdk_core` estão em `crates/chain` e `crates/core`.

## Fluxo reproduzível

```text
configurar fixture determinística
        ↓
derivar SPKs e montar histórico de TxOuts sintéticos
        ↓
validar os dois caminhos fora do timer
        ↓
Criterion repete cada operação sobre estado novo
        ↓
Criterion grava estimates/samples/gráficos; o harness grava CSV estrutural
```

Preparação do descriptor/histórico, validações, inspeção do resultado e escrita do CSV não fazem parte das closures cronometradas. A medição usa `iter_batched` conforme o código existente; não misturar esses números com benchmarks que incluam setup ou usem outro `BatchSize`.

## Vocabulário e fixtures

| Símbolo | Significado |
|---|---|
| `LR` | `last_revealed`, fronteira lógica do snapshot |
| `R` | cardinalidade de `0..=LR`; `R = LR + 1` |
| `U` | quantidade de `used_indexes` |
| `L` | lookahead do indexer/wallet |
| `SG` | stop-gap: sequência de scripts sem atividade que encerra o caminho discovery |
| SPK | script pubkey derivado do descriptor em um índice |

Uma fronteira até `LR=30` significa 31 posições (`0..=30`), mas não significa que todos os 31 SPKs estejam materializados nem que o índice 30 teve output. Fronteira, uso, exame e materialização são métricas diferentes.

### `restore/tail`

```text
LR = 100, 500, 1.000, 5.000, 10.000, 50.000
L  = 20
used_indexes = [0, LR]
SG = 10 (fixture/contexto; não controla o restore)
```

- **Sparse:** `restore_keychain_state` recebe `LR` e os dois índices conhecidos. O indexer inicia com o lookahead configurado e materializa os índices usados.
- **Dense:** `reveal_to_target(LR)` revela a faixa em ordem, então `mark_used` registra os dois índices.
- **Timer:** indexer inicial e descriptor ficam no setup excluído; dentro do timer roda a restauração sparse ou a operação dense completa.

Esse é um microbenchmark de restauração do indexer. Não é stop-gap nem recuperação integral de wallet.

### `recovery/density`

```text
LR = 100.000
R  = 100.001
L  = 20
SG = 10
percentuais = 1%, 5%, 10%, 25%, 50%, 75%, 100%
U = ceil(R × percentual / 100)
```

A fixture cria uma activity sintética por índice usado: outpoint determinístico e `TxOut` de 5.000 sats com o SPK derivado. Ausência no mapa de histórico significa “sem atividade”. Não há transação completa, rede, servidor, bloco ou confirmação.

**`gap_bounded`:** índices aproximadamente uniformes, incluindo 0 e LR. A fixture só é viável quando `(U − 1) × SG >= LR`; em `LR=100.000`, `SG=10`, 1% e 5% permanecem `not_applicable`.

**`gap_unconstrained`:** índices `[0, 1, ..., U−2, LR]`; os grandes gaps podem encerrar stop-gap antes da atividade em LR. Recuperação parcial é o resultado esperado para esses casos, não uma falha do metadata.

Em 100%, os dois perfis contêm os mesmos índices `0..=LR`; não são observações independentes. Exemplo pequeno com `LR=30`, `U=4`, `SG=10`: bounded `[0,10,20,30]`; unconstrained `[0,1,2,30]`. Entre `a` e `b` usados há `b-a-1` posições vazias.

#### Caminho metadata

1. Cria uma wallet nova e sem persistência.
2. Aplica snapshot sparse (`LR` e `used_indexes`).
3. Constrói a request de sync do snapshot com SPKs conhecidos como usados.
4. Consulta o mesmo mapa de histórico para cada SPK solicitado e adiciona outputs encontrados.
5. Aplica o update à wallet e retorna o resultado.

#### Caminho stop-gap (discovery de referência)

1. Cria outra wallet nova e sem frontier importada.
2. Percorre os SPKs sequencialmente desde o índice zero.
3. Consulta o mesmo histórico; atividade zera o contador de vazios, ausência o incrementa.
4. Para ao atingir `SG` vazios consecutivos, aplica os outputs encontrados e retorna.

O scan medido não é forçado a `LR` pela fixture. `scan_stop_gap` usa os índices conhecidos apenas fora do timer para calcular o resultado esperado. Como a comparação usa history sintético, ela não executa `bdk_esplora`/`bdk_electrum` nem testa o full scan frontier-aware do cliente na release.

## Validação e métricas

Antes de cronometrar, `validate_case` confere os outputs esperados, scripts examinados, fronteira, quantidade de SPKs materializados e completude de ambos os resultados. Bounded exige stop-gap completo; unconstrained aceita o resultado parcial previsto. “Validação passou” significa que o algoritmo seguiu o cenário, não que toda recuperação ficou completa.

O CSV registra `LR`, `R`, `U`, densidade efetiva, `L`, `SG`, maior gap vazio, scripts examinados, outputs encontrados/faltantes, frontier final, SPKs materializados e completude. Essas contagens não equivalem a derivações criptográficas nem a bytes de memória.

Speedup só é interpretação válida entre caminhos que recuperam o mesmo conjunto de outputs. Em particular, não comparar metadata completo com stop-gap incompleto como aceleração equivalente.

## Execução da run release-aligned

Run completa em `20261126T011956Z`, `CRITERION_HOME` separado:

```sh
RUN="descriptor_research/target/runs/20261126T011956Z"
CRITERION_HOME="$PWD/$RUN/criterion" \
  cargo bench --manifest-path descriptor_research/Cargo.toml \
  --bench descriptor_metadata -- \
  --warm-up-time 5 --measurement-time 300 --sample-size 10
cp descriptor_research/target/recovery-density-structure.csv "$RUN/"
```

A configuração default compilada em `main.rs` continua 1 s / 1 s / 10; a invocação histórica e esta run sobrescrevem o warm-up e o alvo de medição para 5 s e 300 s. O alvo é aproximado, não um limite rígido; Criterion avisou que alguns casos precisariam de mais de 300 s para completar o alvo de 10 amostras, mas escreveu estimates para os 36 casos.

A árvore dos resultados, CSV e comparação não substituem o output histórico. Ver [BENCHMARK_REPORT.md](BENCHMARK_REPORT.md) para a interpretação e proveniência.
