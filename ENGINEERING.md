# Regras de engenharia

As regras de todos os repositórios da Capibr, escritas uma vez para a organização inteira. O
AGENTS.md de cada repositório aponta para cá e acrescenta só os seus comandos e caminhos. Cada
regra diz o que a garante; "(revisão)" quer dizer que só a revisão garante.

1. **O mesmo comportamento em toda linguagem.** Uma mudança de comportamento entra em todas as
   linguagens do pacote no mesmo pull request, e toda linguagem passa nos casos do spec.
   Garantido pelo job de paridade do CI de cada linguagem.
2. **Spec primeiro.** Uma regra nova ou alterada começa com casos novos na pasta `spec/` do
   capibr/br. Nenhum caso é apagado para um pacote passar. (revisão)
3. **Cobertura de 100%.** Linhas, branches, funções e statements, em todas as linguagens: Vitest,
   Pest, pytest e JaCoCo. Nenhum limite é baixado e nenhum arquivo é excluído para ficar verde.
   Garantido pelo CI.
4. **Testes de mutação.** Stryker no TypeScript, Infection no PHP, mutmut no Python e PIT no
   Java, todos com todos os mutantes mortos. Garantido pelo CI.
5. **Tipos estritos e análise estática.** TypeScript `strict` e `exactOptionalPropertyTypes`;
   PHPStan nível 9; `mypy --strict`; Error Prone com todo aviso como erro. Nenhuma entrada nova
   de `ignoreErrors` ou de supressão para calar um achado. Garantido pelo CI.
6. **Nenhuma dependência de produção.** Ferramentas vão nas dependências de desenvolvimento.
   (revisão)
7. **Conventional Commits** no título do pull request, e merge só por squash. Garantido pelo
   workflow do commitlint e pelas regras da `main`.
8. **Código em inglês, comentários e documentação em português.** Nomes de funções, classes e
   variáveis em inglês; comentários, READMEs e docs em português. (revisão)
9. **Arquivos gerados não se editam à mão:** changelogs, manifestos de release e tudo em
   `.mnema/`. (revisão)
10. **Compatibilidade.** Versionamento semântico. Uma remoção é anunciada como descontinuada por
    pelo menos 6 meses antes. Uma regra do governo que só passa a aceitar mais entradas é minor;
    uma que rejeita entradas aceitas antes é major. (revisão)
11. **Runtimes.** Cada pacote suporta as versões que os projetos ainda mantêm com correções de
    segurança, e só abandona uma numa versão minor, registrada no changelog. Hoje: Node.js 22,
    24 e 26; PHP 8.3, 8.4 e 8.5; Python 3.10 a 3.14; Java 17, 21 e 25. Garantido pelas matrizes
    do CI.
12. **Nunca:** fazer commit de segredos, pular hooks, afrouxar um gate do CI dentro de uma
    mudança sem relação, ou mudar os testes de uma linguagem para a paridade passar.
