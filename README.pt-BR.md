<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero-light.png" alt="Um observatório à beira de um lago. Texto: Eu construo sistemas de IA. Depois verifico se funcionam de verdade.">
</picture>

# Oi, eu sou o Aza

[English](README.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **Português** · [Deutsch](README.de.md)

Eu construo sistemas de IA e verifico se funcionam de verdade.

## Comece por aqui: o juiz que era generoso demais

[**llm-judge-calibration**](https://github.com/AzahidGarcia/llm-judge-calibration)

Criei um juiz de IA para dar nota a vagas de emprego. Ele deu 93 a uma vaga cuja nota honesta era 48. O critério somava pontos a cada correspondência parcial, então inverti a lógica: começar em 100 e descontar a cada lacuna.

| | Antes | Depois |
|---|---|---|
| Taxa de falsos positivos | 73% (8 de 11) | 9% (1 de 11) |
| Precisão | 53% | 89% |
| Recall | 100% | 89% |

Os limites: 20 vagas, uma única pessoa rotulando (eu) e uma nota de corte escolhida com essas mesmas 20. Dá para reproduzir a tabela a partir das respostas salvas, sem precisar de chave de API. A história completa está no [estudo de caso](https://portfolio-azahid-garcia.vercel.app/research/job-agent-calibration).

## Sistemas abertos

São três sistemas que você pode usar, modificar e instalar de graça. Os dois primeiros surgiram de trabalhos para clientes reais. O terceiro vem dos meus anos com software de armazém. Os READMEs estão em seis idiomas. As telas e os manuais hoje estão em espanhol, e a tradução está em andamento.

### [Tienda Abierta](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.pt-BR.md)

<a href="https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.pt-BR.md"><img src="assets/tienda.png" alt="Tienda Abierta: a loja e o painel de pedidos com dados de exemplo"></a>

O nome quer dizer "loja aberta". É uma loja virtual com painel de administração para pequenos comércios que vendem pelo WhatsApp ou pelas redes sociais. Vem preparada para cinco tipos de negócio, mais um geral, com pagamento online opcional. MIT.

### [Consultorio Abierto](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.pt-BR.md)

<a href="https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.pt-BR.md"><img src="assets/consultorio.png" alt="Consultorio Abierto: calendário semanal e pedidos de aprovação com dados de exemplo"></a>

O nome quer dizer "consultório aberto". Agendamentos, prontuários, pagamentos e aprovações para quem atende em áreas como terapia, nutrição ou aulas particulares. Quatro tipos de conta com permissões diferentes e verificação em duas etapas. MIT.

### [Almacén Abierto](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.pt-BR.md)

<a href="https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.pt-BR.md"><img src="assets/almacen.png" alt="Almacén Abierto: um armazém e a tela de estoque com um assistente simulado que propõe uma movimentação antes que alguém a aprove"></a>

O nome quer dizer "armazém aberto". É um sistema de armazém: recebimento, armazenagem, contagens, separação e expedição, pelo computador ou pelo celular. Um erro se corrige com outra movimentação, então o histórico permanece. Ele vem de pouco mais de três anos (2022 a 2025) implantando software de armazém em uma consultoria de software logístico. Apache 2.0.

**O que foi testado:** os três têm testes de ponta a ponta no Chromium, no Firefox e no WebKit (o motor do Safari), e em telas de celular, tablet e desktop. Nem todos os testes rodam em todas as combinações. **O que não foi:** os pagamentos online só rodaram com notificações simuladas, e os equipamentos do armazém (leitores, impressoras, balanças, robôs), só com simuladores.

## O que eu faço de diferente

Hoje qualquer pessoa consegue criar um app com IA. Eu não paro quando ele funciona: cuido do caminho inteiro, da primeira definição ao último teste.

1. **Definir.** Começo pelo que nunca pode acontecer. As decisões principais ficam registradas com seus motivos: [loja](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/docs/DECISIONES.md), [consultório](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/docs/DECISIONES.md), [armazém](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/DECISIONES.md).
2. **Construir.** A IA escreve a maior parte do código e os rascunhos dos testes e dos manuais. Quem decide o que vai ao ar sou eu.
3. **Auditar.** Olho o resultado como o operador com pressa, como o engenheiro, como o designer e como quem tenta quebrar o sistema. Depois, uma revisão separada tenta provar que estou errado.
4. **Mostrar, com as falhas incluídas.** O sistema de armazém teve 6.718 conflitos no primeiro teste de carga, com 50 trabalhadores simulados. Depois da correção, zero. [As duas execuções são públicas](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/procesos/escalas.md). A [verificação em relação ao plano](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/cumplimiento.md) também é: de 368 pontos, 303 estão prontos, 40 estão parciais, 22 só foram testados com simuladores e 3 estão faltando.

## Por que os nomes são em espanhol

Tienda, Consultorio e Almacén Abierto nasceram em espanhol, inclusive no nome, e foi de propósito. Cerca de metade dos sites está em inglês e por volta de 6%, em espanhol ([W3Techs](https://w3techs.com/technologies/cross/content_language/ranking), dezembro de 2026). Quem desenvolve e pesquisa em espanhol merece reconhecimento, e construir e ensinar em espanhol é o meu jeito de apoiar quem está começando. O projeto de ensino se chama Strivark. O código dos vídeos está [aqui](https://github.com/Strivark-IA-Content/ejemplos).

## Vamos começar pelo trabalho

Procuro uma equipe que construa com IA e se importe com o que ela nunca deve fazer. Remoto a partir do México, ou com disponibilidade para mudança.

A IA é uma ferramenta que não para de mudar, e ninguém entendeu tudo ainda, nem eu. A contratação ainda está correndo atrás, e muitos processos ficaram longos e impessoais para as pessoas dos dois lados. Prefiro uma conversa direta a etapas sem fim: abra um destes sistemas, tente quebrá-lo e me pergunte por que o construí assim.

Se você tem uma vaga em mente, me escreva no [LinkedIn](https://linkedin.com/in/azahidgarcia).

## Ferramentas e contato

Python · TypeScript/Next.js · PostgreSQL/Supabase · Claude API · Pydantic AI · MCP

Região metropolitana da Cidade do México, com disponibilidade para mudança · [Portfólio](https://portfolio-azahid-garcia.vercel.app) · [LinkedIn](https://linkedin.com/in/azahidgarcia)
