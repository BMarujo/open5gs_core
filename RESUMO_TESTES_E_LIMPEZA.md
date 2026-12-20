# Os testes do Open5GS: o que demonstraram e o que podes apagar

Inventário de 10 de novembro de 2026. Este documento resume os resultados; não
exige ler os relatórios técnicos em `docs/design`.

## Precisas de guardar estas pastas?

**Para executar o core, não precisas das 16 pastas de resultados.** O código
está nos repositórios, a imagem está publicada e os clusters executam essa
imagem. Também consigo continuar a trabalhar no código sem essas pastas.

Elas ocupam **cerca de 8,2 GiB** e guardam provas: logs, pacotes, configurações,
medições, comandos, compilações e algumas cópias de segurança. Os testes novos
não substituíram os antigos; por isso também encontras falhas já corrigidas.

Verifiquei os volumes dos containers Docker locais: nenhuma destas pastas de
resultados está montada nos containers ativos. O volume persistente MongoDB da
emulação está dentro de `open5gs_k8s/experiments/containernet-k3s-topology/data`.
**Esse diretório de dados pertence à instalação; não é uma pasta de testes a limpar.**

Se apagares os resultados, perdes a possibilidade de voltar a abrir aqueles
pacotes, recalcular aquelas estatísticas e investigar exatamente aquela execução.
Os dois resumos não substituem essa evidência bruta.

## O que significa cada resultado

- **PASS:** passou o teste descrito, nas condições indicadas.
- **FAIL:** a tentativa falhou; pode ter sido um bug, uma expectativa errada do
  teste ou um problema do ambiente. A coluna seguinte explica a distinção.
- **INCONCLUSIVE:** houve medições, mas não demonstram a equivalência pretendida.
- **NOT RUN:** não foi executado. Não conta como sucesso nem como falha.

## Inventário das 16 pastas

Todos os nomes abaixo são diretórios diretamente em `~/`. Os tamanhos são
aproximados. Cada linha descreve aquela execução histórica, não todos os testes
da versão atualmente instalada.

