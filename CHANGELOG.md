# Changelog

Todas as mudanças relevantes desta extensão são documentadas aqui. O formato segue [Keep a Changelog](https://keepachangelog.com/) e o versionamento é [SemVer](https://semver.org/).

## [1.0.0] - 2026-05-31

### Added

- Comando `speckit.naming.start`: conduz o processo completo de naming em 5 fases (Brief → Geração → Triagem → Stress Test → Shortlist), gravando artefatos em `naming/<NNN>-<slug>/`.
- Arquivos de referência empacotados: `techniques.md`, `phonosemantics.md`, `evaluation.md`, `case-studies.md`.
- Configuração opcional via `naming-config.yml` (mercado, TLDs, volume de candidatos, diretório de saída, `avoid_patterns`, `kill_rules`).
