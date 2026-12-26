# SPEC: claude-skills-cert-prep (v0.2)

Projeto não oficial, sem afiliação com a Anthropic. Termos em [CONTEXT.md](CONTEXT.md).

## Objetivo
Preparar o aluno para um exame de certificação Claude, em 30 ou 60 minutos por dia, num chat de IA num editor, com evolução mensurável.

## Exames
CCAO-F, CCDV-F, CCDV-P, CCAR-F e CCAR-P. O aluno escolhe um no setup e pode trocar; o progresso é separado.

O MVP tem banco só para o **CCAR-F**. Os outros ficam "em preparação": dá para estudar, sem nota e sem "pronto".

## Fonte dos objetivos
O guia oficial do exame. O repositório guarda só domínios, pesos e um resumo próprio, em `content/exams/<código>.md`. Os PDFs ficam em `guides/`, fora do Git.

Os cinco exames têm arquivo de domínios, cada um com o link e a versão do guia oficial; ver [content/exams/README.md](content/exams/README.md). Cada questão indica o objetivo do guia que ela testa.

## Perfil
Idioma das explicações (pt-BR ou en), tempo por sessão (30 ou 60), dias por semana, exame ativo, data da prova (opcional).

## Skills
| Skill | Faz |
|---|---|
| `cert-setup` | perfil e exame ativo |
| `cert-plan` | plano por sessões e aviso de ritmo |
| `cert-study` | sessão de estudo |
| `cert-mock` | diagnóstico e simulado |
| `cert-cards` | revisão espaçada e exportação Anki |
| `cert-report` | resultados e prontidão |

## Banco de questões
Questões originais, em Markdown: 60 no banco de estudo e 60 no simulado reservado, distribuídas pelo peso dos domínios. Enunciados em inglês, com tradução a pedido. Nenhuma questão é copiada de prova ou de outro repositório. O formato está em [content/questions/README.md](content/questions/README.md).

## Avaliação
- Diagnóstico: 20 questões do banco de estudo, por peso, numa sessão de 30 minutos.
- Simulado: 60 questões reservadas, por padrão em duas sessões de 60 minutos; o aluno pode fazer de uma vez.
- Questões reservadas já vistas são substituídas por variações, que contam.
- **Pronto:** 80% no último simulado reservado completo e pelo menos 70% em cada domínio.

As metas são do projeto. O resultado não reproduz a escala da prova.

Formato oficial do CCAR-F: 60 questões de múltipla escolha em 120 minutos, 4 cenários sorteados de 6, nota de 100 a 1000, aprovação com 720. As questões do projeto não são agrupadas por cenário.

## Limites
No máximo 60 minutos por dia, salvo um simulado completo feito de uma vez por escolha do aluno. Laboratórios práticos são opcionais e podem ter custo.

## Instalação e requisitos
Clonar o repositório (`AGENTS.md`) ou instalar como plugin. Somente Markdown e o manifesto JSON.

## Critérios de aceite
Ambiente: VS Code com GitHub Copilot Free.

1. Setup, plano, diagnóstico, estudo, simulado e relatório funcionam para o CCAR-F.
2. O simulado não mostra respostas antes do fim.
3. O relatório mostra o percentual geral e por domínio.
4. Uso por uma semana.

## Em aberto
- Revisão das 120 questões do CCAR-F por uma pessoa, começando pelas de `Support: exam-guide` e `partial`.
- Agrupar o simulado em 4 dos 6 cenários, como na prova.
- Antes de criar banco para os outros quatro exames: os guias dizem que cada item informa quantas respostas marcar (o do CCDV-P cita múltiplas respostas), com 70 itens, 60 pontuados. Ajustar o formato das questões e do simulado.
- Assistir aos vídeos por domínio.
- O Copilot Free carrega Agent Skills?
