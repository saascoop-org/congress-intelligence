# Congress Intelligence — SaaSCoop & FreireAI

Repositório de inteligência estratégica para extrair oportunidades de eventos de inovação aberta, começando pelo 5º Congresso Latino-Americano de Casos de Open Innovation.

## Objetivo

Ajudar a SaaSCoop e o FreireAI a transformar participação em eventos em:

- parcerias estratégicas;
- contatos qualificados;
- oportunidades de pesquisa;
- oportunidades de financiamento;
- conteúdo institucional;
- relacionamento com empresas, universidades, governos e comunidades open source.

## Estrutura

```text
prompts/        Prompts dos agentes estratégicos
templates/      Modelos para registrar contatos, empresas, reuniões e oportunidades
research/       Pesquisas prévias sobre empresas, palestrantes, patrocinadores e startups
crm/            Registros de contatos e relacionamento
daily-reports/  Relatórios diários do evento
knowledge/      Base de conhecimento sobre SaaSCoop, FreireAI e critérios estratégicos
docs/           Guias de uso e configuração
```

## Como usar com ChatGPT

1. Crie um novo Projeto no ChatGPT chamado `Congress Intelligence — SaaSCoop & FreireAI`.
2. Adicione os arquivos da pasta `prompts/` e `knowledge/` ao projeto.
3. Cole o conteúdo de `prompts/chief-strategist.md` nas instruções principais do projeto.
4. Use os demais prompts como agentes auxiliares em conversas específicas.
5. Durante o evento, registre cada conversa usando os modelos em `templates/`.

## Fluxo recomendado

1. Antes do evento: usar `radar.md` para mapear organizações, palestrantes e patrocinadores.
2. Durante o evento: usar `chief-strategist.md` e `networking-coach.md`.
3. Após cada conversa: registrar em `crm/` e gerar follow-up com `relationship-manager.md`.
4. Ao final do dia: gerar relatório com `daily-report-template.md`.
5. Após o congresso: consolidar oportunidades e montar plano de 30, 90 e 365 dias.
