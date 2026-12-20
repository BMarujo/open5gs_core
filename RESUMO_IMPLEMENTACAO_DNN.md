# Como implementei a aprendizagem dinâmica de DNNs

Estado documentado em 10 de novembro de 2026. Este é o resumo para compreender
a implementação sem ler código C nem os relatórios de desenho.

## A ideia central

**A UPF anuncia as DNNs dos seus pools; a SMF guarda essa informação em memória
e usa-a ao escolher a UPF para uma nova sessão.** Deixas de ter de repetir
manualmente, na SMF, a lista de DNNs de cada UPF.

Exemplo: B e C suportam `edge1`; A suporta `internet`. B/C anunciam `edge1`
quando se associam à SMF. Um pedido novo para `edge1` pode ser encaminhado para
B ou C pelo seletor existente, sem um mapping estático por peer na SMF.

```text
Configuração da UPF: pool + DNN + identidade estável
                         ↓
Anúncio na associação PFCP, pela interface N4
                         ↓
SMF valida e guarda capacidades desse peer em memória
                         ↓
Nova sessão pede uma DNN → seletor consulta essas capacidades
                         ↓
SMF envia o pedido de criação de sessão PFCP para a UPF escolhida
```

Não foi criado um serviço de descoberta separado. A descoberta aproveita o
protocolo PFCP que SMF e UPF já utilizavam para comunicar.

## 1. O que a UPF anuncia

A UPF lê as entradas de sessão/pool que já tem configuradas. Quando a opção de
anúncio está ligada, envia a informação no **PFCP Association Setup Request**,
se iniciar a associação, ou no **Setup Response**, se a SMF iniciar.

O anúncio usa **UE IP Address Pool Information, IE 233**, que inclui identidade
do pool, DNN e família IPv4/IPv6. O recetor também conserva restrições de slice.

| Configuração nova | Para que serve |
|---|---|
| UPF: `pfcp.advertise_ue_ip_pools: true` | Ativa o anúncio. |
| UPF: `pool_id` em cada pool anunciado | Dá uma identidade explícita e estável ao pool. |
| SMF: `pfcp.learn_upf_dnn: true` | Ativa a utilização dos DNNs aprendidos. |

As duas opções de ativação são independentes e estão desligadas por omissão no
código. Os nossos deployments ativam-nas explicitamente.

O `pool_id` vem do YAML e mantém-se após restart, mudança de IP ou reordenação
das entradas. Alterá-lo muda a identidade anunciada. Não criámos um detetor que
adivinhe se duas configurações representam o mesmo pool.

**Este anúncio não transporta o CIDR completo do pool.** Um ID é uma identidade,
não uma descrição dos endereços nem uma prova de que o tráfego funciona.
A aprendizagem acontece em Setup; não implementámos hot reload nem atualização
dos mappings através de PFCP Association Update.

## 2. O que tive de corrigir no protocolo

O codec é a parte que transforma estruturas do programa em bytes PFCP e faz o
caminho inverso. Corrigi os tipos, a organização dos elementos dentro do IE 233
e as repetições permitidas. Corrigi também o gerador e os seus caches, para que
regenerar o código não apagasse as correções.

O recetor verifica comprimentos e limites antes de ler os dados. Distingue:

| Informação recebida | Tratamento essencial |
|---|---|
| Mensagem estruturalmente malformada ou requisitos obrigatórios inválidos | Trata o erro protocolar; não publica um mapping como se a negociação tivesse tido sucesso. |
| Informação opcional desconhecida ou inutilizável | Pode ignorar essa informação sem rejeitar automaticamente a associação inteira. |
| Grupos independentes válidos junto de grupos opcionais defeituosos | Pode aproveitar os grupos válidos, mantendo o estado de validação. |
| Capacidade válida mas não utilizável pelo nosso seletor | Pode manter a associação sem usar essa capacidade para corresponder à DNN. |

Repetições permitidas são aceites; em campos únicos repetidos vale a primeira
ocorrência. IEs extensíveis toleram extensões válidas, lendo a parte conhecida.

Há limites locais de armazenamento: **16 grupos de pool por anúncio, 16 IDs por
grupo, 8 restrições de slice por grupo e 64 bytes por identidade recebida**. São
limites do perfil implementado, não limites de UEs, de UPFs ou de bitrate, nem
máximos impostos pela norma. Um excesso não é silenciosamente truncado para
fabricar uma lista completa de capacidades.