| Pasta | Tamanho | O que demonstrou / resultado |
|---|---:|---|
| `open5gs_stage3_results_20261008` | 3,7 MiB | **PASS:** a UPF anuncia pools/DNNs e a SMF recebe e guarda a informação; associação iniciada de ambos os lados. Inclui 15 testes de configuração e estabilidade do `pool_id`. Ainda não ligava a informação ao seletor nem provava uma sessão UE completa. |
| `open5gs_stage4a_results_20261011` | 5,5 MiB | **PASS:** o seletor real usa DNNs aprendidos sem mapping estático; 14 cenários de seleção, precedência, rotação e fallback. Exercitava objetos de sessão da SMF, sem estabelecer uma PDU completa com NAS e tráfego UE. |
| `open5gs_stage5_results_20261011` | 427 MiB | **MISTO:** sessões completas e tráfego passaram, mas o retorno de uma UPF revelou um bug: o mapping recém-aprendido podia voltar a ser invalidado. Foi corrigido depois. Também demonstrou que pools incompatíveis podem permitir estabelecimento mas falhar no tráfego. |
| `open5gs_dnn_restart_results_20261104` | 406 MiB | **PASS após correção:** resolveu a invalidação indevida após restart. Novas sessões voltam a alternar C/B depois de C regressar e continuam a funcionar após o heartbeat seguinte. Dados nas UPFs A/B também foram verificados. |
| `open5gs_asymmetric_pfcp_results_20261104` | 0,3 MiB | **BUG REPRODUZIDO:** com perda de respostas de heartbeat num sentido, a SMF podia ficar sem associação mesmo quando os heartbeats voltavam. Era um diagnóstico com um peer independente, não um teste completo com UE. A correção está na pasta seguinte. |
| `open5gs_pfcp_recovery_results_20261104` | 539 MiB | **PASS após correções:** SMF/UPF reais voltam a negociar associação após perda assimétrica; os mappings e novas sessões recuperam. Corrigiu também a libertação de eventos num caminho de erro. A expectativa histórica de sobrevivência de uma sessão após timeout na UPF foi revista com o merge oficial de novembro. |
| `open5gs_cluster_results_20261104T154429Z` | 223 MiB | **PASS final no Kubernetes físico:** 13 sessões positivas, primeira UPF correta e zero retries PFCP nessas sessões; adição e retorno de UPFs sem reiniciar a SMF nos casos dinâmicos. As outras NFs ainda eram 2.7.7. Falhas intermédias de rollout/ambiente foram preservadas. |
| `open5gs_version_audit_20261105T142126Z` | 23 MiB | **PASS final:** alinhou as outras nove NFs com Gradiant 2.8.0; seis UEs novos passaram autenticação, sessão e tráfego. As primeiras tentativas falharam por endpoints/caches antigos, resolvidos no ambiente. |
| `open5gs_containernet_dnn_results_20261108T073927Z` | 514 MiB | **PASS no K3s/Containernet:** 12 sessões positivas, 57 verificações de tráfego até às três DNs, zero retries PFCP positivos; B/C voltam à rotação após retorno de C. Verificou também ausência de restart da SMF e o caso negativo com fallback legacy. |
| `open5gs_final_review_20261108T154719Z` | 1 671 MiB | **PASS final:** revisão do conjunto, compilação, testes de memória, codec e integração. Encontrou e corrigiu rejeição indevida de extensões válidas em IEs PFCP. A regeneração do codec e os 28 caches coincidiram. A revisão, por si só, ainda não publicava essa correção. |
| `open5gs_ipv6_slice_results_20261108T171514Z` | 675 MiB | **PASS local:** sessões IPv6 e dual-stack, tráfego IPv6 até ao gateway e testes existentes de slices, com aprendizagem desligada e ligada. Não prova seleção por restrições de slice anunciadas via PFCP nem tráfego IPv6 até uma DN externa. |
| `open5gs_perf_comparison_results_20261108T175906Z` | 808 MiB | **PASS no cenário limitado a 50 Mbit/s:** comparação original/nosso core com QoS igual, dez sessões e 40 medições TCP/UDP. Inclui build, publicação e rollout da imagem `384a54f4d9a0`. Não era um teste de capacidade máxima. |
| `open5gs_multiue_unshaped_results_20261108T222927Z` | 65 MiB | **PASS no critério de desempenho declarado:** quatro UEs simultâneos, sem TC, 40 sessões e 80 medições TCP. Um piloto UDP sem limite esgotou memória dos simuladores no core original; não existe uma comparação válida de UDP ilimitado. |
| `open5gs_singleue_unshaped_results_20261109T034153Z` | 726 MiB | **Funcional PASS; desempenho INCONCLUSIVE:** um UE, um fluxo TCP, sem TC, cinco pares e vinte medições. A variabilidade impediu demonstrar equivalência estatística. Inclui recuperação da emulação e backup MongoDB. |
| `open5gs_upstream_audit_20261109T181850Z` | 13 MiB | **ANÁLISE:** examinou os 155 commits oficiais então disponíveis, os conflitos e os riscos de integração. Não fez merge, compilação do merge ou rollout. |
| `open5gs_upstream_merge_results_20261110T031011Z` | 2 252 MiB | **Funcional PASS após merge de 157 commits:** compilação, cinco suites, ASan/UBSan sem supressões, codec, NAS/EPC, recuperação, IPv6/slices, nova matriz K3s de 12 sessões/57 checks e smokes físicos. Publicou a imagem atual. O comparativo de throughput ficou INCONCLUSIVE no UL e PASS no DL. Inclui backup MongoDB e os resultados finais. |

As fases iniciais de desenho/codec não têm uma pasta própria neste inventário de
`~/`; a revisão final e o merge voltaram a verificar o codec.

## O que os testes de throughput dizem, sem misturar versões

Nas primeiras três linhas, «original» significa a base oficial pré-feature
`2c80f8f2ba9d`, comparada com a nossa versão `384a54f4d9a`.
Na última linha, comparam-se **o nosso core anterior e o nosso core após merge**.

