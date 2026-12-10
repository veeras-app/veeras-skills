# Restrições do pedido

Uma restrição é o que ela definiu que um nome não pode ter, por mais que o resto sirva ("nada de bebida alcoólica", "não quero quem divulga a concorrente"). Exigência é outra coisa: o que um nome precisa ter ("só quem mora em BH", uma faixa de seguidores); ela vai na busca, com `modo` `exige`, como o pedido dela aplicado, e quem a busca não devolve nunca esteve na seleção; a entrega diz quais filtros foram aplicados. Você pode sugerir uma restrição que o pedido parece pedir, mas ela só vale depois que ela confirmar. Teste as restrições na triagem, no lote inteiro, antes de gastar leitura com quem o material já põe fora do pedido.

Restrição é sobre o conteúdo publicado, nunca sobre quem a pessoa é: característica pessoal, declarada ou não, não tira ninguém (seção Limites desta skill).

## Como testar

1. Ache, em `veeras_dicionario_de_perfis`, a chave cuja pergunta em palavras responde à restrição. As famílias ajudam a procurar (`familia`): `fala_de` (assuntos), `publico`, `formato`, `seguranca_de_marca`, `marca`. Nunca adivinhe o nome.
2. Restrição não vai na busca: a busca tiraria o nome sem ela ver a prova. Teste-a aqui, na triagem, com a prova e a data, para quem a prova põe fora aparecer em "fora do pedido, a confirmar".
3. Na triagem, `veeras_ler_perfis` com o lote e `recorte: "respostas"` com as `chaves` da restrição traz só essas respostas, lado a lado. A chave pode ser o nome exato, um grupo (todas as respostas dele) ou um começo de chave, como `fala_de`.
4. Sem chave, procure no material de quem sobrou: `veeras_material_do_perfil` com `menciona` (um termo), `com_conta` (uma conta marcada ou citada) ou `parceria_paga`.
5. Ponha fora do pedido só com evidência de confiança razoável, com a restrição, a prova e a data. Dúvida não põe ninguém fora: o nome segue em investigação, com a lacuna, ou você confirma no material.

## As mais comuns

| Restrição ou exigência | Como testar | Cuidado |
|---|---|---|
| Conteúdo que ela não aceita junto da marca dela (bebida, aposta, política, o que ela disser) | A família `seguranca_de_marca` no recorte `respostas`; confirme o sinal que pesa no material, por `refs`. | Ausência de sinal não certifica. Diga quanto foi lido. |
| Já divulga um concorrente | Recorte `relacoes` (marcas divulgadas); material com `com_conta` = o concorrente; não dependa de `parceria_paga`, porque muita publi não leva o selo. | Se ela já disse que não quer quem divulgou o concorrente, a publi comprovada põe o nome fora do pedido. Se ela não disse, divulgar concorrente sozinho não põe: mostre a prova e a data e pergunte. O conflito comercial que o material público declara (dono, sócio, funcionário ou embaixador do concorrente) segue a mesma regra: fora do pedido se ela disse que não aceita; se não disse, mostre a prova e pergunte. |
| Cidade ou público que ela exige (exigência, não restrição) | Na busca, com `exige` nas colunas de cidade e UF ou nas chaves de `publico`; quem a busca não devolve nunca esteve na seleção, e a entrega diz o filtro. | Cidade do perfil não é cidade do público. Marcação de lugar é fato observado, não moradia. |
| Conta parada | Colunas de atividade (último post, posts por semana) no resumo. | Material antigo no grafo não prova conta parada: olhe a data do último post, não a idade da captura. |
| Conta institucional quando ela quer uma pessoa (ou o contrário) | O papel e as chaves de `formato` no resumo de triagem; a bio. | Loja, coletivo, revista e perfil de fã contam como institucional; diga qual. |
| Já abordado ou já recusado por ela | `excluir` na busca, com quem ela já viu ou recusou nesta conversa; quem já foi abordado está em `veeras_parcerias` (skill `acompanhar-parcerias`). | Por que ela recusou alguém antes, só o agente sabe: pergunte a ele, se isso importa. |
| Faixa de seguidores que ela disse (exigência, não restrição) | Coluna de seguidores na busca (`exige`); a entrega diz a faixa usada. | Só a faixa que ela disse. Máximo sem mínimo não ganha mínimo. |

## Fora do pedido, a confirmar

Guarde o arroba, a restrição dela, a prova e a data. Nenhum nome sai da seleção por decisão sua: na entrega, a lista "Fora do pedido, a confirmar" mostra cada nome com a restrição que a prova contraria e a data ("3 com publi da concorrente em 2026, com o link de cada uma; 2 sem post desde julho"), e ela confirma ou traz de volta quem quiser, numa resposta só para a lista inteira. Até ela responder, os nomes estão a confirmar, não removidos. Quem ela trouxer de volta segue o processo como os outros.
