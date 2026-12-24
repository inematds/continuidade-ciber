# Kit Continuidade (INEMA)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Quando o sistema cai ou um ataque chega, o estrago depende do que estava pronto antes. O Kit Continuidade é um conjunto gratuito de folhas para imprimir e de um verificador simples, feito para pequenas empresas, prefeituras e profissionais autônomos. Ele ajuda a definir o que não pode parar, quem decide, como proteger os dados e o que fazer nas primeiras 24 horas. Para começar basta papel, caneta e meia hora com a equipe. É material educativo e não substitui consultoria técnica ou jurídica.

## Guia de uso

Guia completo: **https://inematds.github.io/continuidade-ciber/guia/**

## Uso rápido

```bash
git clone https://github.com/inematds/continuidade-ciber.git
cd continuidade-ciber
cp verificador/plano-modelo.json meu-plano.json     # preencha com os dados do seu plano
python3 verificador/verifica.py verificador/plano-exemplo.json --hoje 2026-11-13   # veja a nota e o que falta (exemplo fictício)
```

## Quanto custa

Nada: o guia, as folhas e o verificador são gratuitos, sem assinatura nem cobrança por uso. Você só gasta papel e impressão. Se ainda não tem disco externo ou nuvem para as cópias de segurança que o kit recomenda, isso é à parte: confira o preço no site oficial.

- **📦 O que você usa:** O verificador é opcional e roda em Python 3, que é grátis. Ele lê o seu plano, dá uma nota de 0 a 10 e mostra o que falta. As folhas pedem só papel e caneta.

## O que vem no kit

Este kit serve para deixar combinado, antes da crise, o que não pode parar, quem decide, como proteger os dados e o que fazer nas primeiras 24 horas. Para isso, você recebe:

**As peças principais**

- **[O que não pode parar](kit/01-o-que-nao-pode-parar.html)**: lista até 5 serviços essenciais, com responsável, tempo que aguentam parados e o que fazer no papel.
- **[Quem decide](kit/02-quem-decide-papeis.html)**: define quem decide, quem comunica, quem cuida da parte técnica e quem substitui cada pessoa.
- **[Contatos e fornecedores](kit/03-contatos-fora-do-sistema.html)**: reúne, em duas folhas, telefones fora do sistema e fornecedores críticos, com um plano B para cada um.
- **[Plano das primeiras 24 horas](kit/04-plano-primeiras-24h.html)**: mostra o que fazer em três etapas: parar o estrago, ligar o modo manual e restaurar com calma.
- **[Lista de proteção](kit/05-protecao-checklist.html)**: confere quatro frentes: cópias de segurança, senhas, atualizações e quem tem acesso a cada sistema.
- **[Fichas do modo manual](kit/07-fichas-modo-manual.html)**: mantém o trabalho no papel, com fichas de atendimento, recibo, pedido e acompanhamento do dia.
- **[Avisos prontos](kit/08-aviso-clientes-cidadaos.html)**: traz quatro modelos de mensagem para clientes e cidadãos, do primeiro aviso à volta ao normal.
- **[Verificador do plano](verificador/verifica.py)**: lê o plano que você preencheu no computador, dá nota de 0 a 10 em 15 pontos e aponta o que falta.

**O que vem junto**

- **[Registro do incidente](kit/09-registro-do-incidente.html)**: guarda horários, decisões, dados pessoais envolvidos, quem foi avisado e o que melhorar depois.
- **[Simulado de 30 minutos](kit/10-simulado-30-min.html)**: treina a equipe com cinco cenários de crise e um roteiro minuto a minuto, sem desligar nada.
- **[Modelo e exemplo de plano](verificador/plano-modelo.json)**: oferece um plano em branco para preencher e um exemplo fictício de clínica para testar o verificador.
- **[Folhas em inglês e espanhol](kit/en/index.html)**: repete as 10 folhas em inglês e em espanhol, prontas para imprimir.

## Conteúdo

- `guia/`: a página do guia em PT, EN e ES.
- `kit/`: 10 folhas para imprimir (HTML e Markdown), em `kit/en/` e `kit/es/` nos outros idiomas.
- `verificador/`: `verifica.py` (Python 3, só leitura, sem rede), `plano-modelo.json` e `plano-exemplo.json`.
- `tools/`: gerador das páginas.

## Aviso

Material educativo, gratuito e aberto (INEMA.CLUB). Não garante segurança nem substitui consultoria técnica ou jurídica. Incidente com dado pessoal tem regras da LGPD e da ANPD: confirme prazos e regras atuais no site da ANPD ou com um profissional.
