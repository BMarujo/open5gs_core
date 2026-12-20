# Pendente: expiração de peers PFCP descobertos dinamicamente

Nota de 11 de novembro de 2026. **Trabalho futuro; ainda não implementado.**

## Limitação atual

Quando a SMF deteta que uma UPF deixou de responder, invalida e liberta os
metadados aprendidos dessa UPF, incluindo as relações UPF → DNN. Contudo,
conserva o registo do peer e continua a tentar a associação sem limite total
de tentativas ou de duração. A ausência do mapping não significa que o objeto
do peer tenha sido removido.

O mecanismo de retries já existia no Open5GS para peers ativos. A nossa
correção de recuperação estendeu-o a peers inicialmente passivos que já tinham
estado associados, mas não acrescentou uma política de expiração para peers
dinâmicos. Por isso, desinstalar uma UPF pode deixar retries e warnings
indefinidamente. A SMF não recebe o evento Kubernetes/Helm de remoção da UPF;
observa apenas a sua indisponibilidade por PFCP.

## O que deve ser tratado depois

- Distinguir peers configurados estaticamente dos descobertos dinamicamente,
  incluindo os que tenham ambas as origens.
- Definir uma política configurável de recuperação e expiração dos peers
  exclusivamente dinâmicos: prazo, periodicidade dos retries e eventual backoff.
  Ainda não está escolhido um valor por omissão.
- Após expirar esse prazo, parar os retries e remover o peer de forma segura.
  A remoção deve considerar timers, transações, sessões e outras referências,
  incluindo a posição guardada pelo seletor. Não basta libertar o objeto
  diretamente no callback do timer.
- Preservar o comportamento intencional dos peers estáticos e a política legacy
  de seleção. Este trabalho não deve introduzir seleção estrita da etapa 4B.
- Permitir que uma nova associação válida recrie o peer expirado e reaprenda
  as suas DNNs, sem reiniciar a SMF. Deve ser seguro também quando a UPF regressa
  durante a expiração.
- Registar claramente nos logs a invalidação dos mappings, a recuperação e a
  remoção definitiva do registo local do peer.

## Critérios mínimos de validação

1. UPF dinâmica removida: mappings invalidados no timeout; retries terminam e
   o registo do peer é removido quando a política e o estado o permitem.
2. Falha temporária: retorno antes da expiração recupera associação e mappings.
3. Retorno após expiração: novo Setup recria o peer e novas sessões podem usá-lo.
4. Peers estáticos ou com ambas as origens não são removidos como se fossem
   exclusivamente dinâmicos.
5. Expiração com transações, sessões em cleanup ou mensagens atrasadas não causa
   referências inválidas, crashes ou utilização de metadados antigos.
6. Ciclos repetidos de criação/remoção com diferentes peers não acumulam registos
   expirados; sessões e seleção nas outras UPFs continuam a funcionar.

Esta nota regista a pendência. Não altera o comportamento do core.