| Comparação TCP | UL anterior → novo | DL anterior → novo | Conclusão |
|---|---:|---:|---|
| Original/nosso, 1 UE, acesso de 50 Mbit/s | 44,697 → 44,705 | 44,670 → 44,670 | PASS nas condições limitadas pela rede. |
| Original/nosso, 4 UEs, sem TC; agregado | 390,053 → 389,650 | 444,599 → 437,856 | PASS no intervalo de equivalência de ±10% definido antes do teste. |
| Original/nosso, 1 UE, sem TC | 392,219 → 375,964 | 402,554 → 431,753 | INCONCLUSIVE: intervalos estatísticos demasiado largos. |
| Pré/pós-merge, 1 UE, sem TC | 372,779 → 342,763 | 350,260 → 362,250 | UL INCONCLUSIVE; DL PASS. Apenas três pares. |

Valores médios em Mbit/s no recetor. «Sem TC» significa remover temporariamente
as limitações artificiais de rede; o portátil, a CPU e os simuladores continuam
a ter capacidade finita. Os perfis TC foram repostos depois dos testes.

**Não demonstrámos igualdade exata de throughput nem ausência absoluta de bugs.**
O último teste também não demonstrou equivalência no UL. As sessões, a seleção
e os parâmetros QoS passaram nas verificações realizadas.

## Porque há FAILs que já não representam um bug atual

Guardámos o teste que revelou o defeito e a repetição após a correção, além de
falhas de captura, análise e ambiente. Um ficheiro com FAIL não descreve
necessariamente o código atual.

No merge, um teste antigo esperava que a sessão sobrevivesse ao timeout da UPF.
O upstream passou a apagar esses contextos: o teste foi corrigido para verificar
remoção, reaprendizagem e novas sessões. A correção oficial foi mantida.

O caso sem DNN compatível é outro exemplo: observar fallback e rejeição da
sessão pode ser o resultado esperado do teste legacy, não um sucesso de tráfego.

## Limpeza: o que guardar e o que é dispensável

**Mantém os repositórios `open5gs_core`, `open5gs_k8s`, `5g-charts` e o ambiente
`containernet`, além dos teus restantes projetos.** São diferentes dos resultados.
Mantém também os dados persistentes da instalação dentro de `open5gs_k8s`.

Podes conservar os dois resumos e eliminar os resultados depois de decidires
o que queres arquivar. Distingue estas três categorias:

1. **Provas:** para defender os números ou investigar anomalias, arquiva as
   comparações de desempenho e o último merge. Apagar parte de um bundle impede
   validar o seu `SHA256SUMS` completo.
2. **Compilação:** a revisão final contém `open5gs-dnn-toolchain-image.tar`
   (~295 MiB) e fontes das dependências. O toolchain também existe no Docker
   local. Uma cópia independente permite conservá-lo se depois limpares o Docker;
   a imagem pública de runtime não substitui o compilador.
3. **Backups:** `singleue_unshaped` e `upstream_merge` contêm
   `mongodb-before-recovery.tar`, cópias da base persistente antes de recuperar
   a emulação. Não são apenas logs sintéticos. Guarda-as noutro local se quiseres
   poder recuperar aquele estado; a base ativa não depende desses backups.

Existe uma dependência entre arquivos: `upstream_merge/auxiliary-images.tar` é
um link para `singleue_unshaped/auxiliary-images.tar`. Se conservares o primeiro
bundle mas apagares o segundo, esse link deixa de funcionar. Uma cópia autónoma
do bundle deve incluir o conteúdo apontado por esse link.

A pasta adicional `open5gs_core_upstream_20261110T031011Z` (~171 MiB) é uma
**worktree Git temporária**, não outro teste nem a instalação ativa. O trabalho
está integrado em `main`; estava limpa no inventário. Para a remover, usa o Git,
depois de confirmar que continua sem alterações locais:

```sh
git -C ~/open5gs_core_upstream_20261110T031011Z status --short
git -C ~/open5gs_core worktree remove ~/open5gs_core_upstream_20261110T031011Z
```

Apagar pastas de resultados não apaga as imagens e caches do Docker. Os
checkpoints privados dos antigos nós Containernet também vivem no Docker; a sua
eventual limpeza é uma operação separada. Não é necessário fazer uma limpeza
global do Docker para organizar estes resultados.

**Nesta entrega apenas foram escritos os resumos; não foi apagada nenhuma pasta.**

O desenho da implementação está em [RESUMO_IMPLEMENTACAO_DNN.md](RESUMO_IMPLEMENTACAO_DNN.md).
