# Professional Naming — Spec Kit Extension

Uma extensão do [GitHub Spec Kit](https://github.com/github/spec-kit) que adiciona um consultor sênior de naming ao seu fluxo spec-driven. Conduz o processo completo de naming de uma marca, produto, app ou biblioteca open-source — não apenas gera listas — em 5 fases, em PT-BR.

## O que faz

Um único comando, `speckit.naming.start`, conduz as 5 fases sequenciais:

1. **Brief Estratégico** — discovery profundo de posicionamento, público, concorrência, tom e restrições.
2. **Geração Criativa** — ≥100 candidatos aplicando técnicas de naming + perfil fonosemântico.
3. **Triagem & Avaliação** — filtro SCRATCH, check SMILE, scoring Igor (9 categorias), check conceitual de domínio.
4. **Refinamento & Stress Test** — bateria de testes (uso PT-BR, visual, pronúncia, internacional, resiliência), paralelos com case studies, check Neumeier.
5. **Apresentação da Shortlist** — 5-8 finalistas sem ranking; o cliente escolhe.

Cada fase grava um artefato em `naming/<NNN>-<slug>/` (`brief.md`, `candidates.md`, `evaluation.md`, `stress-test.md`, `shortlist.md`).

A extensão empacota quatro arquivos de referência em `reference/` (`techniques.md`, `phonosemantics.md`, `evaluation.md`, `case-studies.md`), lidos sob demanda em cada fase.

## Instalação

Em qualquer projeto Spec Kit (com `.specify/`):

```bash
# Local, em desenvolvimento
specify extension add --dev /caminho/para/spec-kit-naming

# Direto de um release no GitHub
specify extension add naming --from https://github.com/bdcdo/spec-kit-naming/archive/refs/tags/v1.0.0.zip
```

Verifique:

```bash
specify extension list
# Professional Naming (v1.0.0) | Commands: 1 | Status: Enabled
```

## Uso

```text
/speckit-naming-start "uma CLI open-source de observabilidade para microsserviços"
```

O comando conduz as 5 fases, pausando para confirmação entre cada uma, e grava os artefatos em `naming/<NNN>-<slug>/`. O nome canônico do comando é `speckit.naming.start`; na integração Claude (skills) ele é invocado com hífens: `/speckit-naming-start`.

## Configuração (opcional)

Copie `naming-config.template.yml` para `.specify/extensions/naming/naming-config.yml` e ajuste mercado primário, TLDs verificados, volume mínimo de candidatos, diretório de saída, e — por projeto — `avoid_patterns` e `kill_rules` (padrões e nomes a descartar como restrição dura).

## Licença

MIT — veja [LICENSE](LICENSE).
