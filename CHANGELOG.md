# Mudanças

## 0.4.3 (30 de dezembro de 2026)

- A busca de parceiros deixou de devolver número: cada perfil vem com a evidência do material público e com quais condições do pedido ele atende. A skill `encontrar-parceiros` acompanha.

## 0.4.2 (10 de dezembro de 2026)

- As skills deixam de escrever e-mail de exemplo e nomes que parecem endereço de site; o que cada skill faz continua igual.
- O leia-me ficou mais curto e direto.
- Textos em dia com o produto: o creator sem plano participa de campanha de marca, e a forma geral passa a ser "o creator".

## 0.4.1 (3 de dezembro de 2026)

- `encontrar-parceiros` passa a dizer o que a busca é: material público de cada perfil, com data e link, diante do que a pessoa pediu. Ninguém recebe nota nem é ordenado por preferência, e nenhum nome sai da seleção sem a confirmação dela.
- Exigência (cidade, faixa de seguidores) vai na busca; restrição (o que um nome não pode ter) é conferida depois, com a prova, e fica "fora do pedido, a confirmar".
- Característica pessoal nunca é inferida nem usada para deixar alguém de fora; o tema do que o perfil publica pode entrar no pedido.
- `abordar-com-aprovacao` e o agente da Veeras: quem pede para não receber mais não é procurado de novo em nome da conta, por nenhum canal.

## 0.4.0 (3 de dezembro de 2026)

- O estudo de um perfil novo e o acompanhamento ficaram em ferramentas separadas: `veeras_estudar_perfil` só pede o estudo, com `arroba`, e o andamento é lido em `veeras_andamento`, com `job_id`.
- As skills passam a carregar o processo que antes vinha nos textos das ferramentas: quanto esperar por um pedido, quando perguntar antes de gastar o plano e o que fazer quando um pedido falha.
- Cada pedido novo ao agente leva uma chave nova; a mesma chave só reenvia um pedido que ficou sem confirmação.
- Todas as ferramentas do conector têm título e dizem se só leem ou se têm efeito.

## 0.3.0 (2 de dezembro de 2026)

- Skill nova `encontrar-parceiros`, no lugar de `levar-briefing`: o processo de buscar, triar de cinco em cinco, descartar pelo que exclui, validar pelas cinco perguntas conferindo nos posts o que decide, comparar e apresentar a seleção com prova.
- Acompanha a leitura de perfis por recorte, com perfis lado a lado, e a ferramenta nova que mostra o que o perfil publicou.
- As respostas das ferramentas trazem próximos passos, o que resta do teto do dia e erros que dizem como corrigir.
- Teto do dia: cada perfil lido pesa 1, cada consulta de material pesa 1.

## 0.2.2 (1º de dezembro de 2026)

- A ficha de perfil vem em linhas compactas e cabe na resposta: valores, respostas e as perguntas em palavras chegam ao assistente.
- A busca devolve só as linhas que cabem numa resposta e avisa como pedir a página seguinte.
- A skill de briefing explica a nova forma da ficha.

## 0.2.1 (1º de dezembro de 2026)

- A busca traz o nome de exibição de cada perfil (`nome_de_terceiro`).
- A skill de briefing ensina a ler uma ficha com corte e a comparar de dois a cinco perfis na mesma leitura.
- Textos alinhados com o que o conector devolve hoje.

## 0.2.0 (1º de dezembro de 2026)

- Conector apontando para `https://veeras.app/mcp`.
- Cinco skills: acompanhar parcerias, levar um briefing, abordar com aprovação, o que o agente faz e oportunidades.
- A skill de briefing cobre a leitura de perfis, o dicionário da busca e o estudo de perfil novo.

## 0.1.0

- Primeira versão, com três skills, sem endereço de conector.
