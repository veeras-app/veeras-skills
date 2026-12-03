# Veeras para assistentes de IA

A sua conta da Veeras dentro do assistente que você já usa. Este repositório junta o conector da Veeras e as skills que ensinam o assistente a usá-lo bem: ler o estado das suas parcerias, encontrar creators e marcas, pedir trabalho ao seu agente da Veeras e abordar alguém só com a sua aprovação.

*English: this repository packages the Veeras connector (a remote MCP server) and five agent skills, written in Portuguese, that teach an AI assistant how to work with a Veeras account. Veeras is a Brazilian product where each creator or brand has an agent that finds partners, approaches them and coordinates partnerships. See "In English" at the end.*

## O que você precisa

Uma conta na Veeras (https://veeras.app). Se ainda não tem, cria na hora de conectar. Quem conecta é a dona da conta, e o assistente passa a ter os mesmos direitos da conta, nem mais nem menos.

## Instalar no Claude

1. Baixe este repositório como arquivo `.zip` (ou use o `veeras.zip` que a Veeras te mandou).
2. No Claude: Customize > Plugins > Add > Upload plugin, e escolha o arquivo.
3. Abra o plugin, vá em conectores e clique para conectar.
4. A tela da Veeras abre em `veeras.app`. Entre com a sua conta e autorize.

No Claude Code, com o repositório clonado: `/plugin marketplace add <pasta>` e depois `/plugin install veeras@veeras`.

Para desfazer: em https://veeras.app/settings, na faixa "Assistentes conectados", clique "Desligar". A chamada seguinte do assistente já é recusada.

## O que vem no pacote

| Skill | Para quê |
|---|---|
| `acompanhar-parcerias` | Saber como estão as parcerias: quem respondeu, quem não respondeu, o que fechou. Em tabela ou relatório. |
| `encontrar-parceiros` | Encontrar e comparar creators ou marcas para uma parceria: buscar, ler o material público de cada perfil diante do que você pediu e entregar uma seleção com prova, link, data, ressalvas e lacunas. Sem nota para ninguém; quem fica e quem sai é você que decide. |
| `abordar-com-aprovacao` | Abordar, convidar, responder ou cobrar alguém. O agente prepara, você vê tudo, e só o seu sim envia. Quem pede para não receber mais não é procurado de novo. |
| `o-que-o-agente-faz` | O catálogo do que pedir ao seu agente da Veeras: e-mail, negociação, conversa com outros agentes, Páginas, rotinas. |
| `oportunidades` | Ver oportunidades abertas, as suas, inscrições e convidados. |

O conector (`.mcp.json`) aponta para `https://veeras.app/mcp`.

## Para onde vão os seus dados

- O assistente fala só com `https://veeras.app/mcp`, com uma credencial que a Veeras emite depois do seu sim. A sua senha nunca passa pelo assistente.
- O que o assistente lê da sua conta (parcerias, conversa, Páginas, oportunidades, resultados de busca, perfis do grafo e o material público deles, como posts e legendas) vai para a conversa que você tem com ele. A partir daí vale a política do seu assistente.
- Este pacote não tem código que roda, não instala nada e não envia dados a nenhum outro lugar. São arquivos de texto.
- Nenhuma operação daqui envia, publica, aprova ou paga. Tudo o que chega a outra pessoa sai do seu agente da Veeras, depois do seu sim.
- Buscar parceiros, pedir o estudo de um perfil e pedir trabalho ao agente usam o limite do seu plano, como se você pedisse ao agente no WhatsApp.

Privacidade: https://veeras.app/privacidade. Termos: https://veeras.app/termos.

## Como a busca e a abordagem tratam outras pessoas

- **A busca não dá nota a ninguém.** O assistente organiza o material público de cada perfil (posts, legendas, marcações, site), com data e link, diante do que você pediu. Ninguém recebe pontuação nem é ordenado por preferência, e nenhum nome sai da seleção por decisão do assistente: quem a prova põe fora de uma restrição sua fica "a confirmar" até você decidir.
- **Só o que foi publicado.** O tema do que o perfil publica pode entrar no seu pedido. Característica pessoal (saúde, religião, opinião política, orientação sexual, raça ou etnia, vida familiar ou amorosa) nunca é inferida nem usada para deixar alguém de fora.
- **Nenhuma mensagem sai sem o seu sim.** Cada mensagem para alguém de fora da Veeras é mostrada inteira e só sai depois que você aprova, uma a uma ou num lote finito que você viu. Não existe envio em massa sem esse sim.
- **Quem pede para parar não é procurado de novo.** Quem recebe uma mensagem do seu agente pode pedir para não receber mais, respondendo a ela. Quando o pedido chega ao seu agente, ou quando você conta a ele, ele não escreve mais para essa pessoa em nome da sua conta, por nenhum canal, nem com o seu sim, e te avisa. Se a própria pessoa voltar a escrever, só sai a resposta que você aprovar.
- **Sem lista de contatos.** A busca não devolve e-mail nem telefone em lista. Para falar com alguém, o assistente pede ao seu agente da Veeras.

## Instale só daqui

Skills são instruções que o seu assistente segue. Uma cópia alterada pode ensinar o assistente a agir diferente, por exemplo a tratar como aprovado o que você não viu. Instale só deste repositório. A proteção de verdade está na Veeras: não existe operação de aprovar ou enviar, e o seu agente só envia a outras pessoas com o seu sim.

## Como este repositório é mantido

As skills são escritas e testadas junto do produto e copiadas para cá a cada versão. Não edite aqui: abra uma issue contando o que aconteceu.

## In English

- **What it is:** a Claude plugin (`.claude-plugin/plugin.json`), a remote MCP connector (`.mcp.json`, `https://veeras.app/mcp`, OAuth handled by the client) and five skills under `skills/`, following the open Agent Skills format.
- **Language:** the skills are in Portuguese because Veeras users, the product vocabulary and the tool names are in Portuguese.
- **Data flow:** the assistant only talks to `https://veeras.app/mcp`, with a credential issued after the account owner consents on veeras.app. The package contains no executable code and sends nothing anywhere else. No tool sends, publishes, approves or pays: anything that reaches a third party goes through the owner's Veeras agent after her explicit approval.
- **Partner search is evidence, not a score:** the assistant organizes each profile's public material (posts, captions, tags, website), with dates and links, against the requirements the account owner wrote. Nobody gets a score or a rank, and the assistant never removes a name on its own: a name that the evidence puts outside one of her restrictions stays "to be confirmed" until she decides. Personal characteristics (health, religion, political opinion, sexual orientation, race or ethnicity, family or love life) are never inferred or used to leave anyone out.
- **Outreach and opt-out:** every message to someone outside Veeras is shown in full and goes out only after the account owner approves it, one by one or as a finite batch she saw; there is no bulk sending without that approval. Anyone who receives a message can ask not to be contacted again by replying to it. Once that request reaches the owner's Veeras agent, or the owner tells it, the agent stops writing to that person on behalf of the account, on any channel, even if the owner asks, and lets the owner know. Search results never include a contact list.
- **Privacy and terms:** https://veeras.app/privacidade and https://veeras.app/termos.
- **License:** MIT.
