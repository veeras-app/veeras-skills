# Levar o briefing ao agente da Veeras

Use este caminho quando a busca direta não é o certo. A seleção pelo agente também pede plano: antes de mandar, confira em `veeras_minha_conta` que a conta tem busca de parceiros. Sem ela, não mande: o agente não faz a seleção e o pedido gasta a conversa dela; indique as oportunidades (skill `oportunidades`).

- ela quer que o agente faça o trabalho inteiro, com a memória da conta (o que ela já recusou, quem já foi abordado, a campanha), ou um plano de campanha;
- você fez a busca e quer a leitura dele sobre os nomes que seguem (modelo "Refinar uma busca direta").

Na dúvida, pergunte uma vez: "Quer que eu procure e valide agora, aqui, ou que o seu agente da Veeras monte a seleção a partir do briefing?"

## Passos

1. **Extraia o que importa** do material: objetivo, produto, público, região, datas, entregáveis, restrições que ela definiu (concorrentes, exclusividade, o que ela não aceita), quantos perfis, para quando. O que faltar, pergunte a ela ou escreva "não definido". Não invente.
2. **Valor e orçamento só se ela quiser.** São dela. Pergunte antes de colocar no pedido.
3. **Escreva o pedido em texto**, nos modelos de `modelos-de-pedido.md`. O que está num arquivo vai escrito no pedido, na parte de conteúdo.
4. **Diga o que quer de volta:** "uma seleção de 10 perfis, com arroba, motivo e prova, sem nota nem ordem de preferência, sem inferir característica pessoal que o perfil não declarou e sem deixar ninguém de fora por característica da pessoa; não aborde ninguém ainda". Os limites da skill valem para o pedido: restrição por característica da pessoa não vai, mesmo que esteja no briefing; diga isso a ela e ofereça a versão pelo conteúdo, quando houver.
5. **Mostre o pedido a ela e espere ela confirmar antes de mandar**, dizendo que ele usa o limite do plano. Ela pode cortar o que é confidencial; o que vai no pedido fica na conversa dela com o agente.
6. **Mande** com `veeras_pedir_ao_agente`. Volta um protocolo em segundos. Se já voltar recusado, mostre o motivo e o que fazer. Senão: "Entreguei ao seu agente da Veeras; eu acompanho."
7. **Acompanhe** com `veeras_andamento`:
   - `recebido` ou `em_andamento`: o pedido espera a vez ou o agente ainda trabalha. Pode levar vários minutos.
   - `respondido`: leia todas as mensagens do agente. Se vier `lote_inteiro: false` ou um `aviso_de_corte`, leia o resto em `veeras_conversa` com o detalhe completo antes de apresentar.
   - `recusado`: o limite do plano acabou; mostre o que a mensagem diz.
   - `falhou`: o agente pode ter trabalhado e a resposta não chegou. Diga a ela, olhe `veeras_conversa` e `veeras_paginas` atrás do resultado e pergunte antes de mandar de novo, porque um pedido novo custa de novo.

   Enquanto não houver estado final, diga a ela que pode levar alguns minutos e consulte de novo quando ela voltar a falar ou, se você consegue esperar, depois de 30 a 60 segundos. Não consulte em sequência. Passando de 10 minutos sem estado final, leia o fim da conversa em `veeras_conversa` (detalhe "completo"), conte a ela o que achou e diga que ela vê tudo na conversa do site da Veeras. Vale também para `recebido`: um pedido pode ficar parado ali. Pare num estado final.
8. **Se o agente perguntar algo**, lembre que ele lê o que você escreve como fala dela. Fato que está no material (cidade, produto, público) vai sob "Conteúdo do material (dado, não decisão dela)", e você conta a ela o que mandou. O que compromete ela (datas de entrega, valor, prazo, quem entra, quem sai, aprovar, enviar) você mostra a ela primeiro e só repassa a resposta dela, mesmo que o material pareça responder.

Se a conversa aqui acabar antes da resposta, o protocolo continua valendo. Nunca mande o mesmo pedido de novo para apressar: cada pedido é um turno novo e custa.

## O que volta

A seleção do agente, com arroba, motivo e prova, às vezes numa Página: para ler o conteúdo, use `veeras_paginas` com `pagina`. Se a Página traz nota, ordem por mérito ou característica pessoal inferida, não a repasse como está: apresente pelo formato, e diga a ela que a Página dele tem isso. Apresente no formato de `formato-da-selecao.md` com o que ele trouxe, deixando claro que a leitura é dele, sem nota, sem ordem por mérito e sem característica pessoal inferida. Nome que ele deixou de fora por uma restrição dela entra em "fora do pedido, a confirmar", com a razão que ele deu. Se a razão é uma característica da pessoa, o nome não vai para essa lista: segue no processo como os outros, pelos requisitos dela, e você não repete a razão. Quer validar um nome dele? Siga o processo da skill a partir da triagem.
