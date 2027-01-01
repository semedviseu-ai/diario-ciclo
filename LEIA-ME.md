# Diário de Classe – Ciclo de Alfabetização (1º ao 3º ano)

App do professor para o diário do Ciclo, da SEMED Viseu/PA. É separado do Diário da Educação Infantil.

- Endereço: https://semedviseu-ai.github.io/diario-ciclo/
- Código da turma: CI-XXXXXX. O professor pode digitar só os 6 caracteres.
- DEMO abre uma turma de demonstração. MANUAL cria uma turma sem ligação com o monitoramento.

## O que vai para o monitoramento
- Presenças e faltas por bimestre, e aulas dadas.
  - Na chamada: C = compareceu, F = falta, FJ = falta justificada.
  - FJ entra na soma como presença.
- Nível de escrita: PS, SI, SA, AL.
  - O professor lança a hipótese de escrita a cada mês.
  - Cada bimestre recebe o nível do último mês avaliado dentro dele.
- Se o gestor já lançou outro valor, vale o do gestor, e o app avisa o professor.

## O que fica no diário da turma (cópia no Drive)
- Registro dos conteúdos e atividades.
- Um parecer por estudante a cada mês.
- Estudante que precisa de mais ajuda para avançar.
- Observações.

## Impressão
Segue o modelo oficial, na ordem:
1. Capa
2. Hino
3. Relação dos estudantes
4. Frequência mensal
5. Registro (contínuo)
6. Resumo dos pareceres (contínuo)
7. Quadro mensal das hipóteses de escrita
8. Frequência anual e resultado final
9. Instruções normativas, competências da BNCC e códigos alfanuméricos

A capa e as páginas de texto vêm do PDF exportado do Word.

O resultado final vem da coluna situação do monitoramento.

## Versões
- 1.4.0: turmas multisseriadas de 1º ao 5º ano (só os estudantes de 1º a 3º ano); abre também as turmas do Diário do 4º e 5º ano.
- 1.4.1: linha "Ano / Ano Letivo" da lista de estudantes não quebra mais com nome de turma longo.
- 1.5.0: envio automático mais espaçado (cerca de 10 min, e 1 a 2 min depois de mexer), para a central aguentar a rede toda (central v2.26, com fila).
- 1.6.0: botão Instalar o diário neste aparelho (tela inicial e aba Turma) e link para a página inicial dos diários (todas as etapas).
- 1.7.0: abre também as turmas do Diário do 6º ao 9º ano (códigos 69-).
- 1.3.1: o professor informa a situação do estudante (T, D ou F; R = regular) com a data; vai para o monitoramento (vale a do gestor).
- 1.2.0: brasão em vetor sem fundo branco (ícones e topo); acesso às turmas da Educação Infantil no mesmo aparelho.
- 1.1.2: brasão da capa redesenhado em vetor (nítido em qualquer impressão).
- 1.1.1: brasão da capa em alta resolução.
- 1.1.0:
  - Capa idêntica ao modelo (linhas verde e amarela).
  - Frequência com C, F e FJ.
  - Hipótese de escrita mensal com quadro impresso.
  - Páginas fixas novas, a partir do PDF do Word.
- 1.0.0: primeira versão.
- 1.8.0: vale sempre o último lançamento (do diário ou do gestor no monitoramento). Os avisos do app explicam isso.
- 1.8.1: o link do WhatsApp entra direto na turma também no 1º acesso (antes a página recarregava e pedia o código).
- 1.8.2: reconhece também os códigos do diário da EJA (EJ-…).
- 1.9.0: parecer do mês em dois campos curtos (uma evolução e um desafio); na impressão, Nº e nome do estudante mesclados e centralizados quando o parecer passa de uma linha, e o parecer de um estudante não se divide entre duas folhas.
- 1.9.1: reconhece também os códigos do diário da EJA 3ª e 4ª etapa (E3-…).
- 1.12.1: proteção contra clique repetido (o botão fica travado até a central responder; pedido igual não vai duas vezes; prazo máximo de 3 minutos). Não desfazer.
- 1.13.0: o INEP da escola já vem preenchido (lista `INEPS`, a mesma do Monitoramento) e o(a) diretor(a) vem da central (arquivo EscolaDiario.gs do Apps Script). O que vem pronto fica travado. Não desfazer.
- 1.14.0: topo no mesmo desenho dos outros sistemas da SEMED. No celular, a parte do logo sobe ao rolar e o nome da turma fica preso. Não desfazer.
- 1.15.0: revisão geral. Data ou hora errada do aparelho não faz perder lançamento; o diário ocupa cerca de um quarto do espaço no aparelho; duas janelas abertas não apagam uma o que a outra fez; quando a central está ocupada, avisa e tenta de novo sozinho. Não desfazer.
- 1.16.0: no celular, a frequência do mês cabe na largura da tela (uma tira por estudante, `tiraMes`; toque no estudante abre o mês dele, `verMes`); no computador continua a grade. Os botões de mês, componente e bimestre quebram a linha em vez de rolar. O Monitoramento passou a se chamar Escola em Dia. A folha impressa não mudou. Não desfazer.
- 1.17.1: ícone novo do sistema, da série "Ícones dos sistemas da SEMED" (pedido do Robson, 01/01/2027). Não desfazer.
