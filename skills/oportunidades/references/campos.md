# O que a leitura das oportunidades devolve

Os campos de `veeras_oportunidades`, por visão, e como dizer cada um a ela. Datas vêm no formato longo: diga dia e mês. Campo vazio quer dizer que não há o dado, nunca zero. Se a ferramenta trouxer um campo que não está aqui, use a descrição da própria ferramenta.

Paginação: `abertas` vem 10 por vez e `minhas` vem inteira; `inscricoes`, `inscritas` e `convidados` aceitam `tamanho` de 1 a 30. Para continuar, mande o `proximo` da resposta como `cursor`, na mesma visão e na mesma oportunidade.

## `abertas`: as públicas de outros membros

| Campo | Como dizer |
|---|---|
| `oportunidade` | Um nome curto com quem publicou ("oportunidade de @x"), não o título; o título está na Página. O id fica com você. |
| `de` | Quem chama: uma marca ou uma creator. |
| `arroba` | O arroba de quem publicou. Pode vir vazio: diga "uma marca" ou "uma creator". |
| `pagina` | O link da Página da oportunidade, para ela abrir. |
| `publicada_em` | Desde quando está aberta. |
| `prazo_inscricao` | Até quando aceita inscrição. Vazio: sem prazo. |
| `vagas` | Quantas escolhidas ainda cabem. Vazio: sem limite. Zero: cheia. |
| `minha_inscricao` | Se ela já se inscreveu ali: ativa, escolhida ou retirada (desistiu e pode voltar). Vazio: ainda não. |

## `minhas`: as que ela publicou

| Campo | Como dizer |
|---|---|
| `estado` | Rascunho (ainda não publicada), publicada ou encerrada. |
| `modo` | Pública (aberta a qualquer pessoa e na lista da Veeras) ou privada (só convidados). |
| `pagina` | O link da Página. A privada só abre para quem ela convidou. |
| `aceita_inscricoes` | Se está recebendo inscrições agora. |
| `motivo_sem_inscricao` | Por que não está recebendo: ainda não publicada, encerrada, prazo vencido, vagas cheias ou o Instagram dela desconectado. Diga em palavras. |
| `inscricoes_ativas` | Quantas inscrições estão de pé. |
| `escolhidas` e `maximo_escolhidas` | Quantas ela já escolheu e o máximo (vazio: sem máximo). |
| `prazo_inscricao`, `publicada_em`, `encerrada_em` | As datas. |

Vêm até 20, inclusive rascunhos, as não encerradas primeiro. Com 20, a resposta traz uma `nota`: encerradas mais antigas podem ficar de fora.

## `inscricoes`: onde ela se inscreveu

| Campo | Como dizer |
|---|---|
| `inscricao` | A inscrição, com um nome legível. |
| `oportunidade` | Só o id. Quem publicou não vem nesta leitura: para saber, procure o id em `abertas` ou peça ao agente. |
| `estado` | Ativa (esperando), escolhida (seguiu para conversar), retirada (ela desistiu) ou recusada (quem publicou recusou; é definitivo ali). |
| `inscrita_em` e `escolhida_em` | As datas. |

## `inscritas`: quem se inscreveu numa oportunidade dela

Vem `total` e `assinantes` (quantas assinam a Veeras), assinantes primeiro. Contam só as inscrições ativas e escolhidas.

- **Com plano** (`revelado: true`): cada linha tem a `inscricao` com o arroba como nome, o `estado` e se é `assinante`. Um nome "perfil com a conexão pausada" é alguém que desconectou ou trocou o Instagram.
- **Sem plano** (`revelado: false`): cada linha é um cartão anônimo, com uma `nota` dizendo isso. O cartão traz o `estado`, se é `assinante`, o tema, a região ampla, a faixa de seguidores e o desempenho relativo, quando há. O tema vem como uma chave curta: diga em palavras ("moda", "beleza"). A região é o estado, a região do país ou "exterior"; perfil grande vem sem região, de propósito. O desempenho relativo é de 1 a 4: o quarto do alcance entre membros com medida, 4 o de cima. A `ref` e a `versao` servem só ao agente; nunca as mostre como se fossem um nome.

Se a lista mudar entre uma página e outra (alguém se inscreveu ou assinou), `total` ou `assinantes` mudam: leia do começo.

## `convidados`: quem foi convidado numa oportunidade dela

- **Com plano** (`revelado: true`): `convidadas` traz uma linha por arroba, com quantos `convites` e se ao menos um deles foi avisado (`avisada`). `sem_arroba_visivel` conta quem foi convidado sem arroba que ela possa ver, e quantos desses foram avisados.
- **Sem plano** (`revelado: false`): só o `resumo`, com o total, quantos foram avisados e as contagens por tema, faixa de seguidores e região. Convite de fora, sem dado do perfil, entra só no total. Mostre as contagens em palavras.

## Recusas

- Oportunidade que não é dela ou não existe: a recusa manda ver as dela em `minhas`.
- Toda recusa diz o que fazer e quando tentar de novo. Repasse isso a ela.
