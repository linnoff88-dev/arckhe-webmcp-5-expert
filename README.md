[![arckhe-webmcp-5-expert — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-webmcp-5-expert/)

# WebMCP Expert — Formação 5

Formação prática dedicada ao papel **WebMCP Expert**. O projeto ensina a levar uma solução WebMCP à produção com segurança, arquitetura híbrida, evals, observabilidade e governança.

## O que está incluído

- arquitetura de 4 capítulos Expert, cada um com seus próprios módulos;
- Capítulo 1 publicado com 4 módulos completos, 24 tópicos e cerca de 12 horas;
- progresso, dúvidas, anotações, temas e exportação/importação da jornada;
- console local para auditar contratos, risco e evidências operacionais;
- validador avançado de catálogos, tools e JSON Schemas;
- geração estática pronta para GitHub Pages e Vercel.

## Capítulos e módulos

O menu superior navega pelos capítulos da formação Expert. A numeração segue `capítulo.módulo`: `1.1`, `1.2`, `2.1` e assim por diante.

O Capítulo 1 está publicado com estes módulos:

1. Segurança de agentes e tools;
2. WebMCP + backend + MCP;
3. Evals e observabilidade;
4. Produção e governança.

Os capítulos 2 (Threat modeling aplicado), 3 (SRE de agentes) e 4 (Governança Expert) já estão mapeados no índice e serão publicados progressivamente.

## Executar localmente

```bash
npm run build
npm test
npm run serve
```

Abra `http://localhost:4173`. O curso também é legível abrindo `index.html`, mas um servidor local representa melhor o contexto de execução.

## Console de risco e evals

O laboratório em `labs/validador-tools.html` recebe um descritor JSON auditável. Ele verifica:

- unicidade, nomes, títulos e descrições;
- estrutura de `inputSchema`;
- coerência de `required` e `properties`;
- annotations do draft;
- evidência de `AbortSignal`;
- risco, confirmação humana, fallback e exemplo de resultado.

O console é local, determinístico e não registra nem executa tools. Campos de governança como `risk`, `fallback` e `resultExample` não pertencem ao draft WebMCP; servem para revisar prontidão operacional.


## Especificação e limites

WebMCP permanece em evolução. O conteúdo foi conferido em 30 de agosto de 2026 contra o [repositório oficial WebMCP](https://github.com/webmachinelearning/webmcp), a [especificação renderizada](https://webmachinelearning.github.io/webmcp/) e o [explainer da API declarativa](https://github.com/webmachinelearning/webmcp/blob/main/declarative-api-explainer.md).

O curso ensina `document.modelContext`, `registerTool()`, `getTools()`, `executeTool()` e ciclo de vida por `AbortSignal`. Não trata WebMCP como substituto do backend, de autorização ou de MCP.

## Progressão da formação

Todas as fases usam `<meta name="arckhe-course" content="webmcp-zero-expert">`. No GitHub Pages da organização, o estado local é compartilhado pela mesma origem. Para outros domínios, o aluno pode exportar e importar a jornada em JSON com merge não destrutivo.

Consulte [o contrato de entrega e passagem](docs/entrega-e-progressao.md).

## Licença

Código sob licença MIT. Conteúdo educacional © ARCKHÉ AI.

<!-- arckhe-backlink:v1 -->
## Mais no ARCKHÉ AI

- [Ficha completa deste curso](https://linnoff88-dev.github.io/arckhe-webmcp-5-expert/cursos/250-formacao-webmcp-5-expert/)
- [Guia: como aprender inteligência artificial](https://linnoff88-dev.github.io/arckhe-webmcp-5-expert/aprender-inteligencia-artificial/)
- [Todos os cursos](https://linnoff88-dev.github.io/arckhe-webmcp-5-expert/cursos/)
<!-- /arckhe-backlink:v1 -->
