# Como contribuir com a Capibr

Obrigado pela ajuda. Estas regras valem para todos os repositórios da Capibr; o CONTRIBUTING.md
de cada repositório acrescenta os comandos das suas linguagens.

## Antes de começar

- **Um bug:** abra uma issue com a entrada, o resultado que você teve e o que esperava.
- **Um documento novo ou uma regra do governo que mudou:** abra uma issue "Documento novo ou
  mudança de regra" com o link da fonte oficial. Os casos entram primeiro no
  [spec](https://github.com/capibr/br/tree/main/spec).
- **Uma linguagem nova:** abra uma issue "Linguagem nova"; as linguagens entram na ordem que o
  roteiro explica, então um pedido com casos de uso ajuda.
- **Uma dúvida:** use as Discussions, não as issues.

## As regras que todo pull request segue

A lista completa está em [ENGINEERING.md](ENGINEERING.md). Em resumo:

1. Toda linguagem dá a mesma resposta em todos os casos do spec.
2. A cobertura fica em 100%, e todos os mutantes continuam mortos.
3. Nenhuma dependência de produção.
4. O título do pull request é um [Conventional Commit](https://www.conventionalcommits.org/pt-br/):
   o merge é só por squash, então o título vira o commit na `main`.
5. Versões e changelogs saem do release-please. Não os edite à mão.

## Segurança

Nunca relate uma vulnerabilidade numa issue pública. Siga o [SECURITY.md](SECURITY.md).
