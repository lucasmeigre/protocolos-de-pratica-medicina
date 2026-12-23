# Protocolos de prática – Medicina

Gerador de protocolos de aula prática de Medicina, Cariacica, 2027/1. O professor informa a disciplina e a data de início e baixa um Word com um protocolo por data.

A página funciona só no navegador: não tem servidor, senha, chave de IA nem envio de dados. Docente, horário e número de alunos ficam salvos apenas no navegador de quem preencheu.

## Publicar

1. Crie um repositório no GitHub e envie todos os arquivos desta pasta para a raiz.
2. Em Settings, Pages, escolha "Deploy from a branch", branch `main`, pasta `/ (root)`.
3. O GitHub mostra o endereço da página na mesma tela.

## Atualizar a cada semestre

- `dados.json`: disciplinas, conteúdos, materiais de cada aula e inventário.
- `index.html`: feriados, semanas de prova e fim do semestre, na função `bloqueio` e na constante `FIM`.
- `modelo.json`: modelo oficial do Word.
