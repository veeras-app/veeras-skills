# Traços que excluem

Um traço que exclui é o que tira um candidato da seleção, por mais que o resto sirva. Ela diz alguns ("nada de bebida alcoólica", "só quem mora em BH"); outros você propõe e confirma com ela antes de aplicar. Teste-os na triagem, no lote inteiro, antes de gastar leitura com quem vai sair.

## Como testar

1. Ache, em `veeras_dicionario_de_perfis`, a chave cuja pergunta em palavras responde ao traço. As famílias ajudam a procurar (`familia`): `fala_de` (assuntos), `publico`, `formato`, `seguranca_de_marca`, `marca`. Nunca adivinhe o nome.
2. Quando o traço tem chave e é exigência dela, ele pode ir já na busca, num filtro com `modo` `exige`. A busca tira só quem contraria a condição com prova; quem não tem dado ainda volta e precisa ser testado aqui.
3. Na triagem, `veeras_ler_perfis` com o lote e `recorte: "respostas"` com as `chaves` do traço traz só essas respostas, lado a lado. A chave pode ser o nome exato, um grupo (todas as respostas dele) ou um começo de chave, como `fala_de`.
4. Sem chave, procure no material de quem sobrou: `veeras_material_do_perfil` com `menciona` (um termo), `com_conta` (uma conta marcada ou citada) ou `parceria_paga`.
5. Exclua só com evidência de confiança razoável e diga a prova. Dúvida não exclui: o nome segue em investigação, com a ressalva, ou você confirma no material.

## Os mais comuns

| Traço | Como testar | Cuidado |
|---|---|---|
| Sinal de segurança de marca (bebida, aposta, política, polêmica, o que ela disser) | A família `seguranca_de_marca` no recorte `respostas`; confirme o sinal que decide no material, por `refs`. | Ausência de sinal não certifica. Diga quanto foi lido. |
| Já divulga um concorrente | Recorte `relacoes` (marcas divulgadas); material com `com_conta` = o concorrente; não dependa de `parceria_paga`, porque muita publi não leva o selo. | Se ela já disse que não quer quem divulgou o concorrente, a publi comprovada exclui. Se ela não disse, divulgar concorrente não exclui sozinho: mostre a prova e a data e pergunte. Exclui sempre o indício forte de propriedade, sociedade, família ou emprego com o concorrente. |
| Cidade ou público errado | Colunas de cidade e UF na busca; chaves de `publico`. | Cidade do perfil não é cidade do público. Marcação de lugar é fato observado, não moradia. |
| Conta parada | Colunas de atividade (último post, posts por semana) no resumo. | Material antigo no grafo não prova conta parada: olhe a data do último post, não a idade da captura. |
| Conta institucional quando ela quer uma pessoa (ou o contrário) | O papel e as chaves de `formato` no resumo de triagem; a bio. | Loja, coletivo, revista e perfil de fã contam como institucional; diga qual. |
| Já abordado ou já recusado por ela | `excluir` na busca, com quem ela já viu ou recusou nesta conversa; quem já foi abordado está em `veeras_parcerias` (skill `acompanhar-parcerias`). | Por que ela recusou alguém antes, só o agente sabe: pergunte a ele, se isso importa. |
| Porte fora da faixa dita | Coluna de seguidores na busca (`exige`). | Só a faixa que ela disse. Máximo sem mínimo não ganha mínimo. |

## O que fazer com quem saiu

Guarde o arroba e o motivo, com a prova. Na entrega, uma linha "Descartados" diz quantos e por quê ("3 por divulgarem o concorrente em 2026, 2 sem post desde julho"). Ela pode discordar e trazer alguém de volta.
