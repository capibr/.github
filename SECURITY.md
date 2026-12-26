# Política de segurança

Esta política cobre todos os repositórios e pacotes da organização Capibr.

## Versões com suporte

A minor mais recente da major atual de cada pacote recebe correções de segurança. Quando sai
uma major nova, a anterior continua recebendo correções de segurança por 12 meses.

## Como relatar uma vulnerabilidade

Relate em privado pelo GitHub: abra a aba **Security** do repositório e escolha **Report a
vulnerability**. Não abra uma issue pública.

Diga o que é afetado (pacote, linguagem e versão), como reproduzir e o que um atacante
conseguiria fazer com isso.

## O que esperar

- Uma primeira resposta em até **3 dias**.
- Para uma vulnerabilidade confirmada, uma versão corrigida em até **7 dias**, publicada com um
  aviso de segurança e um CVE quando couber.
- Divulgação coordenada: mantenha os detalhes em privado até a correção sair.

## Dentro do escopo

- Execução de código, injeção ou path traversal ao interpretar ou ler dados.
- Negação de serviço: uma entrada que faz um parser gastar tempo ou memória demais, ou quebrar.
- Um validador que aceita um documento que deveria rejeitar de um jeito que importa para a
  segurança (por exemplo, uma entrada montada que passa por um dígito verificador).
- Exposição de dados, incluindo valores que uma função de mascaramento deveria esconder.

## Fora do escopo

- Resultados errados sem impacto de segurança: abra uma issue comum.
- Vulnerabilidades só em dependências de desenvolvimento.