A referência usada foi a **TS 29.244 V19.5.0, Release 19**. Isso define o âmbito
protocolar deste trabalho; não certifica todo o Open5GS como conforme a toda a Release 19.

## 3. Como a SMF guarda a informação

A SMF mantém uma cópia própria das capacidades de cada peer: DNN, identidades
de pool, família IP, restrições e validação. Ao procurar uma DNN, encontra as
UPFs que a anunciam. Não escreve esse mapping no YAML nem no MongoDB.

A cópia própria evita guardar referências a um pacote que será libertado. Uma
associação aceite substitui a informação anterior e liberta essa memória.

Também corrigi o percurso dos handlers: validação antes de enviar aceitação,
verificação do campo **Cause** nas respostas e respeito pelo sucesso/falha do
handler. Uma resposta rejeitada, não correlacionada ou obsoleta não pode dar
origem a uma associação ou capacidade anunciada como válida.

Um restart da SMF exige reaprendizagem por PFCP; os mappings não são persistentes.

## 4. Como o seletor usa o mapping

Alterei a comparação por DNN dentro do seletor existente. Configuração estática
e dados aprendidos ficam separados, com estas regras:

| Situação | Fonte usada para a comparação por DNN |
|---|---|
| Aprendizagem desligada | Configuração estática anterior. |
| Associação aceite sem IE 233 | Configuração estática disponível. |
| Capacidades aprendidas utilizáveis | Informação aprendida; não faz uma união automática com a lista estática. |
| Informação invalidada, não utilizável ou ainda indisponível | Não inventa uma correspondência aprendida nem recupera automaticamente o mapping estático. |

A família IP anunciada também participa nesta comparação. Com família explícita,
a capacidade tem de cobrir o tipo efetivo da sessão. A ausência dessa indicação
é tratada como informação desconhecida; não prova suporte dual-stack.

**A política legacy continua a permitir correspondência por DNN OU localização.**
Se não encontrar uma correspondência, continuam possíveis os fallbacks antigos,
incluindo round-robin de peers associados e o fallback final para o primeiro peer.
Portanto, não existe a garantia «nunca selecionar uma UPF incompatível».

Quando B e C anunciam a mesma DNN, o percurso cíclico existente pode distribuir
novas sessões pelas duas. Uma sessão ir para B depois de C regressar não prova
que C ficou excluída; os testes verificaram várias sessões e observaram C/B.

Os logs indicam DNN, fonte dos dados, motivo da escolha, associação e UPF,
distinguindo seleção por DNN aprendida de localização ou fallback.

## 5. O que acontece numa falha ou restart

Quando a **SMF deteta** indisponibilidade do peer, saída da associação ou um
restart relevante, invalida os metadados aprendidos. A limpeza depende dessa
deteção: não ocorre magicamente no instante em que um Pod se desliga.

Ao aceitar novo Setup, substitui os dados com o anúncio recebido. Corrigi um
bug nosso: um heartbeat atrasado podia apagar o mapping recém-aprendido. A SMF
passa a distinguir a associação atual das gerações e respostas antigas.

Na perda de heartbeats só num sentido, um peer inicialmente passivo podia ficar
sem renegociar. Corrigi a recuperação: peers previamente associados tentam Setup
novamente. Heartbeat não publica DNNs nem substitui Setup. Uma perda breve, sem
atingir o timeout, pode recuperar sem nova associação.

Na versão atual há ainda uma correção **do upstream oficial**: se a UPF declara
a SMF indisponível por timeout, elimina as sessões dessa associação. Depois do
retorno, a DNN pode ser reaprendida e novas sessões podem voltar à UPF, mas isso
não recupera os túneis antigos. Um pedido de retenção só pode preservar contextos
que ainda existem. Não há migração automática de sessões.

## 6. O que continuas a ter de configurar

A automatização remove a repetição do mapping DNN por peer na SMF. Continuam a
ser necessários os endereços/contacto PFCP, as DNNs e pools locais, subscrições,
permissões, slices aplicáveis e encaminhamento N3/N6.

