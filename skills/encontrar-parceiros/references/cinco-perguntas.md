# As cinco perguntas

São as mesmas que o agente da Veeras usa para julgar um perfil: ela ouve uma língua só dos dois. Cada pergunta tem um recorte em `veeras_ler_perfis` que traz tudo o que a responde, com confiança, data e a prova (como foi lida e as refs do material: P post, C comentário, M marcação, S site, W web). Leia o recorte só quando o resumo de triagem (`resumo`) deixa dúvida naquela pergunta.

Comece pelo objetivo que manda (lançamento, loja, venda pelo link, público novo, conteúdo). A mesma evidência pesa diferente conforme o objetivo: alcance nacional serve para apresentar uma marca; visita à loja em BH pede evidência local.

## Público

- **Pergunta:** quem a parceria alcança? São três públicos que não se misturam: o que ela quer alcançar, aquele com quem o conteúdo fala e a audiência medida. Diga qual deles você tem.
- **Recorte:** `publico`.
- **Basta:** audiência medida (só existe de conta conectada com aceite), ou sinais independentes de com quem o conteúdo fala (assuntos, comentários, marcações de lugar), com data.
- **Desqualifica:** evidência clara de que o público é outro (outra cidade, outra faixa, outro interesse) quando isso é exigência dela.
- **Não conclua:** público pela aparência, idade, gênero ou cidade do creator. Seguidores são porte, não alcance.

## Permissão

- **Pergunta:** por que esse público ouviria esse nome sobre esse produto?
- **Recorte:** `permissao`.
- **Basta:** o nome fala do assunto com constância e o público reage a isso: dúvida respondida, pergunta de preço, pedido de indicação nos comentários. Confirme no material com `tipo: "posts"` e `com_comentarios`. A maioria dos perfis não tem comentários capturados: quando a ferramenta disser isso, a resposta que depende de comentário é evidência fraca, dita assim.
- **Desqualifica:** prova de que o nome contraria o produto ou o tema (fala contra aquilo que ela vende, por exemplo). Nada que ligue o nome ao tema não desqualifica: sem razão defensável, ele fica fora da seleção como "em investigação", dito assim.
- **Não conclua:** influência comercial a partir de elogio genérico, curtida ou uma divulgação isolada. Categoria do produto não é lista fechada de nichos: quem fala de academia pode ser o caminho de uma marca de skincare.

## Qualidade

- **Pergunta:** a produção, a interação e a recomendação são críveis?
- **Recorte:** `qualidade`.
- **Basta:** produção observável nos posts e na leitura visual (`tipo: "leitura_visual"`), interação que conversa com o conteúdo, recomendação com argumento.
- **Desqualifica:** sinais fortes de interação comprada ou fora de proporção, com prova; produção abaixo do que o objetivo exige, quando ela disse o padrão.
- **Não conclua:** venda a partir de conteúdo bonito, nem qualificação profissional a partir de selo de verificado. Curtidas ocultas não são curtidas baixas: são dado que falta.

## Segurança

- **Pergunta:** que vínculos, associações e conteúdos pesam contra a marca dela, com prova, origem e data?
- **Recorte:** `seguranca` (segurança de marca, desmentido, marcas divulgadas, contas ligadas); a lista inteira de contas ligadas e marcas divulgadas, em `relacoes`; as respostas de conduta, em `conteudo`.
- **Basta:** o que foi lido, dito com o tamanho da leitura ("li 40 posts dos últimos 6 meses"). Confirme o sinal que decide no material, por `refs` ou com `tipo: "marcacoes"` e `com_conta`.
- **Desqualifica:** indício forte de propriedade, sociedade, família ou emprego com concorrente; vínculo impeditivo com a própria marca; um sinal de segurança que ela disse que não aceita. Indício forte é declaração clara ou sinais independentes que se confirmam; repetição da mesma origem não basta.
- **Não conclua:** risco baixo pela ausência de sinal. Ter divulgado um concorrente não exclui sozinho: mostre a prova e aplique o que ela disse; se ela não disse, pergunte.

## Capacidade

- **Pergunta:** o nome entrega o que a parceria pede?
- **Recorte:** `capacidade`.
- **Basta:** publis e formatos de fato observados, com data, e atividade recente. As refs de `ja_fez_publi` mostram as publis que o grafo achou; `parceria_paga` filtra só as que levam o selo do Instagram, e muita publi não leva. Publi sem selo (achada pelas refs ou por cupom na legenda, com `menciona`) é um achado para contar a ela: risco de publicidade não sinalizada.
- **Desqualifica:** conta parada há meses, pelo último post, quando ela precisa de publicação agora. Formato exigido que não aparece no que foi lido não desqualifica: é lacuna, e o nome fica em investigação até confirmar no material ou na conversa com ele.
- **Não conclua:** prazo cumprido, preço, interesse, disponibilidade, exclusividade ou alcance por vídeo. Isso se resolve na conversa com o nome. Sem proposta, não chame ninguém de barato.

## Na marca

Quando ela é creator e procura marcas, as mesmas perguntas valem com os papéis trocados: o público da marca é quem compra dela, a permissão é por que a marca faria sentido no conteúdo dela, e a segurança olha a reputação da marca. O retrato e o estudo da marca (site, imprensa, o que ela diz de si) estão no recorte `marca`. No material, `tipo: "site"` e `tipo: "fontes_da_web"`. Dúvida sobre a marca vira pergunta, nunca certeza.

## Veredito por pergunta

Use quatro palavras, sempre com o fato ao lado: **forte** (prova com data, confiança boa), **ok** (sinal coerente, base curta), **dúvida** (indício, confiança baixa, data antiga ou sinais em conflito), **sem base** (nada lido sobre isso). Contraprova entra com o mesmo cuidado que o sinal a favor.