**O allocator da SMF continua a atribuir os endereços como antes.** A aprendizagem
não cria um novo pool na SMF a partir do anúncio. UPFs com DNNs diferentes podem
usar pools diferentes; várias UPFs para a mesma DNN têm de conseguir servir os
endereços que a SMF lhes atribui. O IE 233 não permite comparar os CIDRs completos.
Testámos um caso incompatível que estabeleceu a sessão mas falhou no tráfego.

IPv6-only, dual-stack e testes existentes de slices passaram localmente.
**Não implementámos seleção por restrições de slice anunciadas**: esses grupos
ficam fora da correspondência DNN deste MVP. Os fallbacks continuam possíveis.

## 7. Desempenho, merge oficial e imagens

A nossa alteração de DNN trabalha no anúncio, associação e escolha de UPF. Não
introduziu um limitador de bitrate, um novo allocator ou um algoritmo novo de
encaminhamento dos pacotes de cada sessão.

Depois integrámos **157 commits oficiais até `5cb35ead2`**. Esses commits também
alteram outras partes do core: validação NAS/SBI, gestão de sessões, tabelas hash,
EIR e correções de recuperação. Assim, a versão atual inclui mais alterações do
que apenas a nossa feature DNN.

Uma correção oficial limita valores QoS exagerados pedidos pelo UE ao máximo
NGAP de **4 Tbit/s**, evitando overflow/aborts. Fica acima dos 10 Gbit/s dos
nossos testes e não impõe um limite de 50 Mbit/s.

Não podemos concluir que o throughput é sempre igual: o comparativo multi-UE
pré-merge passou o critério declarado, mas o teste mais recente de um UE ficou
inconclusivo no UL. Os números e os limites estão no outro resumo.

A imagem é construída em várias fases: **o Dockerfile compila o código e corre
testes**, depois copia os executáveis e bibliotecas para a imagem final. Não
precisas de compilar nos nós Kubernetes. A imagem contém os vários daemons do
Open5GS; cada Pod escolhe o daemon que executa.

Na última validação, SMF/UPF nos dois clusters usavam
`bmarujo/open5gs:dnn-8826ffb868a2`, digest
`sha256:4a4767caa0277315d6b7a0b7e1929cb73b955479583e460d2d35d720733e1cc1`.
As outras nove NFs mantinham Gradiant 2.8.0. A versão declarada do código continua
2.8.0; o tag da imagem identifica a revisão executável, não a Release da 3GPP.

## Onde ficaram as alterações

Mapa opcional de responsabilidades, sem ser necessário abrir o código:

| Área | Responsabilidade |
|---|---|
| `lib/pfcp/support`, caches e `message.[ch]` | Gerador e estruturas PFCP corrigidas. |
| `lib/pfcp/pool-codec.[ch]` | Leitura segura, comprimentos, repetições e classificação dos anúncios. |
| `lib/pfcp/association.[ch]` e `context.[ch]` | Anúncio, configuração, cópia própria das capacidades e limpeza. |
| `lib/pfcp/build.c`, `handler.c`, `path.c`, `xact.[ch]` | Construção das mensagens, validação e correlação das transações. |
| `src/smf/context.c` | Uso dos DNNs aprendidos pelo seletor legacy e logs da escolha. |
| PFCP FSM/receção de SMF, UPF e utilizadores SGW da biblioteca | Transições corretas, reassociação e libertação de dados/eventos. |
| `tests` e `docker/helm` | Testes, fixtures independentes e construção da imagem para Helm. |
| Repositório `open5gs_k8s` | Configurações, imagens fixadas, testes dos clusters e workaround operacional dos Services SBI. |

O workaround SBI evita endpoints antigos de Pods em nós físicos indisponíveis.
É uma medida do deployment, separada da aprendizagem DNN e do código PFCP.

**O âmbito concluído é o MVP 4A.** Seleção estrita 4B, API/SUPI, orquestração de
deployments, migração de sessões e descoberta automática de CIDRs não foram
implementadas. A evidência funcional é ampla, mas não é uma garantia de ausência
de bugs, de capacidade máxima ou de conformidade integral.

Os resultados e a limpeza estão em [RESUMO_TESTES_E_LIMPEZA.md](RESUMO_TESTES_E_LIMPEZA.md).
